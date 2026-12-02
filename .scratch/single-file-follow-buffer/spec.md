# Single-file diff view: follow the buffer in the worktree window

Status: agreed, not implemented. Two implementation fixes ride along: R5 (close semantics) and R8 (diff-type validation).

## Problem

The single-file diff view fills the left pane once, for the file that was current
when the view opened. If the buffer in the right window changes afterwards, the
view lies: it keeps rendering the original file's git snapshot next to a different
file's worktree. The usual way in is a quickfix jump, but `:bnext`, `:b <n>`,
`:e other.lua`, and a picker all do the same thing.

## Current behaviour (facts, `9d782fc`)

- `init_single_file_diff_view_nrs` puts the *real* worktree bufnr in the right
  window and records `git_diffs_single_file_worktree_bufnr` as a **window** var.
- `load_single_file_diff_view` resolves only `old_file_location` — the new side is
  the real buffer — fills the left buffer once, sets both winbars, and calls
  `diffthis` on both windows.
- `register_single_file_diff_view_callbacks` sets `<Plug>GitDiffsSingleClose` as
  `{ buffer = nrs.worktree_bufnr }`, so the keymap is inert in any other buffer.
- `close_single_file_diff_view` restores the diff window to the *stored*
  `worktree_bufnr` and copies the cursor into `edit_winnr` only when that window
  already shows the same bufnr.
- `resolve_file_contents` never returns `nil` for a git location: on failure it
  returns `format_message("could not resolve file: file=%s location=%s", …)`.
  The `nil` branch in `load_single_file_diff_view` (`maybe_close_winnr`) is
  therefore unreachable for `index`/`head`/`upstream`/`mergebase` — the failure
  path today is a message line inside the left buffer.
- No autocmd in the plugin observes buffer changes of any kind (only `WinClosed`,
  `CursorMoved`, and `User` events).

## Rules

- **R1 — Follow normal file buffers.** Any buffer arriving in the worktree window
  becomes the new worktree side: re-resolve `rel_filename` for the new buffer,
  refill the left pane from the configured diff type's old location, update both
  winbars, re-register the buffer-local keymaps, and update the stored bufnr.
  No attempt to distinguish a quickfix jump from `:bnext`; the rule is only that
  the window's buffer *is* the worktree side.
- **R2 — Skip special buffers.** Mirror the open-time guard: when
  `buftype ~= ""` or the name resolves to nothing, do not reload and do not
  notify. Leave the pane as it is. `:copen`, help, terminals, and commit scratch
  buffers have no git version to compare against.
- **R3 — Unresolvable old location keeps the view.** The left pane keeps today's
  in-buffer message string; the view stays open. Close-on-failure is not a
  follow-path option — tearing down the window you are navigating in is hostile.
- **R4 — One failure signal, both paths.** The "return a message string in place
  of file contents" behaviour stays, and applies equally to the first load and to
  every follow. Nothing else may inject text into a diff buffer.
- **R5 — `worktree_bufnr` means "the buffer currently in the diff window".** On
  close, the edit tab's window is switched to that buffer with the diff window's
  cursor, so quickfixing through five files and closing lands you on the fifth,
  not the first.
- **R6 — Always on.** No `vim.g.git_diffs` flag. The previous behaviour is not a
  preference worth preserving, and `smooth_scroll` should not gain company for it.
- **R7 — Single-file view only.** The multi-file view keeps its explicit file-list
  navigation and is unchanged.

- **R8 — Validate the diff type.** `open_single_file_diff_view` refuses any
  diff type where `is_worktree_diff_type(diff_type)` is false: `notify` at WARN
  and return without opening a tab. The single-file view places the *real*
  worktree buffer on the right, so a non-worktree type such as `index-head` would
  silently render `index` against *worktree*. `toggle_single_file_diff_view`
  inherits the check through `open_single_file_diff_view`.

## Trigger

A buffer change in the worktree window where the new bufnr differs from the
stored one. Candidate events: `BufEnter` / `BufWinEnter` on that window's bufnr,
deduped against `git_diffs_single_file_worktree_bufnr` (R2's guard and this dedupe
are what make re-entry a no-op). Window vars on the worktree window are the only
storage, so the check is cheap and needs no state besides what already exists.

## Reload sequence (sketch, not binding)

1. Guard: worktree window valid, new bufnr valid, `buftype == ""`, name resolvable
   relative to `vim.uv.cwd()`, bufnr differs from the stored one.
2. Resolve the old location's contents asynchronously, exactly as
   `load_single_file_diff_view` does (including `upstream_branch`).
3. Left buffer: set `modifiable = true`, replace all lines, restore
   `modifiable = false`. `bufhidden = wipe` stays.
4. Winbars: old pane shows `old_file_location`, worktree pane shows `worktree`.
5. Re-register `<Plug>GitDiffsSingleClose` on the new bufnr.
6. Update `git_diffs_single_file_worktree_bufnr`.
7. Keep diff mode on; if `diffoff`/`diffthis` is needed around the refill, follow
   `update_diff_view`'s pattern and guard against races the way its `iter` guard
   does (a fast quickfix walk will outrun a slow `git show`).

## Tests

All in `tests/test_e2e.lua`, using the existing `_G.git_system_responses` mocks:

1. Follow forward: open on `a.lua`, switch the worktree window to `b.lua`; left
   pane lines match `git show :b.lua`, old winbar is `index`, stored bufnr updated.
2. Follow back: to `b.lua`, then back to `a.lua`; left pane returns to `a.lua`.
3. Special buffer ignored: `buftype=nofile` in the worktree window leaves the left
   pane and stored bufnr untouched.
4. Unresolvable file: left pane is the single `[git-diffs.nvim]: could not resolve
   file: …` line and the window is not closed.
5. Idempotent re-entry: `WinEnter` with the buffer unchanged triggers no refill and
   registers no duplicate keymap.
6. Close after follow: edit-tab window holds `b.lua`, cursor matches the diff
   window's, diff window gone.
7. Left pane stays read-only: `modifiable = false` and `bufhidden = wipe` after a
   refill.

8. Invalid diff type: `open_single_file_diff_view { diff_type = "index-head" }`
   notifies at WARN, opens no tab, and leaves the current tab page unchanged.

Cases 3, 5, and 7 are the regression guards.

## Decided along the way

- **Failure signal**: the in-buffer message is the *only* signal. No `vim.notify`
  on an unresolvable follow — a WARN per untracked file would make a quickfix walk
  through a branch that adds several files an unskippable stream of toasts, and
  notifying on first load but not on follow would be the same failure at two
  volumes.
- **Cursor on follow**: mirror. The left pane's cursor is set to whatever position
  the new buffer has in the worktree window (a quickfix jump to line 300 shows line
  300 of the git side), matching `load_single_file_diff_view`'s existing
  `set_cursor` on both windows.
- **Non-worktree diff types**: refused, not supported — see R8.

## Out of scope

- Multi-file view follow-through (deferred; multi has the file list as its
  navigation surface).
- Staleness caused by git state or on-disk rewrites rather than buffer switches:
  `git add`/`commit`/`checkout`/`stash` elsewhere, formatters rewriting the file,
  `autoread` pulling it in. That is a separate problem with its own trigger
  question — a worktree write alone cannot change the left side, since `index`,
  `HEAD`, `origin/x`, and the merge base are unaffected by writing a file.
