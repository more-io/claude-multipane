---
name: sync-panes-with-develop
description: Use this skill when the user asks to bring the pane worktrees up to date with the integration branch — phrases like "sync panes", "panes mit develop syncen", "alle panes aktualisieren", "sync worktrees with main". Reads the project layout (integration branch, pane count, worktree paths) from panes.conf, so it works for any integration branch (develop/main).
---

# Sync Pane Worktrees with the Integration Branch

Brings each pane worktree up to date with the latest integration branch. Reports per-pane status and merges the integration branch into clean panes.

## Project layout (from config)

Read the current project from `~/.claude/panes.conf` — fields: `<name> <main-worktree> <main-branch> <pane-count> <tmux-target-prefix>`. Pick the line whose `<main-worktree>` is a prefix of the session cwd (or the only line). Then:
- **Integration worktree** = `<main-worktree>` (branch `<main-branch>`, the source of truth)
- **Pane worktrees** = `<main-worktree>_pane1` .. `_pane<pane-count>` (branches `pane1` .. `pane<N>`)

Below, `M` = `<main-branch>`, `WT` = `<main-worktree>`, `N` iterates `1..<pane-count>`.

## Steps

1. **Fetch + fast-forward the integration worktree**
   ```bash
   git -C "$WT" fetch origin && git -C "$WT" pull origin "$M" --ff-only
   ```

2. **For each pane** — run these checks in parallel (one Bash call per pane):
   - Working-tree status: `git -C "${WT}_paneN" status --porcelain`
   - Commits behind: `git -C "${WT}_paneN" rev-list --count paneN..$M`
   - Commits ahead (local work): `git -C "${WT}_paneN" rev-list --count $M..paneN`

3. **Decide per pane**:
   - **Dirty (uncommitted changes)** → SKIP, report "dirty, skipped"
   - **Behind > 0, clean** → merge the integration branch with `--no-ff`
   - **Up to date** → report "up to date"
   - **Ahead > 0, clean** → still merge the integration branch with `--no-ff` (catches the pane up while keeping its own commits)

4. **Merge the integration branch into each eligible pane**:
   ```bash
   git -C "${WT}_paneN" merge "$M" --no-ff -m "Merge $M into paneN"
   ```

5. **Handle conflicts** — if a merge reports conflicts, STOP for that pane and report them. Do NOT auto-resolve; leave the merge in progress.

6. **Report a final summary** per pane: up to date / merged N commits / dirty (skipped) / conflict (manual fix needed).

## Important rules

- **NEVER push** after merging — that's a separate, explicit user action.
- **NEVER `git checkout` / `git restore`** on dirty worktrees — uncommitted work could be lost.
- **Always use `--no-ff`** so the merge commit is visible.
- **Run pane checks in parallel** (one Bash call per pane in a single message) for speed.
- Use `git -C <path>` throughout — never `cd` into a worktree.
- **Be precise about which pane is dirty** — name the modified files so the user can decide.

## Stale unmerged work (Tobias, 19.11.2026: "Sowas zukünftig verhindern")

pane6 held eight finished #1885 commits from 16.11. for three days; meanwhile
other panes changed the same docs and the merge turned into a conflict.
On EVERY sync, for every pane (MacBook and Mini) with `ahead > 0`, read the
age of its oldest unmerged commit:

```bash
git -C "${WT}_paneN" log --no-merges --reverse --format=%ct "$M"..HEAD | head -1   # epoch of the oldest ahead commit (merge commits from earlier syncs don't count)
```

Older than 24 h → name it in the sync summary AND send the pane a node-msg
task: merge develop, resolve, test, report for the merge into develop the
same day. Never resolve another pane's content conflict yourself; abort the
merge and hand it back.

## When to abort

- Conflict during a merge → STOP, report the pane + conflict markers, leave the merge in progress.
- The integration worktree itself has uncommitted changes → STOP, ask the user.
- Network failure during fetch → retry once, otherwise report.

## Mac mini panes are part of "all panes" (Tobias, 04.10.2026)

"Nach einem Bump alle Panes in sync, und vor der Nightly" means BOTH machines.
After the MacBook panes above, run the same flow on the Mac mini over ssh:

```bash
ssh macmini1 'cd ~/Developer; for d in fourlater_mm_pane1 fourlater_mm_pane2 fourlater_mm_pane3 fourlater_mm_pane4 fourlater_mm_pane5 fourlater_mm_pane6; do
  git -C $d fetch -q origin
  b=$(git -C $d rev-parse --abbrev-ref HEAD)
  echo "$d ($b): dirty=$(git -C $d status --porcelain | grep -v "^??" | wc -l | tr -d " ") behind=$(git -C $d rev-list --count HEAD..origin/develop) ahead=$(git -C $d rev-list --count origin/develop..HEAD)"
done'
```

Then merge `origin/develop` (not a local `develop` ref, which is stale there)
with `--no-ff` into every clean pane. Rules that differ from the MacBook:

- The mini panes often carry commits that reached develop as CHERRY-PICKS
  (different SHAs, same subject). Those conflict on merge. Resolve toward
  develop (`-X theirs`) ONLY after checking that every ahead commit's subject
  exists in `origin/develop`; afterwards `git diff --stat origin/develop` must
  be empty. A `-X theirs` merge can still duplicate a block that was auto-merged
  (mm-pane6, 04.10.2026): if the diff is not empty, take develop's file.
- A pane with genuinely unmerged commits is NOT overridden; report it (mm-pane5
  on 04.10.2026 held four docs commits from 01.10.).
- Untracked files that develop meanwhile tracks block the merge; move them to
  `~/Developer/<pane>-untracked-backup-<date>/`, never delete.
- Same two times as the MacBook: right after a bump, and every evening before
  the nightlies (MacBook 03:00, mini 04:30).
