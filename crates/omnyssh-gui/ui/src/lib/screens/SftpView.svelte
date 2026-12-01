<script lang="ts">
  // A live SFTP tab (tech-gui.md §3.2). One instance per SFTP session, kept mounted for
  // the session's life — hidden, not destroyed, when another entity is active — so pane
  // state survives tab switches. Opens the session on mount, drives both panes via the
  // sftp_* commands, and reads its per-session state from the sftp store (fed by the
  // `sftp-*` events, §3.4). Local browsing uses list_local_dir (returns directly);
  // remote uses sftp_list (arrives as an event). Semantic tokens only (§5.1).
  // The keyboard follows Total Commander (see sftpKeys): a cursor per pane, Tab between
  // them, and F3 view / F5 copy / F6 move / Shift+F6 rename / F7 new folder / F8 delete
  // acting on the marked entries or the one under the cursor, on either side.
  import { onMount, onDestroy } from 'svelte';
  import { get } from 'svelte/store';
  import { homeDir } from '@tauri-apps/api/path';
  import { getCurrentWebview } from '@tauri-apps/api/webview';
  import { Button, Icon } from '$lib/theme';
  import Modal from '$lib/components/Modal.svelte';
  import Select from '$lib/components/Select.svelte';
  import SftpPane from './SftpPane.svelte';
  import type { FileEntryDto } from '$lib/bindings';
  import { sessions, type Session } from '$lib/stores/sessions';
  import {
    sftp,
    markedEntries,
    dragPayload,
    clashCount,
    repeatedName,
    formatBytes,
    rootOf,
    baseName,
    isPlainName,
    transferState,
    CANCELLED,
    cursorEntry,
    targetEntries,
    otherSide,
    type PaneSide,
    type PendingOp
  } from '$lib/stores/sftp';
  import { dialogs } from '$lib/stores/dialogs';
  import { fileManagerKey, FKEY_BAR, type FmCommand } from './sftpKeys';
  import { lastError } from '$lib/stores/notifications';
  import { maskText } from '$lib/stores/streamer';
  import { dropPoint, isMac, isWindows } from '$lib/platform';
  import {
    sftpOpen,
    sftpList,
    sftpClose,
    sftpUpload,
    sftpDownload,
    sftpMkdir,
    sftpRename,
    sftpDelete,
    sftpPreview,
    sftpCancel,
    sftpRemoveTree,
    listLocalDir,
    listLocalRoots,
    previewLocalFile,
    localMkdir,
    localRename,
    localDelete
  } from '$lib/ipc/commands';

  let { session, active }: { session: Session; active: boolean } = $props();

  let backendId = $state<number | undefined>(undefined);
  let openError = $state<string | undefined>(undefined);
  let destroyed = false;
  let mirrored: string | undefined;

  // Queued mutations, dispatched one at a time (see the pump effect). The core's SFTP
  // command channel is bounded and drops on overflow, so a large batch fired at once
  // would silently lose commands and wedge the op-done FIFO; gating on the previous
  // op's completion keeps at most one command outstanding. Transfers are flagged so a
  // cancel drops the queued ones too.
  let outbox = $state<Array<{ transfer: boolean; run: () => void }>>([]);

  // A pending mkdir/rename input, in the pane `side`. Rename carries the entry renamed.
  let prompt = $state<{
    kind: 'mkdir' | 'rename';
    side: PaneSide;
    value: string;
    target?: FileEntryDto;
  } | null>(null);

  // A copy/move (F5/F6) waiting on its destination, or a delete (F8) on a yes.
  type Confirm =
    | { kind: 'copy' | 'move'; from: PaneSide; items: FileEntryDto[]; dest: string }
    | { kind: 'delete'; side: PaneSide; items: FileEntryDto[] };
  let confirm = $state<Confirm | null>(null);

  const view = $derived(backendId != null ? $sftp.get(backendId) : undefined);

  // Drive letters on Windows, where `..` stops at the drive the pane is on. A single
  // root elsewhere, and then there is nothing to switch.
  let roots = $state<string[]>([]);
  const drive = $derived(view ? rootOf(view.local.path, roots) : '');
  // What the selector shows: the drive the pane is on, back again after a drive that
  // failed to list (an empty card reader), so picking that one again still fires.
  let selectedDrive = $state('');
  $effect(() => {
    selectedDrive = drive;
  });

  async function switchDrive(root: string): Promise<void> {
    await refreshLocal(root);
    selectedDrive = drive;
  }
  const transfer = $derived(view ? transferState(view) : undefined);

  // Folders transfer whole, so the Upload/Download buttons take them like files.
  const localMarked = $derived(view ? markedEntries(view.local) : []);
  const remoteMarked = $derived(view ? markedEntries(view.remote) : []);
  const singleRemoteMark = $derived(remoteMarked.length === 1 ? remoteMarked[0] : undefined);

  function errMsg(err: unknown): string {
    return err instanceof Error ? err.message : String(err);
  }

  function joinRemote(dir: string, name: string): string {
    return dir.endsWith('/') ? `${dir}${name}` : `${dir}/${name}`;
  }

  function joinLocal(dir: string, name: string): string {
    const sep = dir.includes('\\') && !dir.includes('/') ? '\\' : '/';
    return dir.endsWith(sep) ? `${dir}${name}` : `${dir}${sep}${name}`;
  }

  function join(side: PaneSide, dir: string, name: string): string {
    return side === 'local' ? joinLocal(dir, name) : joinRemote(dir, name);
  }

  /** A typed name as a path in `dir` — or as-is when it is already absolute. */
  function resolveIn(side: PaneSide, dir: string, name: string): string {
    const absolute = name.startsWith('/') || (side === 'local' && /^[A-Za-z]:[\\/]/.test(name));
    return absolute ? name : join(side, dir, name);
  }

  // Only the latest local listing lands: a network drive left for another can take
  // a long time to fail, and must not then replace the pane the user is on.
  let localSeq = 0;

  async function refreshLocal(path: string): Promise<void> {
    const id = backendId;
    if (id == null) return;
    const seq = ++localSeq;
    sftp.beginLoading(id, 'local');
    try {
      const entries = await listLocalDir(path);
      if (seq === localSeq) sftp.listing(id, 'local', path, entries);
    } catch (err) {
      if (seq === localSeq) sftp.paneError(id, 'local', errMsg(err));
    }
  }

  async function loadRoots(): Promise<void> {
    try {
      roots = await listLocalRoots();
    } catch {
      roots = [];
    }
  }

  function refreshRemote(path: string): void {
    const id = backendId;
    if (id == null) return;
    sftp.beginLoading(id, 'remote');
    void sftpList(id, path).catch((err) => sftp.paneError(id, 'remote', errMsg(err)));
  }

  onMount(() => {
    void (async () => {
      let home = '/';
      try {
        home = await homeDir();
      } catch {
        home = '/';
      }
      let id: number;
      try {
        id = await sftpOpen(session.hostName);
      } catch (err) {
        sessions.setStatus(session.id, 'failed');
        openError = errMsg(err);
        lastError.set(errMsg(err));
        return;
      }
      if (destroyed) {
        void sftpClose(id).catch(() => {});
        return;
      }
      backendId = id;
      sftp.open(id, session.hostName);
      void loadRoots();
      void refreshLocal(home);
      refreshRemote('/');
    })();
  });

  onDestroy(() => {
    destroyed = true;
    if (backendId != null) {
      void sftpClose(backendId).catch(() => {});
      sftp.remove(backendId);
    }
  });

  // Mirror the store connection status to the sidebar dot (the sessions store is the
  // sidebar's source of truth); only on change, to avoid churning the sessions list.
  $effect(() => {
    if (view && view.status !== mirrored) {
      mirrored = view.status;
      sessions.setStatus(session.id, view.status);
    }
  });

  // Dispatch the next queued mutation once the previous one is acked (pending empty),
  // so at most one command is outstanding and the bounded core channel never overflows.
  $effect(() => {
    if (!view || view.pending.length > 0 || outbox.length === 0) return;
    const [next, ...rest] = outbox;
    outbox = rest;
    next.run();
  });

  // Re-list the affected pane once every queued mutation has drained — the FS changed
  // (§3.2). Gated on an empty outbox so a batch re-lists once at the end, not per op.
  $effect(() => {
    const id = backendId;
    if (id == null || !view || view.pending.length > 0 || outbox.length > 0 || !view.refresh) return;
    const target = view.refresh;
    sftp.clearRefresh(id);
    // A listing asked for meanwhile is where the user went; the old path again would
    // take the pane back. A remote one also waited in the core's queue behind the
    // transfer, so it shows the change.
    if ((target === 'local' || target === 'both') && !view.local.loading) {
      void refreshLocal(view.local.path);
    }
    if ((target === 'remote' || target === 'both') && !view.remote.loading) {
      refreshRemote(view.remote.path);
    }
  });

  function navigate(side: PaneSide, entry: FileEntryDto): void {
    if (side === 'local') void refreshLocal(entry.path);
    else refreshRemote(entry.path);
  }

  function toggleMark(side: PaneSide, path: string): void {
    if (backendId != null) sftp.toggleMark(backendId, side, path);
  }

  async function preview(side: PaneSide, entry: FileEntryDto): Promise<void> {
    const id = backendId;
    if (id == null) return;
    if (side === 'local') {
      try {
        const content = await previewLocalFile(entry.path);
        sftp.setPreview(id, { path: entry.path, content });
      } catch (err) {
        lastError.set(errMsg(err));
      }
    } else {
      void sftpPreview(id, entry.path).catch((err) => lastError.set(errMsg(err)));
    }
  }

  // If a mutating invoke itself rejects (it never does for a normal enqueue, but an IPC
  // failure could), pop its pending op so the dispatch pump does not wedge.
  function onDispatchError(id: number): (err: unknown) => void {
    return (err) => {
      lastError.set(errMsg(err));
      sftp.opDone(id, false, errMsg(err));
    };
  }

  function enqueue(actions: Array<() => void>, transfer = false): void {
    if (!actions.length) return;
    // Clear the prior batch's lingering error only when starting from idle. Piling onto a
    // batch that is still draining must not wipe a failure it already recorded (that error
    // stays visible until the next fresh action — see applyOpDone).
    const draining = outbox.length > 0 || (view?.pending.length ?? 0) > 0;
    if (backendId != null && !draining) sftp.clearError(backendId);
    outbox = [...outbox, ...actions.map((run) => ({ transfer, run }))];
  }

  // Stops the running transfer and drops the queued ones; the core cancels what was
  // sent before this, so a transfer started afterwards runs.
  function cancelTransfers(): void {
    const id = backendId;
    if (id == null) return;
    outbox = outbox.filter((op) => !op.transfer);
    void sftpCancel(id).catch((err) => lastError.set(errMsg(err)));
  }

  // A transfer held back until the user agrees to replace what is there.
  let overwrite = $state<{ count: number; dir: string; run: () => void } | null>(null);

  // Runs a transfer of `names` into `dir`, asking first when the listing on show there
  // already has some of them. A folder row's listing is unknown, so a drop on one goes.
  // Two items bound for one name do not go: the second would replace the first unasked.
  function unlessClashing(side: PaneSide, names: string[], dir: string, run: () => void): void {
    const pane = view?.[side];
    const caseless = side === 'local' && (isWindows || isMac);
    const twice = repeatedName(names, caseless);
    if (twice) {
      lastError.set(`Two of the items would both be '${twice}' in ${dir}.`);
      return;
    }
    const count = pane?.path === dir ? clashCount(names, pane.entries, caseless) : 0;
    if (count > 0) overwrite = { count, dir, run };
    else run();
  }

  function replace(): void {
    const run = overwrite?.run;
    overwrite = null;
    run?.();
  }

  type Item = Pick<FileEntryDto, 'name' | 'path'>;

  /** Send `file` from the `from` pane into `dir` on the other side. */
  function transferAction(id: number, from: PaneSide, file: Item, dir: string): () => void {
    if (from === 'local') {
      return () => {
        sftp.pushOp(id, { kind: 'upload', name: file.name, refresh: 'remote' });
        void sftpUpload(id, file.path, joinRemote(dir, file.name)).catch(onDispatchError(id));
      };
    }
    return () => {
      sftp.pushOp(id, { kind: 'download', name: file.name, refresh: 'local' });
      void sftpDownload(id, joinLocal(dir, file.name), file.path).catch(onDispatchError(id));
    };
  }

  /** Run a local filesystem op through the same pending-op FIFO as the remote ones,
   *  so it queues behind them, re-lists its pane and surfaces its error the same way.
   *  The local commands answer directly, so this settles the op itself. */
  function runLocal(id: number, op: PendingOp, task: () => Promise<void>): void {
    sftp.pushOp(id, op);
    task().then(
      () => sftp.opDone(id, true),
      (err) => sftp.opDone(id, false, errMsg(err))
    );
  }

  /** Delete `entry` on `side`, folders with everything in them. With `afterCopy` (a
   *  move) it runs only when the copy queued just before it succeeded. */
  function deleteAction(id: number, side: PaneSide, entry: Item, afterCopy = false) {
    return () => {
      if (afterCopy && !view?.lastOk) return;
      const op: PendingOp = { kind: 'delete', name: entry.name, refresh: side };
      if (side === 'local') {
        runLocal(id, op, () => localDelete(entry.path));
      } else {
        sftp.pushOp(id, op);
        void sftpRemoveTree(id, entry.path).catch(onDispatchError(id));
      }
    };
  }

  /** Copy `files` from the `from` pane into `dir` on the other side — or move them,
   *  each source deleted once its copy is done. Goes through the Replace check; a
   *  download takes plain names only, as the local path is the name joined onto `dir`. */
  function sendItems(from: PaneSide, files: Item[], dir: string, move = false): void {
    const id = backendId;
    if (id == null || !view) return;
    let items = files;
    if (from === 'remote') {
      const odd = files.find((file) => !isPlainName(file.name, isWindows));
      if (odd) lastError.set(`'${odd.name}' is not a name that can be created here.`);
      items = files.filter((file) => isPlainName(file.name, isWindows));
    }
    unlessClashing(otherSide(from), items.map((file) => file.name), dir, () =>
      enqueue(
        items.flatMap((file) =>
          move
            ? [transferAction(id, from, file, dir), deleteAction(id, from, file, true)]
            : [transferAction(id, from, file, dir)]
        ),
        true
      )
    );
  }

  // `dir` defaults to the other pane's current directory; a drop onto a folder row
  // passes that folder instead.
  function upload(files: Item[], dir = view?.remote.path): void {
    if (dir != null) sendItems('local', files, dir);
  }

  function download(files: FileEntryDto[], dir = view?.local.path): void {
    if (dir != null) sendItems('remote', files, dir);
  }

  // --- Drag and drop -----------------------------------------------------------------
  // Pane to pane uses pointer events, not HTML5 drag and drop: Tauri's native file-drop
  // handler (on by default, and needed for drops from the OS below) swallows HTML5 drag
  // events in WebView2. A press becomes a drag only past DRAG_THRESHOLD px, so a click
  // still navigates or previews.
  const DRAG_THRESHOLD = 5;

  interface DropTarget {
    side: PaneSide;
    /** The directory the drop lands in: a folder row under the pointer, else the
     *  pane's current directory. */
    dir: string;
    /** Set when `dir` is a folder row, for its highlight. */
    row?: string;
  }

  let root = $state<HTMLElement>();
  let press: { side: PaneSide; entry: FileEntryDto; x: number; y: number } | null = null;
  let drag = $state<{
    from: PaneSide;
    files: FileEntryDto[];
    x: number;
    y: number;
    target: DropTarget | null;
  } | null>(null);
  // The press went past the threshold, carrying something or not (`..`): the release
  // must not click the row it ends on, even after Escape.
  let moved = false;
  let swallowClick = false;
  // A drag from the OS hovering this view, for the remote pane's highlight.
  let osDrop = $state<DropTarget | null>(null);

  function endGesture(): void {
    press = null;
    drag = null;
    moved = false;
  }

  // A hidden view lets go of what it held (§2): no ghost over the entity now shown, no
  // transfer from a release there, and no Replace prompt to come back with a stale count.
  $effect(() => {
    if (!active) {
      endGesture();
      osDrop = null;
      overwrite = null;
      confirm = null;
    }
  });

  /** This view's pane (and folder row, if any) under a viewport point. Below the panes,
   *  on the transfer strip, a point goes to the pane above it. */
  function dropTargetAt(x: number, y: number): DropTarget | null {
    if (!view || !root) return null;
    const el = document.elementFromPoint(x, y);
    if (!el || !root.contains(el)) return null;
    const paneEl =
      el.closest<HTMLElement>('[data-pane]') ??
      [...root.querySelectorAll<HTMLElement>('[data-pane]')].find((pane) => {
        const r = pane.getBoundingClientRect();
        return x >= r.left && x < r.right;
      });
    const side = paneEl?.dataset.pane;
    if (side !== 'local' && side !== 'remote') return null;
    const row = el.closest<HTMLElement>('[data-dir-path]')?.dataset.dirPath;
    return { side, dir: row ?? view[side].path, row };
  }

  function startPress(side: PaneSide, entry: FileEntryDto, e: PointerEvent): void {
    if (e.button !== 0 || !view || !active) return;
    press = { side, entry, x: e.clientX, y: e.clientY };
    moved = false;
  }

  function onPointerMove(e: PointerEvent): void {
    if (!press && !drag) return;
    // The button came up where no pointerup reached this window.
    if ((e.buttons & 1) === 0) {
      endGesture();
      return;
    }
    if (drag) {
      const target = dropTargetAt(e.clientX, e.clientY);
      drag = {
        ...drag,
        x: e.clientX,
        y: e.clientY,
        target: target && target.side !== drag.from ? target : null
      };
      return;
    }
    if (!press || !view) return;
    if (Math.hypot(e.clientX - press.x, e.clientY - press.y) < DRAG_THRESHOLD) return;
    moved = true;
    const files = dragPayload(view[press.side], press.entry);
    const from = press.side;
    press = null;
    if (files.length === 0) return;
    drag = { from, files, x: e.clientX, y: e.clientY, target: null };
  }

  function onPointerUp(): void {
    const done = drag;
    if (moved) {
      swallowClick = true;
      setTimeout(() => (swallowClick = false), 0);
    }
    endGesture();
    if (!active || !done?.target) return;
    if (done.from === 'local') upload(done.files, done.target.dir);
    else download(done.files, done.target.dir);
  }

  function onKeyDown(e: KeyboardEvent): void {
    if (e.key === 'Escape' && drag) {
      drag = null;
      return;
    }
    if (!active || !view || drag || prompt || confirm || overwrite || view.preview) return;
    if (get(dialogs).length > 0) return;
    const t = e.target instanceof HTMLElement ? e.target : null;
    if (t?.isContentEditable || /^(input|textarea|select)$/i.test(t?.tagName ?? '')) return;
    const onControl = !!t?.closest('button, a') && !t.closest('[data-fm-list]');
    const command = fileManagerKey(e, onControl);
    if (!command) return;
    // Also keeps the webview's own F5 (reload), F3 (find) and F7 (caret browsing) away.
    e.preventDefault();
    runCommand(command);
  }

  // Drops from the OS file manager, with absolute paths and a position in the webview's
  // own pixels. Only the remote pane accepts them; every SFTP view stays mounted, so
  // only the visible one reacts.
  onMount(() => {
    let unlisten: (() => void) | undefined;
    let webview: ReturnType<typeof getCurrentWebview>;
    try {
      webview = getCurrentWebview();
    } catch {
      // Off the Tauri runtime there is no webview to drop onto; pane to pane still works.
      return;
    }
    // Read again as each drag comes in: the window may have moved to a screen of
    // another scale.
    let scale: number | null = null;
    const readScale = () =>
      void webview.window
        .scaleFactor()
        .then((s) => (scale = s))
        .catch(() => {});
    readScale();
    void webview
      .onDragDropEvent((event) => {
        if (!active || !view) return;
        const p = event.payload;
        if (p.type === 'leave') {
          osDrop = null;
          return;
        }
        if (p.type === 'enter') readScale();
        const at = dropPoint(p.position, scale);
        const target = dropTargetAt(at.x, at.y);
        const remote = target?.side === 'remote' ? target : null;
        if (p.type === 'drop') {
          osDrop = null;
          if (remote) uploadDropped(p.paths, remote.dir);
        } else {
          osDrop = remote;
        }
      })
      .then((fn) => {
        if (destroyed) fn();
        else unlisten = fn;
      })
      .catch(() => {});
    return () => unlisten?.();
  });

  // Dropped paths upload as they are: the core tells files from folders and walks the
  // folders.
  function uploadDropped(paths: string[], dir: string): void {
    const items = paths.map((path) => ({ path, name: baseName(path) }));
    if (items.some((item) => !item.name)) lastError.set('A drive or volume cannot be uploaded.');
    upload(items.filter((item) => item.name), dir);
  }

  function guarded<T>(fn: (arg: T) => void): (arg: T) => void {
    return (arg) => {
      if (!swallowClick) fn(arg);
    };
  }

  function remove(): void {
    const id = backendId;
    if (id == null) return;
    enqueue(
      remoteMarked.map((entry) => () => {
        sftp.pushOp(id, { kind: 'delete', name: entry.name, refresh: 'remote' });
        void sftpDelete(id, entry.path).catch(onDispatchError(id));
      })
    );
  }

  function openPrompt(kind: 'mkdir' | 'rename', side: PaneSide = 'remote'): void {
    if (!view) return;
    if (kind === 'mkdir') {
      prompt = { kind, side, value: '' };
      return;
    }
    // The toolbar renames the single marked remote entry; the keyboard, whatever the
    // active pane's F-key commands would act on, when that is exactly one entry.
    const candidates =
      side === 'remote' && singleRemoteMark ? [singleRemoteMark] : targetEntries(view[side]);
    const entry = candidates.length === 1 ? candidates[0] : undefined;
    if (entry) prompt = { kind, side, value: entry.name, target: entry };
  }

  function submitPrompt(): void {
    const id = backendId;
    if (id == null || !view || !prompt) return;
    const value = prompt.value.trim();
    if (!value) return;
    const side = prompt.side;
    const path = resolveIn(side, view[side].path, value);
    if (prompt.kind === 'mkdir') {
      enqueue([
        () => {
          const op: PendingOp = { kind: 'mkdir', refresh: side };
          if (side === 'local') {
            runLocal(id, op, () => localMkdir(path));
          } else {
            sftp.pushOp(id, op);
            void sftpMkdir(id, path).catch(onDispatchError(id));
          }
        }
      ]);
    } else if (prompt.target && prompt.target.path !== path) {
      const from = prompt.target.path;
      enqueue([
        () => {
          const op: PendingOp = { kind: 'rename', refresh: side };
          if (side === 'local') {
            runLocal(id, op, () => localRename(from, path));
          } else {
            sftp.pushOp(id, op);
            void sftpRename(id, from, path).catch(onDispatchError(id));
          }
        }
      ]);
    }
    prompt = null;
  }

  function submitConfirm(): void {
    const id = backendId;
    if (id == null || !view || !confirm) return;
    const c = confirm;
    confirm = null;
    if (c.kind === 'delete') {
      enqueue(c.items.map((entry) => deleteAction(id, c.side, entry)));
      return;
    }
    const dest = c.dest.trim();
    if (dest) sendItems(c.from, c.items, dest, c.kind === 'move');
  }

  function describe(items: FileEntryDto[]): string {
    if (items.length === 1) return items[0].name;
    const folders = items.filter((e) => e.isDir).length;
    const files = items.length - folders;
    const parts = [];
    if (files) parts.push(files === 1 ? '1 file' : `${files} files`);
    if (folders) parts.push(folders === 1 ? '1 folder' : `${folders} folders`);
    return parts.join(' and ');
  }

  // Rows a PageUp/PageDown moves by.
  const PAGE = 10;

  /** Carry out a file-manager command on the active pane (keyboard or F-key bar). */
  function runCommand(command: FmCommand): void {
    const id = backendId;
    if (id == null || !view) return;
    const side = view.active;
    const pane = view[side];
    const entry = cursorEntry(pane);
    switch (command) {
      case 'up':
        return sftp.moveCursor(id, side, -1);
      case 'down':
        return sftp.moveCursor(id, side, 1);
      case 'pageUp':
        return sftp.moveCursor(id, side, -PAGE);
      case 'pageDown':
        return sftp.moveCursor(id, side, PAGE);
      case 'first':
        return sftp.moveCursor(id, side, 'first');
      case 'last':
        return sftp.moveCursor(id, side, 'last');
      case 'switch':
        return sftp.setActive(id, otherSide(side));
      case 'open':
        if (!entry) return;
        if (entry.isDir) navigate(side, entry);
        else void preview(side, entry);
        return;
      case 'parent': {
        const up = pane.entries.find((e) => e.name === '..');
        if (up) navigate(side, up);
        return;
      }
      case 'mark':
        if (entry && entry.name !== '..') sftp.toggleMark(id, side, entry.path);
        return sftp.moveCursor(id, side, 1);
      case 'markAll':
        return sftp.toggleMarkAll(id, side);
      case 'view':
        if (entry && !entry.isDir) void preview(side, entry);
        return;
      case 'refresh':
        if (side === 'local') void refreshLocal(pane.path);
        else refreshRemote(pane.path);
        return;
      case 'mkdir':
        return openPrompt('mkdir', side);
      case 'rename':
        return openPrompt('rename', side);
      case 'copy':
      case 'move': {
        const items = targetEntries(pane);
        if (items.length === 0) return;
        confirm = { kind: command, from: side, items, dest: view[otherSide(side)].path };
        return;
      }
      case 'delete': {
        const items = targetEntries(pane);
        if (items.length > 0) confirm = { kind: 'delete', side, items };
        return;
      }
    }
  }

  function closePreview(): void {
    if (backendId != null) sftp.clearPreview(backendId);
  }

  function transferPercent(done: number, total: number): number {
    return total > 0 ? Math.min(100, Math.round((done / total) * 100)) : 0;
  }

  const toolBtn =
    'inline-flex items-center gap-1 rounded-full border border-default px-2 py-1 text-xs ' +
    'font-medium text-muted transition hover:border-strong hover:bg-accent hover:text-accent-fg ' +
    'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-focus ' +
    'disabled:cursor-not-allowed disabled:opacity-40 disabled:hover:bg-transparent ' +
    'disabled:hover:text-muted disabled:hover:border-default';
  const driveSelect =
    'rounded-full border border-default bg-surface py-1 pl-2.5 text-xs font-medium text-muted ' +
    'transition hover:border-strong hover:text-fg ' +
    'focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-focus';
  const field =
    'w-full rounded-lg bg-surface-inset px-3 py-2 text-sm text-fg outline-none ' +
    'focus-visible:ring-2 focus-visible:ring-focus placeholder:text-faint';
