## Page 2 — Updating from ST only

When ST publishes a new `v6.6-stm32mp-rN` tag. Nothing here touches stable.

```bash
cd ~/dev/brick/br/github/datum/linux

# 1. What's new from ST
git ls-remote --tags st 'v6.6-stm32mp*' | sed 's|.*refs/tags/||' | sort -V | tail -5
git fetch st tag v6.6-stm32mp-r4
git verify-tag v6.6-stm32mp-r4
git log --oneline -5 st/v6.6-stm32mp        # ST's branch tip vs the tag

# 2. Merge into the vendor branch (tag, never the branch tip)
git checkout vendor/stm32mp-6.6
git merge --no-ff v6.6-stm32mp-r4

# 3. Push the vendor branch
git push origin vendor/stm32mp-6.6
```

**If there are conflicts:** resolve by hand. Do **not** take one side for a whole file. In `arch/arm/boot/dts/st/`, ST keeps bootloader-critical `bootph-*` properties in the kernel DTS — dropping them stops the board booting. Check before you commit:

```bash
grep -rc 'bootph-' arch/arm/boot/dts/st/ | sort > /tmp/bootph.after
diff /tmp/bootph.before /tmp/bootph.after     # any decrease = investigate
```

(Record `/tmp/bootph.before` before merging: `grep -rc 'bootph-' arch/arm/boot/dts/st/ | sort > /tmp/bootph.before`.)

Promoting to the product branch is a separate step — see **Page 4**. Don't do it in the same sitting as the merge.
