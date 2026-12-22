---

## Page 1 — Branch and Tag Convention

**The idea:** three kinds of branch, each with one job. Vendor branches hold only what came from outside (ST + stable kernel). Product branches hold our work. `master` is a pointer to whichever tag is currently shipping from the factory.

| Ref | What it is | Rules |
|---|---|---|
| `brick-<ver>` | Product branch for a kernel line (`brick-5.4`, `brick-5.15`, `brick-6.6`) | Only receives merges **from** `vendor/*` and PRs from `dev/*`; gets the release tags |
| `vendor/stm32mp-<ver>` | Our integration branch: ST's release + stable updates. Nothing Datum-specific | Merges only. Never delete it |
| `dev/<topic>` | Scratch / work in progress, cut from `brick-<ver>` | Delete when merged |
| `master` | Points at the commit of the latest factory release tag | Only moves to a tagged commit; a new kernel line is a deliberate `--force-with-lease` move |
| `v<kernel>-datum.<N>` tags | Our releases. Buildroot pins these | **Immutable** — never move or delete |
| `st/v<ver>-stm32mp` | Remote-tracking ref for ST's kernel branch (e.g. `st/v6.6-stm32mp`) | Read-only: fetch only. Not a local branch — never commit, never push |
| `stable/linux-<ver>.y` | Remote-tracking ref for a stable kernel branch (e.g. `stable/linux-6.6.y`) | Read-only: fetch only. Not a local branch |


> `st/*` and `stable/*` are remote-tracking refs created by the fetch refspecs — see them with `git branch -r`, not `git branch`. If you need to look at ST's tree, `git switch --detach st/v6.6-stm32mp`; never create a local branch with that name.

> Upstream release tags (`v6.6-stm32mp-r3.1` from ST, `v6.6.166` from stable) are fetched by name when wanted — `git fetch st tag v6.6-stm32mp-r3.1`. No remote except `origin` has a tag refspec, so only our `-datum.` tags are ever added or removed automatically.

**Two rules that prevent every problem we've had:**

1. Datum work never goes on a `vendor/*` branch, and stable/ST never gets merged straight into `brick-*`. It always goes `st`/`stable` → `vendor/*` → `brick-*`.
2. Only `origin` ever owns our tags. No other remote's refspec mentions `refs/tags/`.

**Remotes — set up once, never edited again**

```bash
git remote -v
# origin  git@github.com:DatumSystems/linux.git   (fetch + push)
# st      https://github.com/STMicroelectronics/linux.git  (fetch; push = no_push)
# stable  https://github.com/gregkh/linux.git              (fetch; push = no_push)
```

`st` and `stable` are fetch-only (`pushurl = no_push`), and neither has a tag refspec — so a fetch can never create, move, or delete a Datum tag.

**Getting a tag** — always by name:

```bash
git ls-remote --tags st 'v6.6-stm32mp*'      # ask what exists
git fetch st tag v6.6-stm32mp-r4             # then pull just that one
git fetch stable tag v6.6.166
```

**Always merge tags, never branch tips.** ST's branch keeps moving after a release; the tag is the release.

**Starting a new kernel line** (e.g. 6.18):

```bash
git fetch st tag v6.18-stm32mp-r1
git branch vendor/stm32mp-6.18 v6.18-stm32mp-r1
git push -u origin vendor/stm32mp-6.18
git branch brick-6.18 vendor/stm32mp-6.18
git push -u origin brick-6.18
```

**Releases** — tag on the product branch, then move `master` to it:

```bash
git checkout brick-6.6
git tag -a v6.6.166-datum.10 -m "6.6.166 + ST r4, kTLS fix"
git push origin brick-6.6 v6.6.166-datum.10
git branch -f master 'v6.6.166-datum.10^{commit}'
git push --force-with-lease origin master
```

Then bump the pin in `nerves_system_brick`: `BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="v6.6.166-datum.10"`.

### How it works

1. **The `stable` branch is never changed by Datum.** ✅ Correct — but be precise: `stable/linux-6.6.y` isn't a branch in our repo at all, it's a remote-tracking ref, read-only, plus `pushurl = no_push` so a push fails. Stable *changes* do come in — merged into our vendor branch, never onto stable's branch.

2. **`st` branches may be changed by Datum** ❌ — never. `st/v6.6-stm32mp` is also a read-only remote-tracking ref. What Datum changes is our **`vendor/stm32mp-<ver>`** branch, which is where ST's release and stable's updates are merged together.

3. **`brick-*` only merges from `st` branches** ❌ — from **`vendor/stm32mp-<ver>`**, and from `dev/*` topic branches via PR. Never directly from `st/` or `stable/`.

## The vocabulary that makes it click

| Name | Whose | Can Datum change it? |
|---|---|---|
| `st/v6.6-stm32mp`, `stable/linux-6.6.y` | ST / Greg, seen through our clone | **No** — remote-tracking refs, updated only by fetching |
| `vendor/stm32mp-6.6` | **Ours** (on `origin`) | Yes — merges of ST tags and stable tags. No product commits |
| `brick-6.6` | **Ours** | Yes — merges from `vendor/*` only, plus PRs from `dev/*` |
| `dev/<topic>` | Ours, scratch | Yes — cut from `brick-*`, merged back into `brick-*`, then deleted |
| `master` | Ours | Moved only to a release tag's commit |

## The three statements, rewritten

1. `st/*` and `stable/*` are read-only views of other people's repos. Fetching moves them; nothing we do changes them.
2. `vendor/stm32mp-<ver>` is ours, and it is *only* ST + stable merges. This is the branch that "absorbs" upstream changes.
3. `brick-<ver>` merges from `vendor/stm32mp-<ver>` (and from `dev/*` PRs). It never merges from `st/` or `stable/` directly.

## Picture

```mermaid
flowchart LR
    ST["st/v6.6-stm32mp<br/>read-only"] --> V["vendor/stm32mp-6.6<br/>ours · merges only"]
    SB["stable/linux-6.6.y<br/>read-only"] --> V
    D["dev/&lt;topic&gt;<br/>ours · scratch"] --> B
    V --> B["brick-6.6<br/>ours · product"]
    B --> T["v6.6.129-datum.9<br/>tag · immutable"]
    T -.-> M["master<br/>pointer"]
```

The one-sentence version: **upstream refs are read-only; `vendor/` absorbs upstream; `brick-` is the product; tags record releases.** Nothing from `st` or `stable` reaches `brick-` except through `vendor/`.
