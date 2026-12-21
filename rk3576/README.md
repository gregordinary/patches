<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# rk3576/ — RK3576 support

Patches the RK3576 needs on top of mainline: a kernel-fix series (`rk3576-fixes`), the
out-of-tree RGA driver (`rk3576-rga`), the NPU series (`rk3576-npu`), the ffmpeg series
that lets 10-bit frames leave the decoder (`rk3576-media`), and out-of-tree u-boot series
(recovery/USB-flash, USB host, HDMI display).

Two series take files from elsewhere in this repo rather than duplicating them.
`rk3576-fixes` takes `media-accel/kernel/083` (SPS RPS bounds), shared verbatim, so it
retires from both SoCs at once when an upstream equivalent lands, and `086` and `087`,
Daniel Golle's rkvdec HEVC fixes, which are not SoC-specific and sit beside it. `rk3576-media` is entirely
cross-series: it carries no files of its own, taking `media-accel/ffmpeg` `0001`, `0002`,
`0005`, `0013` and `0016` — see [`media-accel/ffmpeg/`](../media-accel/ffmpeg/README.md).
`media-accel/kernel/082` is the one candidate that **cannot** be shared: its context
carries the RK3588 multicore split's signatures, so this SoC gets `kernel/105` instead.

## kernel/

Standalone fixes for the RK3576's upstream drivers, applied on top of a mainline
kernel by the `rk3576-fixes` series. Written to upstream standards (mbox format)
and meant to leave this repo once they reach the stable series the series targets.

