# Page 5 — Identifying and Porting Datum Changes

When upstream moves (ST releases a new kernel line, e.g. 6.6 → 6.18) you need to know exactly which commits are *ours* and carry them onto the new base. This page is the procedure.

## The rule that makes it possible

Upstream changes arrive only through `vendor/stm32mp-<ver>` merges. Datum changes arrive only through `dev/*` merges or direct commits on `brick-<ver>`. So every commit on a product branch is one of two things, and git can tell them apart with no labels:

- **reachable from `vendor/stm32mp-<ver>`** → came from ST or stable
- **not reachable from `vendor/stm32mp-<ver>`** → Datum's

```mermaid
flowchart BT
    V["vendor/stm32mp-6.6<br/>ST tags + stable tags"] --> M["merge (--no-ff)"]
    D["dev/topic<br/>Datum work"] --> M2["merge (--no-ff)"]
    M --> B["brick-6.6"]
    M2 --> B
    B -.->|"git log vendor..brick"| X["Datum delta only"]
```

**Keep this rule and the delta is always computable:** never commit Datum work onto `vendor/*`, and never merge upstream directly into `brick-*`.

## Seeing the Datum delta

```bash
cd ~/dev/brick/br/github/datum/linux

# the commits (the answer)
git log --oneline --no-merges vendor/stm32mp-6.6..brick-6.6

# the files Datum changed — NOTE the three dots
git diff --stat vendor/stm32mp-6.6...brick-6.6

# the shape of the merge history
git log --oneline --first-parent brick-6.6 | head -30
```

Two dots vs three dots matters:

| Command | Shows |
|---|---|
| `git diff vendor..brick` | everything different between the trees — upstream included. **Not** what you want |
| `git diff vendor...brick` | only what changed on the brick side since they diverged = **Datum-only** |

## Same kernel line: nothing to extract

A new ST tag or a new stable release on the same 6.6 line is just Page 2 or Page 3: merge the tag into `vendor/stm32mp-6.6`, merge vendor into `brick-6.6`. Datum's commits stay where they are; git carries them along. Only a **change of kernel line** needs the work below.

## Porting to a new kernel line

```bash
# 1. new vendor branch from the new ST tag
git fetch st tag v6.18-stm32mp-r1
git branch vendor/stm32mp-6.18 v6.18-stm32mp-r1
git push -u origin vendor/stm32mp-6.18

# 2. new product branch, seeded from the new vendor base
git switch -c brick-6.18 vendor/stm32mp-6.18

# 3. replay the Datum delta onto it
git cherry-pick $(git rev-list --no-merges --reverse \
  vendor/stm32mp-6.6..brick-6.6)

# 4. publish
git push -u origin brick-6.18
```

`git rebase --onto` does the same job:

```bash
git switch -c brick-6.18 brick-6.6
git rebase --onto vendor/stm32mp-6.18 vendor/stm32mp-6.6
```

**Two cautions:**

- **Only do this on a new branch.** It rewrites product commits onto a new base — never run it on a published `brick-*` branch. `brick-6.18` gets new SHAs for the product commits; that's fine, nothing has shipped from it.
- A rebase flattens `dev/*` merge commits (content preserved, grouping lost). Use `--rebase-merges` if you want the grouping kept, or cherry-pick the commit list instead. `brick-6.6` keeps the original graph either way.

## Check the port came across intact

`range-diff` compares old delta against new delta, patch by patch:

```bash
git range-diff vendor/stm32mp-6.6..brick-6.6 \
               vendor/stm32mp-6.18..brick-6.18
```

Anything that changed meaning (rather than just context) shows up with `!`.

## Upstream fixes sitting in the delta

A cherry-picked upstream fix (like the kTLS patch) is on `brick-*`, so it appears in the delta — but the new base already has it. Find and drop those before porting:

```bash
# '-' = patch already exists upstream, '+' = genuinely ours
git cherry -v vendor/stm32mp-6.6 brick-6.6

# only the ones you still need
git log --oneline --no-merges --cherry-pick --right-only \
  vendor/stm32mp-6.6...brick-6.6
```

Cherry-picked commits made with `-x` also carry `(cherry picked from commit …)` in the message, so they're easy to spot: `git log --grep='cherry picked from'`.

## Finishing a port

Same as Page 4 from here: build, bench-test, tag the new line, then move `master` to it if it becomes the factory release.

```bash
git tag -a v6.18.37-datum.1 -m "6.18.37, ST v6.18-stm32mp-r1"
git push origin brick-6.18 v6.18.37-datum.1
```

The old `brick-6.6` line stays alive and untouched — it's still what ships until the 6.18 release is proven.

## Keeping the delta portable

- **Keep it small.** Every Datum commit is something to port and retest on the next line. Upstream general fixes; keep only board DTS, out-of-tree drivers and product config on `brick-*`.
- **Merge `dev/*` with `--no-ff`** so topics stay grouped and the delta reads as a list of topics.
- **Don't squash published commits** — you lose the ability to tell which change came from which dev branch.
- **Diff between release tags** when you need "what changed since the last release": `v6.6.129-datum.9..v6.6.166-datum.10`.

## Cheat sheet

```
Datum's delta                     git log --no-merges vendor/stm32mp-6.6..brick-6.6
Files Datum touched               git diff --stat vendor/stm32mp-6.6...brick-6.6
Already upstream?                 git cherry -v vendor/stm32mp-6.6 brick-6.6    ('-')
Port to a new line                git switch -c brick-6.18 vendor/stm32mp-6.18
                                  git cherry-pick $(git rev-list --no-merges --reverse \
                                    vendor/stm32mp-6.6..brick-6.6)
Check the port                    git range-diff vendor/stm32mp-6.6..brick-6.6 \
                                      vendor/stm32mp-6.18..brick-6.18
```