<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# rk3328/ — RK3328 and RK3228H support

Patches for boards with the RK3328, or with the RK3228H, which is the same SoC
under another name to Linux and U-Boot. A kernel fix goes in `kernel/`, and
U-Boot support for one board goes in `uboot/boards/<board>/`.

| series | patches | what it is for |
|---|---|---|
| `rk3328-fixes` | `kernel/100` | the kernel of any RK3328 board |
| `eaidk-310-loader` | `uboot/boards/eaidk-310/0001` | the U-Boot an EAIDK-310 image ships with |

## kernel/

Written to upstream standards. A patch retires when the kernel the series
targets includes it.

| patch | what it fixes |
|---|---|
| `100-phy-rockchip-inno-usb2-cancel-the-delayed-works-when-probe-fails` | a use-after-free in the USB 2.0 PHY driver, reported as `WARNING: kernel/time/timer.c:1787`. The OTG port schedules a delayed work, and the probe then fails because the host port's supply is not ready, which frees the structure with the timer pending. The patch has devres cancel the works first. |

The warning is a race: it appears only on a boot where the first probe defers.
A test for the fix has to show the deferral (`initcall_debug` prints -517 for
`usb2phy`) and the missing warning in the same boot.

The driver is common to most Rockchip SoCs, and nothing in the fix is specific
to the RK3328.

## uboot/boards/eaidk-310/

| patch | what it does |
|---|---|
| `0001-add-the-eaidk-310-target` | adds `eaidk-310-rk3328_defconfig`: the generic RK3328 target with U-Boot's own DDR initialization |

The generic RK3328 target takes its DDR initialization from Rockchip as a
prebuilt TPL. For the RK3228H, rkbin has that TPL at 333 MHz and at 400 MHz.
Linux has no driver that changes the RK3328's DDR clock, so the TPL's clock is
the one the board keeps.

U-Boot has its own RK3328 DDR initialization, and the ROCK64 uses it for LPDDR3
at 798 MHz. The EAIDK-310 target takes the same driver and the same timings.
Measured on the board with 64 MiB buffers and the display off:

| | rkbin, 333 MHz | this target, 798 MHz |
|---|---|---|
| Fill | 2.40 GB/s | 5.68 GB/s |
| Copy | 0.65 GB/s | 1.32 GB/s |
| Read | 1.43 GB/s | 2.79 GB/s |
| Latency | 272 ns | 173 ns |

Two passes of memtester over 680 MB found no error at 798 MHz, on one board.

License: GPL-2.0-only (kernel) and GPL-2.0-or-later (U-Boot); see `LICENSES/`
at the repo root.