| patch | what it fixes |
|---|---|
| `kernel/101-arm64-dts-rk3576-gpu-power-domain-label` | adds a `pd_gpu` label to the RK3576 GPU power-domain node so a board can attach `vdd_gpu_s0` with `domain-supply` (the H96 board DTS does). |
| `kernel/102-arm64-dts-rk3576-cpu-caches` | describes the CPU caches, which the SoC dtsi omits entirely — the kernel reports `cacheinfo: Unable to detect cache hierarchy for CPU 0` and leaves `/sys/devices/system/cpu/cpu*/cache` empty. L1 per core plus a per-cluster unified L2, using the TRM's geometry for the A53 and A72 clusters. |
| `kernel/103-asoc-rockchip-sai-reapply-routing-on-resume` | makes `rockchip,sai-tx-route` take effect at all. The SAI driver programs `SAI_PATH_SEL` once from probe and the value does not survive to the running device, so the register reads its reset mapping whatever the property says — a board whose codec sits on an SDO port the reset mapping does not drive gets a card that streams correctly into silence. Re-applies the routing from `runtime_resume`, which also keeps it across PM cycles. Every in-tree board describes the identity mapping the register already holds, so none of them can observe the bug. |
| `kernel/104-media-rkvdec-vdpu383-read-cache` | arms the VDPU383's three reference read caches. The vendor driver configures, invalidates and bounds them before every decode; the mainline HEVC and H.264 backends issue no cache configuration at all, and cannot — probe maps only the `"function"` and `"link"` reg regions, so the window those registers live in is never mapped, though `rk3576.dtsi` has described it (`"cache"`, 0x27b00600) all along. The caches serve reads only, so decoded output is unchanged; a `read_cache` module parameter measures the two configurations against each other without a rebuild. |
| `kernel/105-media-rkvdec-map-rcb-sram-through-dma-api` | stops concurrent 4K decodes colliding in the IOMMU. `rkvdec-rcb.c` invents an IOVA for the decoder's row-column-buffer SRAM window, truncates it to 32 bits, and reserves nothing with the DMA allocator — so once enough concurrent streams walk the allocator past 2 GiB it hands out the address the RCB mapping already took: `iova: 0x80780000 already mapped to 0x3ff88000 cannot remap`, where `0x3ff88000` is `sram@3ff88000`'s `rkvdec-sram@0` in `rk3576.dtsi`. The stream that loses reports `Cannot allocate memory` and dies; the others carry on. Maps the window through `dma_map_resource()` instead, so the allocator knows about it. The RK3588 fix (`media-accel/kernel/082`) is the same change but does not apply here — its hunks carry the multicore split's `rkvdec_free_rcb(rkvdec, core)` and `iommu_global_domain`, where this single-core SoC keeps mainline's `rkvdec_free_rcb(ctx)` and `dev->iommu_domain` — so this is a port written against the single-core signature. Validated on the H96 MAX M9: 600 stream starts over 40 ramp cycles of one to five concurrent 4K HEVC decodes, stepping the count up immediately after each smaller batch exits, with zero collisions and zero new kernel log lines. That excludes the previously observed 2-in-145 rate at p = 2.4e-4. |
| `kernel/108-media-rkvdec-guard-null-context-in-irq-handler` | stops `rkvdec_irq_handler()` dereferencing a NULL context. It resolves the current job with `v4l2_m2m_get_curr_priv()` and hands the result straight to a variant handler that opens with `ctx->dev`, and that function returns NULL when no job is current. Nothing in the decode path can reach it, but 109 submits work of its own with no context behind it, so this is 109's prerequisite as well as a robustness fix in its own right. Written to stand alone, with no erratum context, so it can be offered upstream separately. |
| `kernel/109-media-rkvdec-vdpu383-powerup-warmup` | fixes RK3576 hardware H.264 decode, which is otherwise wrong for a whole power cycle at a time. The corrupt rows are an H.264 normal-filter deblock applied to a horizontal edge the stream does not have, with the p side reading zero; the threshold it clips against is latched when the power domain comes up, and nothing programmed per run or allocated per context moves it. Decodes a canned 2x2 H.264 IDR frame from `runtime_resume` — the one point that precedes every decode of the power cycle — which is what the vendor driver's own RK3576-only workaround does (`mpp_hack_rk3576.c`, Ding Wei; the canned slice, its parameter set, the buffer layout and the register values the job keeps are that workaround's), reaching the block the way a codec backend runs a decode: the register image written into the function window, `DEC_ENABLE` kicked, the completion polled. What the block needs is to *complete* a decode, so the job carries only the decode mode, a core timeout, the stream and the frame to write it into: enabling the link engine without submitting a job is worth nothing (129/400 against a control's 133/400, p = 0.82), and dropping the core timeout leaves a job that reports ready without decoding and does not fix anything (134/400, p = 0.22), while the RCB pointers, the error-processing word and the CABAC masks are each removable at 0/400. How the job reaches the block makes no difference — the vendor submits the same job through the link-mode engine, which as a repair arm cleared 33 of 33 latched power-ups against the direct kick's 36 of 36 — so it carries neither the link node nor the link-mode control registers. Measured against an interleaved control on the H96 MAX M9, taking the power-up as the trial: **0/400 against the control's 128/400**, CMH stratified in blocks of rounds p = 1e-34, HEVC bit-exact in every arm; the same job through link mode measured 0/400 against 126/400. The vendor-shaped job it grew out of read 0/173 against 40/173 over five campaigns at 1080p and 4K (CMH p = 6e-11) plus 0/200 on a soak. The job as it stands then soaked 200 further power-ups alternating 1080p and 4K on a kernel carrying it unconditionally, none corrupt and no warm-up warning; what it has not had is the 8.5 hour sleep test. Silent when it works; warns on a warm-up timeout or a non-zero error status — and that warning matters, because a job the block never completes leaves it unable to decode either codec for the rest of the power cycle. |
| `kernel/112-media-rkvdec-vdpu383-complete-refused-hevc-requests` | completes the controls of a request the VDPU383 HEVC back end refuses for missing RPS controls. Without that the request never completes: the player waits on it for good and `MEDIA_REQUEST_IOC_REINIT` fails with `-EBUSY`. Daniel Golle's, patch 2 of his HEVC RPS series v2 as posted to linux-media; it follows `media-accel/kernel/086` (patch 1), which applies the request before the run looks up its controls. |
| `kernel/113-mfd-rk8xx-poweroff-before-efi-power-off` | lets `poweroff` cut power on a board booted through EFI. On arm64 the EFI driver registers its power-off handler whenever firmware reports runtime services, and that handler runs ahead of the RK8xx one; no Rockchip firmware powers the board off, so the system spins in the final PSCI call instead. Moves the RK8xx handler ahead of the EFI one. Heiko Stuebner's patch, as posted to linux-rockchip. |
| `kernel/114-drm-bridge-dw-hdmi-qp-audio-eopnotsupp` | makes the dw-hdmi-qp audio callbacks return `-EOPNOTSUPP` rather than `-ENODEV` while the TMDS rate is unknown, which ASoC does not log as an error. `247695b19afc` from drm-misc-next, cherry-picked; 115 builds on it. |
| `kernel/115-drm-bridge-dw-hdmi-qp-serialize-audio-with-phy` | stops an HDMI audio callback touching the controller after the display path has powered the PHY down, which raises an asynchronous SError and panics the kernel; PipeWire reaches it by closing the HDMI sink when a display is disabled or at reboot. Serializes the callbacks with PHY enable and disable under a mutex and treats a zero TMDS rate as a PHY that is off. Frank Zhang's patch, v9 as posted to dri-devel. |
| `kernel/110-arm64-dts-rk3576-rga2-nodes` | describes the two RGA2 raster accelerator cores, at `0x27920000` and `0x27930000`, each behind its own IOMMU — four nodes on the vendor `rockchip,rga2` binding. Upstream describes none of them, so the hardware is dark even though the SoC's VPU power domain already claims all four of their clocks. Ships in `rk3576-rga` rather than `rk3576-fixes`: a build that asked for no 2D capability has no consumer for the driver these nodes bind. |

When upstreaming 101, the in-tree RK3576 boards with a GPU rail (e.g. armsom-sige5)
should also gain `domain-supply = <&vdd_gpu_s0>` in the same series: the kernel enables
the GPU domain's rail with the domain only for a board that names it.

## u-boot

Out-of-tree u-boot patches for the RK3576: recovery paths back into USB flashing, a
USB host stack, and an HDMI display stack, on top of mainline u-boot.

Three series select subsets of one patch set. `drd0` (the USB 3.0 OTG port) is the
rockusb/ums device port in all three; the USB host runs on `drd1` — u-boot has no
runtime OTG role switch on these nodes, so a single controller cannot be both a host
and a gadget, and splitting the roles across the two controllers gives both at once.
The series differ by how far each goes beyond booting:

| series | drd0 | host + display | autoboots | what it is for |
|---|---|---|---|---|
| `rk3576-loader` | device (rockusb/ums) | no | — | flash and dump driven from a laptop |
| `rk3576-display` | device (rockusb/ums) | yes | 5 s | the u-boot an image ships with |
| `rk3576-util` | device (rockusb/ums) | yes | never | recovery/bring-up tool: boot menu, diagnostics, verification |

The list in each `series` file is the authoritative apply order; the numeric filename
prefixes only make the directory read in that order. Two files share prefix `0013` — they
are alternatives at the same point in the apply order, and no series takes both.

Those three are SoC-generic: they patch only the `rk3576-generic` control DTB and
defconfig, so their payload is identical on any RK3576 board. A board that needs
board-specific u-boot support gets its own series that layers a board patch (from
`uboot/boards/<board>/`) on a SoC-generic series:

| series | base | adds |
|---|---|---|
| `h96-max-m9-util` | `rk3576-util` | the H96 MAX M9's GMAC0 ethernet (`dhcp`/`tftp`/`ping`) |

## uboot/

| patch | what it does |
|---|---|
| `0001-rockchip-enter-rockusb-loader-mode-on-BOOT_LOADER-re` | `reboot loader` from Linux comes back up in rockusb mode — the software path back to USB flashing |
| `0026-rockchip-rk3576-generic-enable-preboot-for-the-reboo` | `USE_PREBOOT`, without which `main_loop` never runs the command that `reboot loader` and `reboot ums` arm, and the board boots normally |
| `0002-rockchip-rk3576-generic-enable-SARADC-download-key` | grounding the recovery button at boot enters BootROM download mode — the hardware path, works when Linux will not boot |
| `0003-rockchip-match-the-SARADC-by-driver-not-by-node-name` | the download key's ADC lookup finds the RK3576 SARADC at all; upstream matches by DT node name, which no SoC since rk3568 uses |
| `0025-rockchip-widen-the-download-key-ADC-window-for-12-bi` | the pressed key actually registers: the raw 0..30 window was sized for 10-bit SARADCs, but RK3576's 12-bit ADC reads a press at ~41, so the window is widened to 100 |
| `0004-rockchip-rk3576-generic-build-the-maskrom-USB-boot-i` | binman emits the CODE471/CODE472 payloads, so this u-boot can run from RAM with nothing written to storage |
| `0005-arm64-emit-the-current-phase-s-text-base-in-_TEXT_BA` | each phase advertises the text base it is linked at, which the BootROM honours when placing the CODE472 download |
| `0006-rockchip-rk3576-generic-enable-USB-host-storage-and-` | USB host, mass storage, and keyboard; host runs on drd1, drd0 stays the rockusb/ums device port; preboot defaults to `usb start`, so the keyboard works with no UART |
| `0007-clk-rockchip-rk3576-handle-the-HDMITX-VO0-and-HDPTX-` | HDMITX/VO0/HDPTX clock get/set/parent in the CRU driver |
| `0008-power-domain-add-a-Rockchip-RK3576-PMU-power-domain-` | the PMU power-domain driver, for PD_VO0 |
| `0009-phy-rockchip-add-Samsung-HDPTX-HDMI-TMDS-PHY-driver` | the Samsung HDPTX TMDS PHY (ROPLL config, PLL_LOCK_DONE poll), ported from the HDMI path of Rockchip's downstream u-boot (`next-dev`) |
| `0010-video-rockchip-add-DW-HDMI-QP-bridge-for-RK3576` | the DW-HDMI-QP bridge, as UCLASS_DISPLAY; its enable sequence follows Rockchip's downstream u-boot (`next-dev`) |
| `0011-video-rockchip-add-VOP2-display-controller-for-RK357` | the VOP2 controller (VP0 + Esmart0), which also quiesces itself at OS handoff; its register writes follow Rockchip's downstream u-boot (`next-dev`) |
| `0012-rockchip-rk3576-generic-enable-the-HDMI-display-stac` | display-stack defconfig, the vop/hdmi/hdmiphy DT nodes and port graph |
| `0013-rockchip-rk3576-generic-drop-to-the-u-boot-prompt-by` | never autoboot (`bootdelay -1`) — the util series' alternative at 0013 |
| `0013-rockchip-rk3576-generic-give-autoboot-an-interruptib` | autoboot after an interruptible delay — the display series' alternative at 0013 |
| `0014-rockchip-rk3576-generic-enable-the-smc-command` | the `smc` developer command |
| `0015-rockchip-rk3576-generic-enable-the-cache-commands` | the cache developer commands |
| `0016-rockchip-rk3576-mux-the-console-over-serial-and-vidc` | the default console muxed over serial + vidconsole, so the panel shows it with no `setenv` |
| `0017-phy-rockchip-inno-usb2-mirror-the-kernel-s-RK3576-PH` | kernel-mirrored inno-usb2 bring-up; its CRU reset clears the BootROM's device-mode session state, otherwise read as a phantom host-port connect |
| `0018-rockchip-rk3576-generic-run-USB-host-on-the-second-c` | host runs on drd1, the upstream-proven path, leaving the USB 3.0 port free for the maskrom cable |
| `0020-usb-hub-poll-for-port-reset-completion-instead-of-re` | the port-reset loop arms once and polls, instead of re-arming a nearly-enabled port back into reset forever |
| `0021-usb-dwc3-mark-the-generic-host-as-DMA-active-for-OS-` | `DM_FLAG_ACTIVE_DMA` so bootm halts the xhci before the OS jump; a live event ring otherwise corrupts the loaded initrd and FDT |
| `0022-clk-rockchip-rk3576-run-the-SoC-clock-bring-up-at-SP` | the SoC clock bring-up runs at SPL bind under `CONFIG_XPL_BUILD`; the old `CONFIG_SPL_BUILD` guard was dead code after the xPL rename |
| `0023-clk-rockchip-rk3576-keep-the-CNTPCT-source-on-the-24` | pins the ARM generic counter to the 24 MHz oscillator; its HP-timer clock muxes CPLL, which 0022 puts in normal mode |
| `0024-rockchip-rk3576-generic-enable-the-util-command-set` | the util command set: `bootmenu`, `clk`, `memtest`, `md5sum`, `sha1sum` |

## uboot/boards/

Board-specific u-boot patches, one directory per board. Unlike the SoC-generic series
above, these carry values true only of one board (PHY address, reset GPIO, RGMII delay),
so they ship only in that board's series, never in a SoC-generic one.

### uboot/boards/h96-max-m9/

| patch | what it does |
|---|---|
| `0001-enable-gmac0-ethernet` | the H96 MAX M9's GMAC0 RGMII ethernet: enables the MAC/PHY DT nodes (RTL8211F at MDIO 1, reset gpio2 PB3, `tx_delay 0x1b`, `rgmii-rxid`) and the driver, PHY, and net commands (`dhcp`, `ping`, `mii`), dropping the generic defconfig's `CONFIG_NO_NET` |

License: GPL-2.0-only (kernel and u-boot code); see `LICENSES/` at the repo root.
