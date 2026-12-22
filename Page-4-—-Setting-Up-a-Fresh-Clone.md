# Page 4 — Setting Up a Fresh Clone

For a new machine, or replacing a working copy. Clone **your** repo (`origin`); never clone ST's or gregkh's.

```bash
cd ~/dev/brick/br/github/datum
git clone git@github.com:DatumSystems/linux.git
cd linux
```

You'll have `origin` and your branches. Now add the two upstream remotes and their refspecs.

## 1. Add the remotes

```bash
git remote add st https://github.com/STMicroelectronics/linux.git
git config --replace-all remote.st.fetch '+refs/heads/v*-stm32mp:refs/remotes/st/v*-stm32mp'
git config remote.st.tagOpt --no-tags
git config remote.st.pushurl no_push

git remote add stable https://github.com/gregkh/linux.git
git config --replace-all remote.stable.fetch '+refs/heads/linux-*:refs/remotes/stable/linux-*'
git config remote.stable.tagOpt --no-tags
git config remote.stable.pushurl no_push
```

**No tag refspecs on either remote.** That's deliberate — a tag glob would let a fetch prune Datum release tags. Tags are fetched by name when wanted.

## 2. Turn prune off

```bash
git config fetch.prune false
git config --unset fetch.prune     # or leave it unset; either is fine, just not true
```

Also turn *Prune* off in SmartGit's fetch preferences (Preferences → Commands → Fetch) — it passes `--prune` on the command line regardless of config.

## 3. Fetch everything

```bash
git fetch --all
git branch -r | grep -E ' (st|stable)/'     # 7 st/ lines, ~130 stable/ lines
```

Tags come along with the clone from `origin`. If any are missing:

```bash
git fetch origin '+refs/tags/*:refs/tags/*'
```

## 4. Local branches

```bash
git checkout brick-5.15          # creates a local branch tracking origin/brick-5.15
git checkout brick-6.6
git checkout brick-5.4
git checkout vendor/stm32mp-6.6
git checkout vendor/stm32mp-5.15
git checkout vendor/stm32mp-5.4
git checkout brick-5.15          # back to the current release branch
```

Only ever work on `dev/<topic>` branches cut from `brick-<ver>`, and merge them back — never commit directly to `brick-*` if you can avoid it.

## 5. Verify

```bash
git remote -v
# origin  git@github.com:DatumSystems/linux.git (fetch/push)
# st      https://github.com/STMicroelectronics/linux.git (fetch) / no_push (push)
# stable  https://github.com/gregkh/linux.git (fetch) / no_push (push)

git config --get-regexp '^remote\.(st|stable)\.'
git config --show-origin --get fetch.prune
git tag -l '*datum*' | wc -l              # ~34
git ls-remote --tags origin | grep -c datum   # same count
git status                                 # clean tree
```

Expected: `st` and `stable` show `no_push` for push, one `fetch` line each, `tagopt --no-tags`, no tag refspec, prune not `true`, and the Datum tag count matches between local and remote.

## 6. One-time things that live on GitHub, not in the clone

You can't set these from the command line — do them once in the repo settings:

- **Default branch:** `brick-5.15` (the current release). Not `master`.
- **Branch protection:** `brick-*` (PR required), `vendor/*` (no force-push, no delete), `master` (no delete).
- **Tag ruleset:** block deletions and force-updates for `v*-datum.*`, `datum-*`, `*mark*`, `*spi2dbg*`.

## Notes

- `master` is a pointer to the latest factory release tag — never commit on it, never branch from it. Work from `brick-<ver>`.
- `git ls-remote --tags st 'v6.6-stm32mp*'` tells you what ST has published without fetching anything.
- If `git remote -v` shows a remote with no URL, that's a stale config section: `git remote remove <name>`.
- If a fetch ever reports `[deleted]` for a `-datum.` tag, stop and check the refspecs — that means a remote has a tag refspec it shouldn't.