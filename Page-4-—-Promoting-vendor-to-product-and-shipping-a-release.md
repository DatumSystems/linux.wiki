## Page 4 — Promoting vendor to product and shipping a release

Do this when `vendor/stm32mp-6.6` has whatever you want in it (ST only, stable only, or both) and you're ready to put it in a build.

```bash
cd ~/dev/brick/br/github/datum/linux

# 1. Check what you're about to bring in
git log --oneline brick-6.6..vendor/stm32mp-6.6
git rev-list --left-right --count brick-6.6...vendor/stm32mp-6.6

# 2. Merge vendor into the product branch
git checkout brick-6.6
git merge --no-ff vendor/stm32mp-6.6

# 3. Build and test before tagging
```

**Test list** (at minimum, on the bench board): serial console boot; Ethernet/stmmac; USB; UART + RS485; DMA; suspend/resume; rproc/M4 if used; watchdog; RTC; storage; and — for a stable or ST bump with DTS changes — confirm the board still boots with the same DT.

**Then tag and publish:**

```bash
git tag -a v6.6.166-datum.10 -m "6.6.166, ST v6.6-stm32mp-r4"
git push origin brick-6.6 v6.6.166-datum.10

# master = latest factory release
git branch -f master 'v6.6.166-datum.10^{commit}'
git push --force-with-lease origin master
```

**Then the Nerves side:**

```bash
cd ~/dev/brick/nerves/nerves_system_brick
# edit: BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="v6.6.166-datum.10"
# build, test, release the Nerves system
```

**Housekeeping after a release:**

```bash
git bundle create ~/datum-linux-tags-$(date +%F).bundle --tags   # tag backup
git ls-remote --tags origin > ~/datum-linux-tags-$(date +%F).txt # snapshot
```

**If something is wrong, roll back by shipping the previous tag.** Don't move or delete the new one — the previous Nerves system still builds from it.

**Never use `git push --mirror` or `git push --prune` to `origin`.** Those are the only routine commands that can delete a release tag. Tags are protected on GitHub by a tag ruleset (`v*-datum.*`, `datum-*`, `*mark*`, `*spi2dbg*`) — keep it in place.