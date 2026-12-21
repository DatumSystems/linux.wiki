# Branch and Tag Strategy — `DatumSystems/linux`

This repository is our Linux kernel fork for the Nerves-based modems that use `nerves_system_brick`. Its history is a chain: upstream Linux kernel releases are merged by STMicroelectronics into their `v6.6-stm32mp` branch, and we build on top of that. We never rewrite that shared history — we only add to it. Everything downstream of that idea follows from one rule: **we always add commits on top, and we never rewrite commits that have already been pushed.**

We have **three remotes** and that's all we'll ever need. `origin` is our GitHub repo — this is the only one you push to. `st` is STMicroelectronics' kernel repo and `stable` is Greg Kroah-Hartman's stable repo; both are fetch-only, read-only sources of updates. Don't add more remotes, and don't create a second fork for stable integration — integration happens on a branch here, not in a separate repo.

## Branches

| Branch | What it's for | Who commits here |
|---|---|---|
| `brick-6.6` | **The product branch.** This is what is compiled into `nerves_system_brick`. | Product commits and merges, via pull request |
| `vendor/stm32mp-6.6` | **Integration only.** ST's release plus stable kernel updates. Contains nothing Datum-specific. | Merge commits only |
| `fix/*` | Short-lived branches for a single fix or update, deleted after merge. | Anyone |

The idea is that "stuff that comes from outside" and "stuff we wrote" live in different branches, so you can always tell them apart in the history. When a new ST release or stable kernel release arrives, it gets merged into `vendor/stm32mp-6.6` first. When we want it in a product release, we merge `vendor/stm32mp-6.6` into `brick-6.6`. Because the two are kept separate, if a modem peripheral misbehaves after an update, we can see immediately whether the change came from the vendor update or from our own work.

## Tags

Tags mark releases. Ours look like `v6.6.129-datum.9`: the first part is the upstream kernel version it's based on, and `datum.N` is our own counter that only ever goes up. **Tags are permanent — never move, delete, or re-point a published tag.** The firmware build pulls the kernel by tag name, and if a tag ever changed, two machines building "the same" firmware would get different code. If something needs fixing, make a new tag with a higher counter.

Tags starting `v6.6.166` or `v6.6-stm32mp-r3.1` (with no `-datum.`) come from upstream and ST. They arrive automatically when you fetch. **Never push those to `origin`.** Our repo only holds our own tags; the upstream tags are just there so we can point at them.

## Rules everyone should follow

- **Don't rebase, amend, or force-push anything that's already on `origin`.** Adding new commits is fine; rewriting old ones is not. In a GUI, this means never use "rewrite history," "squash pushed commits," or a "force push" button on a shared branch.
- **Never commit directly to `brick-6.6`.** Work on a `fix/` branch and open a pull request. Keep `vendor/*` merges as their own pull request.
- **Never put our own product work onto a `vendor/*` branch.** Those branches mirror what ST and the stable kernel shipped, so keep our changes out of them.
- **Resolve conflicts by hand.** If a merge shows a conflict, do not walk away with "use theirs" or "use mine" applied to a whole file. For files under `arch/arm/boot/dts/st/`, look carefully before discarding anything — some lines there (properties starting `bootph-`) are actually bootloader configuration, and dropping them can stop the board from booting. Ask on the PR if you're unsure.
- **Small and reviewable beats fast.** A 10-line fix for one security issue should be its own pull request and its own tag, not bundled with a big kernel update.

## If you need a clean working copy

Don't clone the repository a second time and don't fork it again. Use a second checkout of the same repo instead (in a GUI: open the repo, then check out `vendor/stm32mp-6.6`; or from a terminal, `git worktree add ../linux-vendor vendor/stm32mp-6.6`). Same history, same tags, no extra remotes to keep in sync.