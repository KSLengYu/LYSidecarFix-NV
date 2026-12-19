# LYSidecarFix-NV

[简体中文](README.zh-CN.md)

Renamed from `SidecarFix-NV`; runtime log strings remain `SidecarFix-NV`.

User-space Apple Sidecar fix for macOS systems using [NullMoth's NVIDIA Metal driver](https://github.com/nullmoth/nvidia-macos-driver) and [mickys/nvenc](https://github.com/mickys/nvenc), streaming 1-tile HEVC `4:4:4` (`444f`) at up to 60 fps.

Pure user-space wrapper (`libnvencvt.dylib`) plus one boot-time `sysctl` LaunchDaemon. It does not touch OpenCore, EFI, or kernel extensions.

## What it changes

- Captures native `BGRA` (`0x42475241`) via `CGDisplayStream` and converts to `444f` with a 16-band multi-threaded AVX2 BT.709 converter into a 12-slot `IOSurface` ring pool.
- Resolves the HEVC NVENC `EncoderID` dynamically via `VTCopyVideoEncoderList` (`resolve_nvenc_hevc_encoder_id()`): prefers `org.nvenc.videoencoder.hevc`, then any non-alpha/non-depth `*nvenc*` HEVC encoder, else falls back to `org.nvenc.videoencoder.hevc`.
- Configures single-tile low-latency HEVC sessions (`EnableLowLatencyRateControl`, `RealTime=1`, `AllowFrameReordering=0`, `refs=1`, `depth=1`, `NAL 20` / `IDR_N_LP`, `HEVCSyncSampleNALUnitType=20`).
- Hooks `VTCompressionSessionEncodeFrame` to normalize non-zero numeric `kVTEncodeFrameOptionKey_ForceKeyFrame` values to `kCFBooleanTrue`, and caps `MaxKeyFrameInterval` to `90` frames by default (`SIDECARFIX_MAX_KEYINT`).
- Locates `VideoProcessing` hooks via masked byte-pattern scanning inside `__TEXT,__text` and `VCPCompressionSessionCreate`, patching only on a unique match.
- Installs `/Library/LaunchDaemons/com.sidecarfix-nv.sysctl.plist` to set `debug.nvaccel_pageoff_unlocked_wait=1` so VRAM-to-RAM `IOSurfaceLock` waits without holding the global accelerator lock.

## Architecture

```mermaid
flowchart LR
    WS["WindowServer<br/>CGDisplayStream (BGRA 60fps)"] -->|"IOSurfaceLock<br/>(unlocked GPU pageoff)"| AVX2["SidecarFix-NV<br/>16-Band AVX2 BT.709<br/>12-Slot 444f IOSurface Pool"]
    AVX2 -->|"444f (2420x1668)"| VCP["AVConference + VideoProcessing<br/>Signature-Scanned Hooks + 1-Tile"]
    VCP -->|"VTCompressionSession<br/>refs=1, depth=1, keyint<=90"| NVENC["mickys/nvenc<br/>(libnvencvt_user.dylib)"]
    NVENC -->|"NAL 20 (IDR_N_LP)"| IPAD["iPad Sidecar<br/>VCPDec 444f @ ~60fps"]
```

## Measured performance

Tested on `MacBookPro16,4` (Intel Core Ultra 7 255HX, macOS 26.7.3 build `25G342`) -> `iPad17,1` (`2420 x 1668` Sidecar display) over USB (wired Sidecar) during continuous 60 Hz full-window dragging:

| Metric | Measured Result |
| --- | --- |
| Color format and tiles | `444f` (HEVC `4:4:4`, 1-tile, `refs=1`, `depth=1`) |
| `CGDisplayStream` capture rate | 47-60 fps |
| Lock + AVX2 conversion latency | 4.22-4.68 ms avg (`<= 9.52 ms` max) |
| Host `VCPEnc` encode rate | 57.56-60.67 fps (`Enc_time = 4.27-5.27 ms`, `drop_fps = 0.00`, `Delay Warning = 0`) |
| `VRTCP Jitter` (steady drag) | 411-931 |
| iPad `VCPDec` decode rate | 59.52-60.51 fps (`444f`, `Dec_time = 2.47-2.51 ms`, 0 decoder errors) |
| CPU usage (idle / static screen) | ~0% (`WindowServer ~0.2%`, 97.34% system idle) |
| CPU usage (60 Hz window drag) | `avconferenced`: 40.2%-59.2% of 1 core (~2%-3% of 20-core system; 86.4%-91.6% idle) |

## Prerequisites

1. [NullMoth NVIDIA macOS driver](https://github.com/nullmoth/nvidia-macos-driver) (`NVMTLDriver.bundle` + `NVAccel.kext`, with `NVMTL_NVENCVT=1` in `/Library/GPUBundles/nvmtl/nvrm610.conf`).
2. [mickys/nvenc](https://github.com/mickys/nvenc) installed at `/Library/GPUBundles/NVMTLDriver.bundle/Contents/MacOS/libnvencvt.dylib`.
3. Intel `x86_64` CPU with AVX2 and Xcode Command Line Tools (`clang`).
4. Working Sidecar pairing (AWDL or USB).

## Install and uninstall

```bash
git clone https://github.com/KSLengYu/LYSidecarFix-NV.git
cd LYSidecarFix-NV
sudo ./install.sh
```

What **install.sh** does:
1. Checks `x86_64`, `hw.optional.avx2_0 == 1`, and `NVMTLDriver.bundle`.
2. Backs up the original `libnvencvt.dylib` to `libnvencvt_user.dylib` without overwriting an existing backup.
3. Compiles [src/sidecar_nvenc_shim.m](src/sidecar_nvenc_shim.m) (`-O3 -mavx2 -arch x86_64 -fobjc-arc -Wall -Wextra`), ad-hoc signs it, and checks `dlopen` before installing.
4. Installs `/Library/LaunchDaemons/com.sidecarfix-nv.sysctl.plist` to apply `debug.nvaccel_pageoff_unlocked_wait=1` at boot.
5. Restarts `avconferenced` and `SidecarDisplayAgent`.

Uninstall and restore the original `libnvencvt.dylib`:

```bash
sudo ./uninstall.sh
```

## Verify

While Sidecar is connected:

```bash
log show --last 2m --style compact --predicate 'process == "avconferenced" AND eventMessage CONTAINS "SidecarFix-NV"'
sysctl debug.nvaccel_pageoff_unlocked_wait
```

Expected log lines:
- `SidecarFix-NV: hooked VTCompressionSessionCreateWithOptions`
- `SidecarFix-NV: hooked VTSessionSetProperty`
- `SidecarFix-NV: hooked VTCompressionSessionEncodeFrame`
- `SidecarFix-NV: hooked CGDisplayStreamCreateWithDispatchQueue`
- `SidecarFix-NV: selected HEVC EncoderID ...`
- `SidecarFix-NV: VCP gate patch ... ok=1`, `VCP ftvp patch ... ok=1`, `VCP EOD patch ... ok=1`
- `HEVC session ... 444=1 ... keyint=90(0)` and `CGDisplayStream ... fmt=0x42475241 cpu444=1`
- `debug.nvaccel_pageoff_unlocked_wait: 1`

## Environment variables

Evaluated in `avconferenced`, `SidecarDisplayAgent`, and `vcp*`:

| Variable | Effect |
| --- | --- |
| `SIDECARFIX_MODE=420` | Use standard HEVC `4:2:0` capture instead of `BGRA -> AVX2 444f` |
| `SIDECARFIX_MAX_KEYINT` | Cap `MaxKeyFrameInterval` in frames (default `90`; set `0` to disable capping) |
| `SIDECARFIX_DEBUG=1` | Log per-second `CGDS_RATE` metrics, `ForceKeyFrame` requests, and `SetProp` calls via `os_log` |
| `SIDECARFIX_DISABLE=1` | Pass through all calls untouched |

## FAQ

- **Can this be packaged as an OpenCore `.kext`?** Sidecar's video pipeline runs in user space (`ObjC`, `VideoToolbox`, `CGDisplayStream`, `IOSurface`, GCD, AVX2). Wrapping `NVMTLDriver`'s `libnvencvt.dylib` entry point avoids `Lilu UserPatcher` and avoids kernel-space code patching (it still toggles `NVAccel.kext`'s `debug.nvaccel_pageoff_unlocked_wait` sysctl).
- **How resilient is it to minor macOS updates?** `VideoProcessing` hooks scan masked byte signatures and only patch when a single match is found.
- **Sidecar encodes normally, but drops to `2560x1440` black bars or stays blurred after toggling Sidebar/Touch Bar?** That is a `WindowServer` virtual-display geometry/reconfiguration bug under NullMoth `NVRM`/`NVAccel`, outside `SidecarFix-NV`'s scope. [Game-5040/sidecar-fit-macos](https://github.com/Game-5040/sidecar-fit-macos) targets those two bugs (author reports recovery on macOS 26.7.3 + NullMoth 3.4.1; not tested by us).

## Credits and license

- Built on [NullMoth NVIDIA macOS driver](https://github.com/nullmoth/nvidia-macos-driver) and [mickys/nvenc](https://github.com/mickys/nvenc).
- [Apache License 2.0](LICENSE), Copyright 2026 KSLengYu. See [NOTICE](NOTICE).
