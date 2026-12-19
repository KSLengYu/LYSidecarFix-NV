# LYSidecarFix-NV

[English](README.md)

原仓库名 `SidecarFix-NV`；运行日志标识仍为 `SidecarFix-NV`。

给搭载 [NullMoth NVIDIA Metal 驱动](https://github.com/nullmoth/nvidia-macos-driver) 与 [mickys/nvenc](https://github.com/mickys/nvenc) 的黑苹果用的用户态随航（Sidecar）修复层，提供单分块（1-tile）HEVC `4:4:4`（`444f`）60 fps 硬编。

纯用户态 `libnvencvt.dylib` 包装层加一条开机 `sysctl` LaunchDaemon，不改 OpenCore / EFI，不进内核。

## 做了什么

- `CGDisplayStream` 抓取原生 `BGRA`（`0x42475241`），经 16 分带多线程 AVX2 BT.709 写入 12 槽 `444f` `IOSurface` 环形缓冲池。
- 调用 `VTCopyVideoEncoderList` 动态解析 HEVC NVENC `EncoderID`（`resolve_nvenc_hevc_encoder_id()`）：优先 `org.nvenc.videoencoder.hevc`，其次任意不含 `alpha`/`depth` 的 `*nvenc*` HEVC 编码器，都未命中时回退 `org.nvenc.videoencoder.hevc`。
- 配置单分块低延迟 HEVC 会话（`EnableLowLatencyRateControl`、`RealTime=1`、`AllowFrameReordering=0`、`refs=1`、`depth=1`、`NAL 20` / `IDR_N_LP`、`HEVCSyncSampleNALUnitType=20`）。
- Hook `VTCompressionSessionEncodeFrame`，把非零数值型 `kVTEncodeFrameOptionKey_ForceKeyFrame` 规范化为 `kCFBooleanTrue`，并将 `MaxKeyFrameInterval` 默认限制在 `90` 帧（可由 `SIDECARFIX_MAX_KEYINT` 覆盖）。
- 在 `VideoProcessing` 的 `__TEXT,__text` 与 `VCPCompressionSessionCreate` 内做掩码字节特征扫描，确认唯一命中后再打补丁。
- 安装 `/Library/LaunchDaemons/com.sidecarfix-nv.sysctl.plist` 开启 `debug.nvaccel_pageoff_unlocked_wait=1`，让显存面拷回的 `IOSurfaceLock` 不占用全局加速锁。

## 架构

```mermaid
flowchart LR
    WS["WindowServer<br/>CGDisplayStream (BGRA 60fps)"] -->|"IOSurfaceLock<br/>(无锁等待显存拷回)"| AVX2["SidecarFix-NV<br/>16 分带 AVX2 BT.709<br/>12 槽 444f 环形缓冲池"]
    AVX2 -->|"444f (2420x1668)"| VCP["AVConference + VideoProcessing<br/>特征码补丁 + 1-Tile"]
    VCP -->|"VTCompressionSession<br/>refs=1, depth=1, keyint<=90"| NVENC["mickys/nvenc<br/>(libnvencvt_user.dylib)"]
    NVENC -->|"NAL 20 (IDR_N_LP)"| IPAD["iPad 随航解码<br/>VCPDec 444f @ ~60fps"]
```

## 实测数据

测试机：`MacBookPro16,4`（Core Ultra 7 255HX，macOS 26.7.3 `25G342`） -> `iPad17,1`（`2420 x 1668` 随航副屏），有线 USB 随航实测，60 Hz 全屏窗口连续拖动：

| 指标 | 实测结果 |
| --- | --- |
| 色彩格式与分块 | `444f`（HEVC `4:4:4`，1-tile，`refs=1`，`depth=1`） |
| `CGDisplayStream` 采集帧率 | 47-60 fps |
| 锁帧 + AVX2 转换耗时 | 平均 4.22-4.68 ms（峰值 `<= 9.52 ms`） |
| Mac 端 `VCPEnc` 编码帧率 | 57.56-60.67 fps（`Enc_time = 4.27-5.27 ms`，`drop_fps = 0.00`，`Delay Warning = 0`） |
| `VRTCP Jitter`（连续拖动期） | 411-931 |
| iPad 端 `VCPDec` 解码帧率 | 59.52-60.51 fps（`444f`，`Dec_time = 2.47-2.51 ms`，0 解码报错） |
| CPU 占用（静止画面） | ~0%（`WindowServer ~0.2%`，整机 97.34% 空闲） |
| CPU 占用（60 Hz 连续拖大窗） | `avconferenced` 占单核 40.2%-59.2%（约 20 核整机 2%-3%，整机 86.4%-91.6% 空闲） |

## 前置条件

1. 已安装 [NullMoth NVIDIA macOS 驱动](https://github.com/nullmoth/nvidia-macos-driver)（`NVMTLDriver.bundle` + `NVAccel.kext`，`/Library/GPUBundles/nvmtl/nvrm610.conf` 已写入 `NVMTL_NVENCVT=1`）。
2. 已安装 [mickys/nvenc](https://github.com/mickys/nvenc) 至 `/Library/GPUBundles/NVMTLDriver.bundle/Contents/MacOS/libnvencvt.dylib`。
3. 支持 AVX2 的 `x86_64` CPU 及 Xcode 命令行工具（`clang`）。
4. 随航可正常配对（AWDL 无线或 USB）。

## 安装与卸载

```bash
git clone https://github.com/KSLengYu/LYSidecarFix-NV.git
cd LYSidecarFix-NV
sudo ./install.sh
```

**install.sh** 流程：
1. 检查 `x86_64` 架构、`hw.optional.avx2_0 == 1` 与 `NVMTLDriver.bundle`。
2. 把原版 `libnvencvt.dylib` 备份为 `libnvencvt_user.dylib`（已存在备份不覆盖）。
3. 编译 [src/sidecar_nvenc_shim.m](src/sidecar_nvenc_shim.m)（`-O3 -mavx2 -arch x86_64 -fobjc-arc -Wall -Wextra`），临时签名并做 `dlopen` 检查后再安装。
4. 安装 `/Library/LaunchDaemons/com.sidecarfix-nv.sysctl.plist`，开机设置 `debug.nvaccel_pageoff_unlocked_wait=1`。
5. 重启 `avconferenced` 与 `SidecarDisplayAgent`。

卸载并还原原版 `libnvencvt.dylib`：

```bash
sudo ./uninstall.sh
```

## 状态检查

连接随航后执行：

```bash
log show --last 2m --style compact --predicate 'process == "avconferenced" AND eventMessage CONTAINS "SidecarFix-NV"'
sysctl debug.nvaccel_pageoff_unlocked_wait
```

正常输出包含：
- `SidecarFix-NV: hooked VTCompressionSessionCreateWithOptions`
- `SidecarFix-NV: hooked VTSessionSetProperty`
- `SidecarFix-NV: hooked VTCompressionSessionEncodeFrame`
- `SidecarFix-NV: hooked CGDisplayStreamCreateWithDispatchQueue`
- `SidecarFix-NV: selected HEVC EncoderID ...`
- `SidecarFix-NV: VCP gate patch ... ok=1`、`VCP ftvp patch ... ok=1`、`VCP EOD patch ... ok=1`
- `HEVC session ... 444=1 ... keyint=90(0)` 与 `CGDisplayStream ... fmt=0x42475241 cpu444=1`
- `debug.nvaccel_pageoff_unlocked_wait: 1`

## 环境变量

仅作用于 `avconferenced`、`SidecarDisplayAgent` 与 `vcp*`：

| 变量 | 作用 |
| --- | --- |
| `SIDECARFIX_MODE=420` | 使用标准 HEVC `4:2:0`（不启用 AVX2 `444f` 转换） |
| `SIDECARFIX_MAX_KEYINT` | 限制 `MaxKeyFrameInterval` 帧数上限（默认 `90`；设为 `0` 关闭上限） |
| `SIDECARFIX_DEBUG=1` | 在系统日志输出每秒 `CGDS_RATE`、`ForceKeyFrame` 与 `SetProp` 详情 |
| `SIDECARFIX_DISABLE=1` | 跳过全部 Hook 与补丁，原样透传 |

## 常见问题

- **为什么不做成 OpenCore `.kext`？** 随航视频管线（`ObjC`、`VideoToolbox`、`CGDisplayStream`、`IOSurface`、GCD、AVX2）都在用户态。直接复用 `NVMTLDriver.bundle` 的 `libnvencvt.dylib` 入口可绕开 `Lilu UserPatcher`，不修改内核代码，避免内核补丁引发的崩溃风险（仍会通过 `sysctl` 设置 `NVAccel.kext` 的 `debug.nvaccel_pageoff_unlocked_wait`）。
- **macOS 小版本更新会不会失效？** `VideoProcessing` 补丁按掩码特征码扫描，确认唯一命中后才写入。
- **随航编码正常，但画面变成 `2560x1440` 上下黑边，或切换侧边栏/触控栏后一直模糊？** 这是 NullMoth `NVRM`/`NVAccel` 下 `WindowServer` 虚拟显示器的几何/重配置问题，不在本仓库编码链路范围内。可配合 [Game-5040/sidecar-fit-macos](https://github.com/Game-5040/sidecar-fit-macos) 使用（作者反馈在 macOS 26.7.3 + NullMoth 3.4.1 下可恢复；本仓库未实测）。

## 署名与许可证

- 基于 [NullMoth NVIDIA macOS 驱动](https://github.com/nullmoth/nvidia-macos-driver) 与 [mickys/nvenc](https://github.com/mickys/nvenc)。
- [Apache License 2.0](LICENSE)，Copyright 2026 KSLengYu，详见 [NOTICE](NOTICE)。
