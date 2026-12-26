# DISCLAIMER - THIS IS FULLY AI GENERATED SLUDGE THAT WAS MADE FOR A VIDEO ON MY YOUTUBE CHANNEL. I HAVE NOT CHECKED THE CODE AT ALL AND EVERYTHING WRITTEN BELOW WAS ALSO DONE WITH CLAUDE. PROCEED WITH THE CLANKER CODE AT YOUR OWN RISK.

----------------------------------------------------------------

# ios-sweet for the Pixel 4a

**Apple's iOS 16 running on a Google Pixel 4a, with the interface drawn on the GPU.**

This is a port of [dipa-studio/ios-sweet](https://github.com/dipa-studio/ios-sweet), which runs iOS 16 on the Redmi Note 10 Pro, to the Google Pixel 4a (`sunfish`). Both phones use the same Qualcomm SM7150 chip (Snapdragon 730G on the Pixel, 732G on the Redmi), so most of the kernel work carries over. The Pixel needed its own boot path, storage wake-up, touch driver, display scaling and CPU clocks, and this fork adds a GPU driver on top.

It runs Apple's open-source XNU kernel (xnu-8796, the iOS 16 generation) with a patch series, and on top of it the **unmodified iOS 16.7.16 (20H392) userland of the iPhone X**: launchd, the system daemons, backboardd, SpringBoard and the stock apps.

The work lives on the [`sunfish`](https://github.com/frokfrdk/ios-sweet/tree/sunfish) branch. Test builds of the GPU libraries are on the [Releases](https://github.com/frokfrdk/ios-sweet/releases) page.

> Experimental bring-up, not a usable phone OS. Many things are missing, and Apple's security model is mostly switched off. It installs into the `userdata` partition and so **erases Android's user data**. No boot or root images are provided: they contain vendor firmware or Apple's files.

## What works

| Area | State |
| --- | --- |
| Boot | Stock Google bootloader (unlocked) → `fastboot boot` of the shim → XNU. Nothing is flashed to the boot partitions |
| CPU | All 8 cores (6× Cortex-A55, 2× Cortex-A76) at maximum clocks through the OSM |
| Storage | UFS host driver (the device is woken from the state the bootloader leaves it in); the iOS root is a journaled HFS+ volume in `userdata`, read/write |
| Display | iOS sees an 828×1792 panel; the display controller's (MDP) hardware scaler stretches it to the Pixel's 1080×2340 |
| GPU | Adreno 618 brought up by our own kernel driver (power, GMU firmware, SMMU, command processor, zap shader). Mesa freedreno runs inside backboardd through `libsweeteagl.dylib`, so Core Animation's OpenGL ES renderer draws the UI on the GPU |
| GUI | Lock screen, home screen, icons, App Library, Control Center, notification center, the system apps open |
| Touch | STMicro FTS (FTM5) controller at I²C `0x49` on GENI SE7, delivered as HID digitizer events |
| Buttons | Power and volume keys; lock and wake work |
| Device identity | iPhone X (`iPhone10,3`): no Home button, gesture navigation |

## What does not work (yet)

- **No Wi-Fi, Bluetooth, cellular, audio, camera, sensors, GPS or Face ID.**
- **Visual glitches from blur effects.** Core Animation's OpenGL ES renderer has no backdrop blur on iOS 16, so frosted-glass "material" layers draw wrong: a black App Library title band and Reminders tab bar, missing search glyphs, a garbled battery glyph.
- **No clean shutdown.** Hold Power to force the phone off.
- **Slow first boot**, and some daemons keep relaunching.
- **Security is off:** permissive code signing (AMFI) and sandbox, a stub key store, no data protection. Do not put anything personal on it.

## How it boots

```
ABL (stock Google bootloader, unlocked)
  -> fastboot boot shim-boot.img              (temporary; LZ4 kernel, text_offset 0x80000, AVB footer)
     -> shim: MMU setup, reads the live FDT, loads the payload
        -> XNU Mach-O + generated Apple Device Tree (ADT) + boot-args (+ GPU firmware for GPU builds)
           -> XNU -> UFS driver -> HFS+ root in the userdata partition
              -> dyld + shared cache -> launchd -> daemons -> backboardd (+ Mesa on the GPU) + SpringBoard
```

The kernel keeps a persistent 4 MiB log ring at the end of `userdata`. It survives a forced power-off and is read back from TWRP with `adb` and `tools/sweet-log.py`.

## Building

The steps follow upstream's, with the Pixel's own pieces:

1. **Kernel:** GitHub Actions on macOS (`.github/workflows/xnu.yml`, Xcode 16, macos-15) fetches xnu-8796 and applies `xnu/patches/` in order.
   ```sh
   gh workflow run xnu.yml -R YOU/ios-sweet --ref sunfish
   ```
2. **GPU libraries:** `.github/workflows/sweetgl.yml` cross-builds Mesa 26.2.5 (freedreno) with the patches in `tools/sweetgl/mesa/`, the GL front end and the EAGL shim (`tools/sweetgl/eagl/`), plus the on-device GPU tests.
3. **Root image:** build the HFS+ root from the iPhone X 16.7.16 IPSW with `tools/mkiosroot.sh`, then apply `tools/sweet-root-tweaks.py` and `tools/sunfish/sunfish-root-tweaks.py` (and `tools/sunfish/sweetgpu-root.py` for the GPU builds).
4. **Boot image:** `bash tools/sunfish/mkboot.sh KERNEL_DIR NAME "extra boot-args"` (in Linux/WSL, from the repo root) builds the Pixel ADT, packs kernel + ADT + boot-args, and adds the LZ4 frame and AVB footer the Pixel bootloader needs. GPU builds also need the Adreno 618 firmware from Google's factory image; it is not in this repository.
5. **Flash and boot:** flash the root to `userdata` as a sparse image without FILL chunks (`tools/sunfish/nofill.py`; the bootloader hangs on FILL chunks), then `fastboot boot` the shim image.

Upstream's [README](https://github.com/dipa-studio/ios-sweet#readme) has the full walkthrough, and `NOTES.md` has the engineering log.

## Pixel 4a patches (on top of upstream's)

| # | What |
| --- | --- |
| 0082 | Wake the UFS device that the bootloader leaves powered down |
| 0083–0085 | STMicro FTS touch driver, its power and status, edge handling for the 1080×2340 panel |
| 0086, 0088 | CPU clocks through the OSM, and a clock monitor |
| 0087, 0089–0090, 0093 | Frame timing, a scaled 828×1792 canvas, then the MDP hardware scaler in place of CPU scaling |
| 0091–0092 | HFS+ clonefile fallback; AMFI boot-arg state, so apps install |
| 0094–0110 | Adreno 618 bring-up in stages: clocks and power, GMU firmware, SMMU, command processor, zap shader |
| 0111–0113 | GPU service, the user client that Mesa talks to, and a 2D blit self-test |
| 0114–0121 | OpenGL plumbing for backboardd, GPU-synchronised framebuffer presents, Xcode 16 build fix |

## Key hardware facts

- SoC: SM7150 (Snapdragon 730G); GPU Adreno 618 (speed bin 146, up to 700 MHz).
- RAM ends at `0x1FCC00000`; the upstream high-memory layout fits unchanged.
- Panel: 1080×2340, continuous refresh from `0x9C000000`, no kick needed.
- Touch: STMicro FTS at I²C `0x49` on QUP SE7; power PM6150 GPIO4, reset TLMM 8, IRQ TLMM 9, switch TLMM 72.
- The bootloader needs the kernel as an LZ4 frame with arm64 `text_offset` 0x80000 and a 64 MiB AVB footer.

## Credits

Based on [dipa-studio/ios-sweet](https://github.com/dipa-studio/ios-sweet). Built on Apple's open-source releases (xnu, IOHIDFamily, libpthread, hfs), [Mesa](https://mesa3d.org) (freedreno), [BearSSL](https://bearssl.org), [blacktop/darwin-xnu-build](https://github.com/blacktop/darwin-xnu-build), [ipsw](https://github.com/blacktop/ipsw), the mainline Linux kernel's Adreno and Qualcomm drivers as a hardware reference, and [TWRP](https://twrp.me). iOS itself is Apple's and is not distributed here.
