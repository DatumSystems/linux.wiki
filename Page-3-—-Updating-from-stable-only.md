## Page 3 — Updating from stable only

When you want a newer 6.6.y. Same shape as Page 2, different remote.

```bash
cd ~/dev/brick/br/github/datum/linux

# 1. What's new
git ls-remote --heads stable refs/heads/linux-6.6.y
git fetch stable tag v6.6.166
git rev-parse 'v6.6.166^{commit}'
git log --oneline -1 stable/linux-6.6.y     # should match the tag

# 2. See what it touches on the paths we care about
git log --oneline v6.6.129..v6.6.166 -- \
  drivers/clk/stm32* drivers/dma/stm32* drivers/net/ethernet/stmicro/ \
  drivers/serial/stm32* drivers/spi/spi-stm32* drivers/i2c/busses/i2c-stm32* \
  drivers/iio/adc/stm32* drivers/crypto/stm32/ drivers/pinctrl/stm32/ \
  drivers/rpmsg/ drivers/remoteproc/ drivers/tee/ \
  arch/arm/boot/dts/st/ arch/arm/mach-stm32/

# 3. Conflict surface = files both sides touched
comm -12 <(git diff --name-only v6.6.129 v6.6.166 | sort) \
         <(git diff --name-only v6.6.129 vendor/stm32mp-6.6 | sort)

# 4. Merge (rehearse first if the list above is long)
git checkout vendor/stm32mp-6.6
git merge --no-commit --no-ff v6.6.166     # review; then either commit or:
# git merge --abort
git commit                                   # once happy

# 5. Push the vendor branch
git push origin vendor/stm32mp-6.6
```

**Only stable, never ST, in this merge** — one merge, one reason. If a modem peripheral misbehaves afterwards you need to know which of the two caused it.

**After a stable merge, check `.config`:** new Kconfig symbols can change behaviour at their defaults.

```bash
make olddefconfig
git diff .config        # expect changes only in the symbols you know about
```

There are no loadable modules in our kernel (`CONFIG_MODULES` is not set), so there is no module rebuild step — unlike most stable-update guides.

---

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