</script>

<svelte:window
  onpointermove={onPointerMove}
  onpointerup={onPointerUp}
  onpointercancel={endGesture}
  onkeydown={onKeyDown}
/>

{#if active && drag}
  <!-- Follows the pointer; pointer-events-none so the pane under it stays hit-testable. -->
  <div
    class="pointer-events-none fixed z-50 flex items-center gap-1.5 rounded-full border border-default
      bg-surface px-3 py-1.5 text-xs font-medium text-fg shadow-soft
      {drag.target ? '' : 'opacity-70'}"
    style="left: {drag.x + 14}px; top: {drag.y + 14}px"
    aria-hidden="true"
  >
    <Icon name={drag.from === 'local' ? 'upload' : 'download'} size={13} />
    {drag.files.length === 1 ? drag.files[0].name : `${drag.files.length} items`}
  </div>
{/if}

<!-- bg-surface fills behind the macOS traffic lights (no seam); the pt insets the
     panes below them. The select-none while dragging keeps the drag from selecting text. -->
<div
  bind:this={root}
  class="absolute inset-0 flex flex-col bg-surface pt-[var(--titlebar-h)]
    {active ? '' : 'hidden'} {drag ? 'cursor-grabbing select-none' : ''}"
>
  {#if openError}
    <div class="flex flex-1 flex-col items-center justify-center gap-2 p-10 text-center">
      <p class="font-medium">Could not open SFTP on {session.hostName}</p>
      <p class="max-w-md text-sm text-muted">{$maskText(openError)}</p>
    </div>
  {:else if !view}
    <div class="flex flex-1 items-center justify-center p-10 text-center">
      <p class="text-sm text-muted">Connecting to {session.hostName}…</p>
    </div>
  {:else}
    <div class="grid min-h-0 flex-1 grid-cols-2 divide-x divide-default">
      <SftpPane
        title="Local"
        side="local"
        pane={view.local}
        active={view.active === 'local'}
        onCursor={(i) => backendId != null && sftp.setCursor(backendId, 'local', i)}
        dropActive={drag?.target?.side === 'local'}
        dropDir={drag?.target?.side === 'local' ? drag.target.row : undefined}
        onNavigate={guarded((e) => navigate('local', e))}
        onToggleMark={(p) => toggleMark('local', p)}
        onPreview={guarded((e) => preview('local', e))}
        onDragStart={(entry, e) => startPress('local', entry, e)}
      >
        {#snippet toolbar()}
          {#if roots.length > 1}
            <Select
              bind:value={selectedDrive}
              class={driveSelect}
              aria-label="Local drive"
              title="Switch drive"
              onchange={(e) => switchDrive(e.currentTarget.value)}
            >
              {#if !drive}
                <option value="" disabled>Drive</option>
              {/if}
              {#each roots as root (root)}
                <option value={root}>{root.replace(/[\\/]$/, '')}</option>
              {/each}
            </Select>
          {/if}
          <button
            type="button"
            class={toolBtn}
            title="Upload marked files and folders to the remote directory"
            disabled={localMarked.length === 0}
            onclick={() => upload(localMarked)}
          >
            <Icon name="upload" size={13} />
            Upload
          </button>
          <button
            type="button"
            class={toolBtn}
            title="Refresh"
            aria-label="Refresh local"
            onclick={() => {
              // A drive plugged in since shows up too.
              void loadRoots();
              void refreshLocal(view.local.path);
            }}
          >
            <Icon name="refresh" size={13} />
          </button>
        {/snippet}
      </SftpPane>

      <SftpPane
        title={session.hostName}
        side="remote"
        pane={view.remote}
        active={view.active === 'remote'}
        onCursor={(i) => backendId != null && sftp.setCursor(backendId, 'remote', i)}
        dropActive={drag?.target?.side === 'remote' || osDrop != null}
        dropDir={drag?.target?.side === 'remote' ? drag.target.row : osDrop?.row}
        onNavigate={guarded((e) => navigate('remote', e))}
        onToggleMark={(p) => toggleMark('remote', p)}
        onPreview={guarded((e) => preview('remote', e))}
        onDragStart={(entry, e) => startPress('remote', entry, e)}
      >
        {#snippet toolbar()}
          <button
            type="button"
            class={toolBtn}
            title="Download marked files and folders to the local directory"
            disabled={remoteMarked.length === 0}
            onclick={() => download(remoteMarked)}
          >
            <Icon name="download" size={13} />
            Download
          </button>
          <button
            type="button"
            class={toolBtn}
            title="New folder"
            onclick={() => openPrompt('mkdir', 'remote')}
          >
            <Icon name="plus" size={13} />
            Folder
          </button>
          <button
            type="button"
            class={toolBtn}
            title="Rename the marked entry"
            disabled={!singleRemoteMark}
            onclick={() => openPrompt('rename', 'remote')}
          >
            <Icon name="edit" size={13} />
          </button>
          <button
            type="button"
            class={toolBtn}
            title="Delete marked entries"
            aria-label="Delete marked entries"
            disabled={remoteMarked.length === 0}
            onclick={remove}
          >
            <Icon name="trash" size={13} />
          </button>
          <button
            type="button"
            class={toolBtn}
            title="Refresh"
            aria-label="Refresh remote"
            onclick={() => refreshRemote(view.remote.path)}
          >
            <Icon name="refresh" size={13} />
          </button>
        {/snippet}
      </SftpPane>
    </div>

    <nav
      class="flex shrink-0 flex-wrap items-center gap-1 border-t border-default px-3 py-1.5"
      aria-label="function keys"
    >
      {#each FKEY_BAR as fkey (fkey.key)}
        <button
          type="button"
          class="inline-flex items-center gap-1.5 rounded px-2 py-1 text-xs text-muted transition
            hover:bg-surface-inset hover:text-fg focus-visible:outline-none focus-visible:ring-2
            focus-visible:ring-focus"
          title="{fkey.label} ({fkey.key})"
          onmousedown={(e) => e.preventDefault()}
          onclick={() => runCommand(fkey.command)}
        >
          <kbd class="font-mono text-[11px] font-semibold text-fg">{fkey.key}</kbd>
          {fkey.label}
        </button>
      {/each}
      <span class="ml-auto hidden text-[11px] text-faint lg:inline">
        Tab switch pane · Ins/Space mark · Ctrl+A mark all · Ctrl+R refresh
      </span>
    </nav>

    {#if transfer}
      <div class="shrink-0 border-t border-default px-4 py-2.5" aria-label="transfer progress">
        <div class="flex items-center justify-between gap-3 text-xs text-muted">
          <span class="min-w-0 truncate">
            {transfer.preparing
              ? 'Preparing'
              : transfer.kind === 'upload'
                ? 'Uploading'
                : 'Downloading'}
            <span class="font-mono text-fg">{transfer.name}</span>{transfer.preparing ? '…' : ''}
          </span>
          <span class="flex shrink-0 items-center gap-3">
            {#if !transfer.preparing}
              <span class="tabular-nums">
                {formatBytes(transfer.done)}{transfer.total > 0
                  ? ` / ${formatBytes(transfer.total)}`
                  : ''}
              </span>
            {/if}
            <button
              type="button"
              class={toolBtn}
              title="Cancel transfer"
              aria-label="Cancel transfer"
              onclick={cancelTransfers}
            >
              <Icon name="close" size={13} />
              Cancel
            </button>
          </span>
        </div>
        <div class="mt-1.5 h-1.5 overflow-hidden rounded-full bg-surface-inset">
          {#if transfer.preparing}
            <!-- No size yet, so no fraction to show: a pulse says it is working. -->
            <div class="h-full w-1/3 rounded-full bg-accent motion-safe:animate-pulse"></div>
          {:else}
            <div
              class="h-full rounded-full bg-accent transition-[width]"
              style="width: {transferPercent(transfer.done, transfer.total)}%"
            ></div>
          {/if}
        </div>
      </div>
    {:else if view.error}
      <!-- A cancel the user asked for is news, not a failure. -->
      <div
        class="shrink-0 border-t border-default px-4 py-2 text-xs
          {view.error === CANCELLED ? 'text-muted' : 'text-status-crit'}"
      >
        {$maskText(view.error)}
      </div>
    {/if}
  {/if}
</div>

{#if active && prompt}
  <Modal label={prompt.kind === 'mkdir' ? 'New folder' : 'Rename'} onClose={() => (prompt = null)}>
    <form
      onsubmit={(e) => {
        e.preventDefault();
        submitPrompt();
      }}
    >
      <header class="border-b border-default px-5 py-3.5">
        <h2 class="text-sm font-semibold">
          {prompt.kind === 'mkdir' ? 'New folder' : `Rename ${prompt.target?.name ?? ''}`}
        </h2>
      </header>
      <div class="px-5 py-4">
        <!-- svelte-ignore a11y_autofocus -->
        <input
          autofocus
          bind:value={prompt.value}
          class={field}
          placeholder={prompt.kind === 'mkdir' ? 'Folder name' : 'New name'}
          aria-label={prompt.kind === 'mkdir' ? 'Folder name' : 'New name'}
        />
      </div>
      <footer class="flex justify-end gap-2 border-t border-default px-5 py-3">
        <button
          type="button"
          class="rounded-full px-4 py-2 text-sm text-muted transition hover:bg-surface-inset hover:text-fg"
          onclick={() => (prompt = null)}
        >
          Cancel
        </button>
        <button
          type="submit"
          class="rounded-full bg-accent px-5 py-2 text-sm font-medium text-accent-fg transition hover:opacity-90 disabled:opacity-50"
          disabled={!prompt.value.trim()}
        >
          {prompt.kind === 'mkdir' ? 'Create' : 'Rename'}
        </button>
      </footer>
    </form>
  </Modal>
{/if}

{#if active && confirm}
  <Modal
    label={confirm.kind === 'copy' ? 'Copy' : confirm.kind === 'move' ? 'Move' : 'Delete'}
    onClose={() => (confirm = null)}
  >
    <form
      onsubmit={(e) => {
        e.preventDefault();
        submitConfirm();
      }}
    >
      <header class="border-b border-default px-5 py-3.5">
        <h2 class="text-sm font-semibold">
          {#if confirm.kind === 'delete'}
            Delete {describe(confirm.items)}?
          {:else}
            {confirm.kind === 'copy' ? 'Copy' : 'Move'} {describe(confirm.items)}
            {confirm.from === 'local' ? `to ${session.hostName}` : 'to this computer'}
          {/if}
        </h2>
      </header>
      <div class="px-5 py-4">
        {#if confirm.kind === 'delete'}
          <p class="text-sm text-muted">
            {confirm.side === 'local' ? 'From this computer' : `From ${session.hostName}`}.
            {#if confirm.items.some((e) => e.isDir)}
              Folders are deleted with everything in them.
            {/if}
            This cannot be undone.
          </p>
          <!-- svelte-ignore a11y_autofocus -->
          <button type="submit" class="sr-only" autofocus>Delete</button>
        {:else}
          <label class="block text-xs text-muted" for="fm-dest">Into folder</label>
          <!-- svelte-ignore a11y_autofocus -->
          <input
            id="fm-dest"
            autofocus
            bind:value={confirm.dest}
            class="{field} mt-1.5 font-mono"
            aria-label="Destination folder"
          />
          {#if confirm.kind === 'move'}
            <p class="mt-2 text-xs text-faint">
              Each source is deleted once its copy has finished.
            </p>
          {/if}
        {/if}
      </div>
      <footer class="flex justify-end gap-2 border-t border-default px-5 py-3">
        <button
          type="button"
          class="rounded-full px-4 py-2 text-sm text-muted transition hover:bg-surface-inset hover:text-fg"
          onclick={() => (confirm = null)}
        >
          Cancel
        </button>
        <button
          type="submit"
          class="rounded-full px-5 py-2 text-sm font-medium transition hover:opacity-90 disabled:opacity-50
            {confirm.kind === 'delete' ? 'bg-status-crit text-accent-fg' : 'bg-accent text-accent-fg'}"
          disabled={confirm.kind !== 'delete' && !confirm.dest.trim()}
        >
          {confirm.kind === 'copy' ? 'Copy' : confirm.kind === 'move' ? 'Move' : 'Delete'}
        </button>
      </footer>
    </form>
  </Modal>
{/if}

{#if active && overwrite}
  <Modal label="Replace existing items" onClose={() => (overwrite = null)}>
    <div class="space-y-3 px-5 py-4">
      <h2 class="text-sm font-semibold">Replace existing items</h2>
      <p class="text-sm text-muted">
        {overwrite.count} item(s) already exist in <span class="font-mono">{overwrite.dir}</span>.
        Folders are merged and files with the same name are replaced.
      </p>
      <div class="flex justify-end gap-2 pt-1">
        <Button variant="ghost" onclick={() => (overwrite = null)}>Cancel</Button>
        <Button variant="primary" onclick={replace}>Replace</Button>
      </div>
    </div>
  </Modal>
{/if}

{#if active && view?.preview}
  <Modal label="File preview" onClose={closePreview}>
    <header class="border-b border-default px-5 py-3.5">
      <h2 class="truncate font-mono text-xs text-muted" title={view.preview.path}>
        {view.preview.path}
      </h2>
    </header>
    <div class="min-h-0 flex-1 overflow-auto px-5 py-4">
      {#if view.preview.content.length === 0}
        <p class="text-sm text-faint">Empty file.</p>
      {:else}
        <pre class="select-text whitespace-pre-wrap break-words font-mono text-xs text-fg">{view.preview
            .content}</pre>
      {/if}
    </div>
    <footer class="flex justify-end border-t border-default px-5 py-3">
      <button
        type="button"
        class="rounded-full px-4 py-2 text-sm text-muted transition hover:bg-surface-inset hover:text-fg"
        onclick={closePreview}
      >
        Close
      </button>
    </footer>
  </Modal>
{/if}
