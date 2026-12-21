<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# media-accel

Rockchip hardware **video transcode** stack for mainline Linux (RK35xx / RK3588)
— the out-of-tree patches that enable HW decode, encode, and 2D scaling without
the vendor BSP kernel. Spans three source trees (kernel, ffmpeg, MPP/RGA
userspace); a build series applies the relevant subset.

What is validated, on which board and at which pin, is generated — `boot2deb
support-matrix` is the authority, not this file.

## kernel/ — apply in numeric order

| Patch | What it enables | Target / notes |
|-------|-----------------|----------------|
| `030-v4l2-mem2mem-drop-curr-ctx.patch` | Tracks the running context by its `TRANS_RUNNING` flag instead of a single `curr_ctx` pointer | Pengutronix RGA v2 06/17, unmerged; core change, every m2m driver |
| `031-v4l2-mem2mem-parallel-jobs.patch` | `v4l2_m2m_set_max_parallel_jobs()`, so one m2m device can run N jobs | Pengutronix RGA v2 07/17, unmerged; core change, every m2m driver |
| `041-rkvdec-rcb-correct-size.patch` | Re-sizes the RCB buffer per run, so a resolution change cannot overflow it | rkvdec multi-core v2 1/5 |
| `042-rkvdec-remove-unused-need-reset.patch` | Drops a dead `need_reset` check | rkvdec multi-core v2 2/5 |
| `044-rkvdec-split-core-and-master.patch` | Splits rkvdec into core and master platform drivers on the component framework | rkvdec multi-core v2 4/5; the restructure `rk3576/104` collides with |
| `045-rkvdec-multicore.patch` | Both VDPU381 **decode** cores behind one `/dev/video0` | rkvdec multi-core v2 5/5; N streams over N cores, no single-stream gain |
| `060-vepu580-rcawston-v3.patch` | VEPU580 H.264/HEVC hardware **encode** | rcawston OOT driver (MPP framework), RK3588; author "not for upstream" |
| `070-rga-multicore-vendor-oot.patch` | RGA 2D **scale / CSC / blend** via `/dev/rga` | vendor multicore OOT driver (3 cores); the ABI `librga.so` speaks |
| `071-rga-multicore-fixups.patch` | Builds `070` against a mainline kernel | hrtimer_setup, MODULE_IMPORT_NS string, version.h includes, strscpy_pad |
| `072-rk3588-rga-dts-7.2.patch` | Retargets the kernel's own RGA nodes at `070` | compatibles + 4 KiB windows |
| `075-hantro-fix-run-fail-cleanup.patch` | Makes a failed hantro `->run()` clean up once | upstream rk3588-jpegdec 1/7, unmerged; what the kernel's AV1 tile-count rejection rides |
| `076-rkvdec-align-10bit-bytesperline-64.patch` | Pads the 10-bit stride so **RGA can blit `NV15`/`NV20`** | our own; no-op for 8-bit; without it no HW filter path below width 256-multiples |
| `077-rkvdec-vp9-rename-get-ref-buf.patch` | VP9 series 1/4 — rename | upstream VP9-on-VDPU381 v1, unmerged |
| `078-rkvdec-vp9-move-to-common-file.patch` | VP9 series 2/4 — shared helpers | upstream VP9-on-VDPU381 v1, unmerged |
| `079-rkvdec-vdpu381-vp9.patch` | **VP9 decode** on VDPU381: profile 0 (`NV12`) + profile 2 (`NV15`) | upstream VP9-on-VDPU381 v1, unmerged; 224/305 Fluster |
| `080-rkvdec-vdpu381-vp9-multicore-fixups.patch` | Builds `079` against the multi-core restructure | our own; `ctx->core` for regs/clock/watchdog, as `071` is for `070` |
| `081-hantro-align-nv15-bytesperline-64.patch` | Pads the VPU981 `NV15` stride so **RGA can blit 10-bit AV1** | our own; the AV1 half of `076`; plain `NV15` only, the `_4L4` variants untouched |
| `082-rkvdec-rcb-map-sram-through-dma-api.patch` | Maps the RCB SRAM through the DMA API, so the frame-buffer allocator cannot issue its IOVA twice | our own; without it, decode past about 2 GiB of mapped buffers hits `-EADDRINUSE` and falls back to software |
| `083-rkvdec-bound-sps-rps-tables.patch` | Bounds the HEVC SPS reference picture set controls before they index fixed arrays | our own; VDPU381 and VDPU383; refuses nothing conforming |
| `084-hantro-raise-vpu981-av1-frame-size.patch` | Raises the VPU981 **AV1 decode** limit from 4096x2304 to 8192x4352 | our own; both format lists move, since either alone clamps silently |
| `085-hantro-jpeg-enc-max-frame-size.patch` | Caps the **JPEG encoder** at 8176, the last size that encodes | our own; 8192 masks to zero in a nine-bit macroblock field; every Rockchip variant |
| `086-rkvdec-hevc-apply-request-controls-first.patch` | Applies the request before the HEVC run looks up its controls, so a reallocated dynamic-array control cannot leave it reading freed memory | Golle HEVC RPS v2 1/7, unmerged; VDPU381 and VDPU383 |
| `087-rkvdec-hevc-cache-every-short-term-rps-set.patch` | Rebuilds the short-term RPS table whenever any set changes, not only the first | Golle HEVC RPS v2 6/7, unmerged; ported onto `083`; VDPU381 and VDPU383 |

