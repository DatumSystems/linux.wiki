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

