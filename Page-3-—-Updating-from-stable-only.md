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
  drivers/mmc/ drivers/usb/ drivers/net/phy/ drivers/net/8021q/ \
  drivers/nvmem/ drivers/mfd/ drivers/hwspinlock/ drivers/watchdog/ drivers/rtc/ \
  net/tls/ net/core/ net/8021q/ drivers/base/ drivers/of/ fs/ kernel/arch/arm/boot/dts/st/ arch/arm/mach-stm32/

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
