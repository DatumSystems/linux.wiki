# Handling Updates from STMicroelectronics

## Why this page exists

Our kernel fork sits on top of STMicroelectronics' `v6.6-stm32mp` branch, which in turn sits on top of Linux 6.6.y stable. Updates from ST arrive a few times a year, each time as a new release tag (`v6.6-stm32mp-r3`, `r3.1`, …). Stable updates arrive far more often, roughly weekly.

The confusion this page removes: **an update from ST is not a new branch.** It's a new tag, merged into a branch that already exists. Once that's clear, every update is the same short routine, and our history stays a series of reviewable, individually revertible merges.

The rule that makes it work: `vendor/stm32mp-6.6` only ever accumulates merges of upstream tags and contains nothing Datum-specific. Our own work lives on `brick-x.y` and never gets pushed backwards into `vendor/`.

```mermaid
flowchart LR
    A["ST pushes<br/>v6.6-stm32mp-r4<br/>(or new commits)"] --> B["git fetch st<br/>(read-only; updates<br/>st/v6.6-stm32mp + tags)"]
    B --> C["inspect<br/>git log --oneline<br/>vendor/stm32mp-6.6..v6.6-stm32mp-r4"]
    C --> D["checkout vendor/stm32mp-6.6<br/>merge --no-ff v6.6-stm32mp-r4"]
    D --> E["push origin<br/>vendor/stm32mp-6.6"]
    E --> F["PR: merge vendor into<br/>brick-6.6 when the product<br/>is ready for it"]
```

## Remotes: what each one is for

| Remote | Points at | Use |
|---|---|---|
| `origin` | `DatumSystems/linux` | The only remote you push to |
| `st` | `STMicroelectronics/linux` | Fetch-only. ST tags and `st/v6.6-stm32mp` |
| `stable` | `gregkh/linux` | Fetch-only. 6.6.y tags `v6.6.NNN` |

Three remotes, permanently. If a guide ever tells you to add a fourth, stop and ask.

## Routine: an ST release

**1. Fetch.** Always safe — it only updates remote-tracking refs and tags; your local branches don't move.

```bash
git fetch st
git tag -l 'v6.6-stm32mp*' | sort -V | tail -5    # anything new?
git verify-tag v6.6-stm32mp-r4                     # if ST signed it (they do)
git log --oneline -5 st/v6.6-stm32mp               # tip of the branch vs the tag
```

If fetch reports `would clobber existing tag`, a local tag disagrees with ST's. Resolve it by hand (`git rev-parse <tag>` and compare with `st/v6.6-stm32mp`) — don't just force.

**2. Merge the tag, not the branch, into the vendor branch.**

```bash
git checkout vendor/stm32mp-6.6
git merge --no-ff v6.6-stm32mp-r4
```

Why the tag and not `st/v6.6-stm32mp`: ST occasionally leaves non-release commits on the branch tip after tagging. Merging the tag makes "what ST shipped" exactly reproducible, and keeps every release one merge boundary.

**3. Resolve conflicts by hand, with one extra rule for device trees.** A `git checkout --theirs` on a whole file under `arch/arm/boot/dts/st/` can silently drop `bootph-*` properties that ST moved out of U-Boot's `*-u-boot.dtsi` in the r3 generation — those are bootloader configuration living in the kernel DT, and losing them costs you a board that doesn't boot. Sanity check before tagging:

```bash
grep -rc 'bootph-' arch/arm/boot/dts/st/ | sort > /tmp/bootph.after
diff /tmp/bootph.before /tmp/bootph.after    # any decrease = investigate
```

**4. Push the vendor branch.**

```bash
git push origin vendor/stm32mp-6.6
```

**5. Promote to the product on its own schedule** — this is a separate PR and, if it carries a user-visible change, a separate tag:

```bash
git checkout brick-6.6
git merge --no-ff vendor/stm32mp-6.6
```

Tag the product branch only, using the upstream version your product now carries: `v6.6.129-datum.10`. Never move a published tag.

## Routine: a stable update

Identical, with `stable` and a stable tag, and **never in the same merge as an ST tag** — one merge, one intent. If a peripheral misbehaves afterwards you must be able to tell whether it came from ST's patches or from 30-odd stable releases.

```bash
git fetch stable
git log --oneline v6.6.129..v6.6.166 -- \
  drivers/ arch/arm/boot/dts/st/ arch/arm/mach-stm32/   # scope the review
git checkout vendor/stm32mp-6.6
git merge --no-ff v6.6.166
```

On a stable merge, also expect:

- **Conflict surface** = files both sides touched in the window. Compute it before you merge:
  `comm -12 <(git diff --name-only v6.6.129 v6.6.166 | sort) <(git diff --name-only v6.6.129 vendor/stm32mp-6.6 | sort)`
- **`.config` drift.** New Kconfig symbols can change behaviour at their defaults: `make olddefconfig && git diff .config`.
- **`uname -r` and module vermagic change,** so every out-of-tree module must be rebuilt. This is the main practical difference from a single-patch cherry-pick, which leaves the version string alone.

## Habits that keep the graph clean

- **Never create a local branch called `v6.6-stm32mp`.** ST's branch is only ever the remote-tracking ref `st/v6.6-stm32mp`. To look at it, detach: `git switch --detach st/v6.6-stm32mp`.
- **Merge, never rebase, anything already pushed.** Adding commits is fine; rewriting shared history is not, and it's what breaks the next merge.
- **Tags are immutable.** The `datum.N` counter exists so you never need to move one. `BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION` in the Buildroot config points at a tag, and Buildroot caches downloads by that name.
- **Don't push upstream or ST tags to `origin`.** Our repo holds our own `v6.6.*-datum.*` releases; anyone can verify an upstream SHA against kernel.org.
- **Never merge stable or ST directly into `brick-6.6`.** Always via `vendor/*`.
- **Don't delete a `vendor/` branch after merging it.** It's permanent; future updates continue on the same branch.

## When ST opens a new kernel line

ST maintains more than one line (there is a `v6.18-stm32mp` alongside ours). A new line is the one case that *does* create branches — as a new pair, never as a re-point of the existing ones:

```bash
git fetch st
git branch vendor/stm32mp-6.18 v6.18-stm32mp-r1
git push -u origin vendor/stm32mp-6.18
git branch brick-6.18 vendor/stm32mp-6.18    # product branch for the new line
```

Don't merge a 6.18 branch into anything 6.6, in either direction. A major-version move is a planned change with its own boot-chain and test work, not a merge you do because a tag appeared.