> NPU (`rocket`) patches live in the sibling [`../rocket/`](../rocket/) scope, not here.

## ffmpeg/ — ffmpeg-rockchip (nyanmisaka lineage)

An FFmpeg release tag, Kwiboo's `v4l2-request` hwaccel on top, nyanmisaka's
RKMPP/RGA work grafted on, then our fixes. Full per-patch rationale in
[`ffmpeg/README.md`](ffmpeg/).

| File | Purpose |
|------|---------|
| `v4l2-request/0001`–`0013` | Kwiboo's V4L2 request-API hwaccel (MPEG-2, H.264, HEVC, VP8, VP9, AV1), carried verbatim |
| `0001`–`0002` | `AV_PIX_FMT_NV15`/`NV20` and the swscale readers for them |
| `0003`–`0004` | RKMPP hwcontext; `scale_rkrga` / `vpp_rkrga` / `overlay_rkrga` |
| `0005` | Tag `NV15`/`NV20` as themselves, so `hwdownload` and `hwmap` work on a 10-bit frame |
| `0006` | Teach `hwcontext_vulkan`'s DRM importer the composed one-layer descriptor v4l2-request emits |
| `0007`–`0013` | Defect fixes in the grafted code (a use-after-free, a SIGFPE, a dropped row tail) |
| `0014`–`0015` | `alphasrc` and `sub2video`, the subtitle burn-in branch |
| `0016` | Send the HEVC SPS short and long term RPS tables the request API decoder needs |
| `0017`–`0019` | `mjpeg_v4l2m2m`, a hardware JPEG encoder on the mainline VEPU121 |
| `0020`–`0021` | `overlay_vulkan` output timebase and framesync options |
| `0022` | RGA scale ratio for a 90 or 270 degree rotation |
| `0023` | Probe the request-API decoder with the widest frame size for the coded format first, so H.264 goes to `rkvdec` rather than the Hantro VDPU2 |

## userspace/ — librockchip-mpp / librga

| File | Purpose |
|------|---------|
| `001-mpp-allocator-dma-heap-mainline-cma.patch` | Point MPP dma-heap allocations at the contiguous `default_cma_region` so VEPU580 encode works on mainline kernels (fixes the encode regression) |

See [`userspace/README.md`](userspace/) for the full rationale and apply steps.
