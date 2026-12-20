# Project Indigo / Bonsai on iPhone XR

**Unofficial compatibility and failure investigation for Project Indigo / Bonsai
(`com.adobelabs.bonsai`) 1.2.1 on an iPhone XR.**

> **Result:** the app can be launched, set up and navigated on a jailbroken iPhone XR, and
> the camera daemon successfully streams, captures and delivers a raw still. Rendering and
> developing real camera frames, however, triggers an Apple GPU/Metal hard fault, a GPU
> restart and a device reboot. The iPhone XR is not an officially supported device and has
> neither its own calibrated camera profile nor an A12-compatible Indigo render/develop
> pipeline. **This is not fixed by the patches and there is no evidence a small software-only
> patch can make the camera functional on the XR.**

This repository is the separate report/case study for that work. The actual patching tool is
[**MeterCraft/ios-compatibility-patcher**](https://github.com/MeterCraft/ios-compatibility-patcher),
which is where all patches described here live. No IPA binaries, Apple certificates or
provisioning profiles are published here; see [Artifacts and checksums](#artifacts-and-checksums).

## Device and app

| | |
| --- | --- |
| Device | iPhone XR (`iPhone11,8`), Apple A12 Bionic, 3 GB RAM, single rear wide camera |
| OS | iOS 18.3 (`22D63`), jailbroken (Dopamine); app installed unsigned via TrollStore Lite |
| App | Project Indigo / Bonsai `1.2.1` (`com.adobelabs.bonsai`) |
| Original app minimum OS | iOS 18.5 (`MinimumOSVersion` 18.5) |
| Test date | 2026-12-20 |

The iPhone XR is not supported by Adobe for Project Indigo. Adobe's announcement describes
support for Pro/Pro Max iPhones from series 12 and non-Pro iPhones from series 14; Indigo also
relies on profiles calibrated for each phone and camera module. Supported iPhones have at
least 6 GB of RAM, versus the XR's 3 GB, and different camera hardware.

## What was patched (v8)

All changes were made with the opt-in rules in
[`ios-compatibility-patcher`](https://github.com/MeterCraft/ios-compatibility-patcher)
(commit `80804f9` or later). The v8 profile uses **no runtime dylib and no global
`uname`/sysctl spoofing**.

| Patch | What it does | Result on XR |
| --- | --- | --- |
| `patches.minimumOSVersion` | Sets `MinimumOSVersion` to `15.0` in the main app and both extensions. | Lets the app pass installation/launch metadata checks on iOS 18.3. |
| `patches.swiftABICompatibility` | Rewrites the iOS 18.4+ TipKit `popoverTip(_:arrowEdge:action:)` optional-`arrowEdge` import to the older non-optional overload and updates six call sites that passed `nil` to `.top`. | Removes the dyld missing-symbol launch failure. |
| `patches.bypassDeviceSupportGate` | Replaces the verified 68-byte body of `LensSpecObjc.isDeviceSupported` at `0x100474858` with `mov w0, #1; ret` (`20008052c0035fd6`). | Bypasses the app-level "unsupported device" gate; does not add camera support. |
| `patches.cameraDeviceModelFallback` | Verifies the exact 124-byte body of `nextcam::apple::deviceModel()` at `0x1023da650`, then replaces its entry with `mov w0, #101; ret` (`a00c8052c0035fd6`), returning `DEVICE_MODEL_IPHONE_12_PRO`. | Avoids an immediate abort in `findEmbeddedCameraCharacteristicsOrDie`, but makes the app use iPhone 12 Pro camera characteristics on XR hardware. |

The fallback is necessary because the real XR model identifier `iPhone11,8` is absent from
the app's `kNamedDeviceModels` table (31 entries) and from the embedded camera-characteristics
data (96 records covering 27 models). The lookup therefore resolves to enum `0`
(`DEVICE_MODEL_UNSPECIFIED`), whose only camera record has unspecified position/lens, and
the app aborts via `findEmbeddedCameraCharacteristicsOrDie`. Returning enum `101` selects a
real embedded profile, but it is a profile calibrated for a different phone.

v8 changes 67 bytes across 12 ranges of the main executable relative to the original
(TipKit rewrite, 8 gate bytes, 8 camera-model bytes). No `libIOSCompat.dylib` or
`IOSCompatConfig.plist` is added. The output is **unsigned**; its signature state is
`stale-or-invalid`, and it is **not installable on stock, non-jailbroken iOS**.

## On-device results

### UI, setup and camera capture

With v8 the app opens its menu/UI and completes setup without the earlier dyld crash,
unsupported-device screen or camera-characteristics abort. The camera daemon starts the
stream, captures a still and delivers raw image data to the app.

### Earlier memory-pressure run (~12:46)

The first v8 test also recorded a launch-watchdog termination (after 20 s) and a large
`JetsamEvent` at 12:47:11:

- Indigo was `largestProcess`; 11 Indigo processes were killed (10 `vm-pageshortage`,
  1 `proc-thrashing`).
- Indigo peak memory was 108,551 pages (≈1.70 GB).
- Wired memory was 133,852 pages (≈2.09 GB), with only 464 free pages (≈7 MB).
- `cameracaptured` was also killed.

The 3 GB iPhone XR is under clear memory pressure with this workload.

### Clean live-syslog run (~13:01) — GPU/Metal hard fault

The decisive run used a filtered live `idevicesyslog` capture with the app freshly launched.
Key events (device local time):

| Time | Subsystem | Event |
| --- | --- | --- |
| 13:01:53.559 | `Indigo` | App launched (pid 2359; active/inactive memory limit 1850 MB). |
| 13:01:57.53 | `cameracaptured` | Camera streaming starts (H10ISP capture stream, ANE load/inference). |
| 13:01:57.845 | `ReportCrash` | `GPURestartReport: event with 4 keys`. |
| 13:01:58.192–.458 | `Indigo(Metal)` | Four command-buffer abort errors: `Execution of the command buffer was aborted due to an error during execution. Ignored (for causing prior/excessive GPU errors) (00000004:kIOGPUCommandBufferCallbackErrorSubmissionsIgnored)`. |
| 13:01:58.448 | `cameracaptured` | `BWStillImageProcessing ... Processing succeeded for captureID:4: err:0`; raw image delivered with `err:0`. |
| 13:01:58.465 | `Indigo` | Last app log line. |
| after 13:01:58.5 | system | Filtered log gap; logging resumes at 13:03:46 with fresh low daemon PIDs and a new `BootSessionID`. The device had frozen/rebooted after the GPU fault. |

No Indigo Jetsam kill was recorded in the 13:01 run. The captured raw still existed at the
camera-daemon level, but Indigo died/froze while rendering/processing real frames, before it
could develop or save output. Because the device rebooted, no final `gpuEvent-Indigo` `.ips`
report was flushed; the fault is visible directly in syslog. Earlier v7 runtime-spoof tests
produced six `gpuEvent-Indigo` reports (`bug_type` 284, `"restart_reason_desc":"BIF0 page
fault"`) with no new Indigo CPU crash report.

### Why a black/empty scene behaves differently

When the camera is pointed at nothing (black/empty view), real frames are not pushed through
the heavy preview/render/develop path, so the GPU fault is not triggered and the app can stay
alive. Pointing at a real scene or trying to develop a photo sends real frames through
Indigo's Metal/GPU processing, which faults on the A12. The black photo in the earlier test
was not saved because the app crashed during its pre-develop "optimize for phone" /
processing step, before saving.

## Why "optimizing" Indigo for older hardware is not a realistic patch

The blocker is not a single wrong model string, an entitlement, or a missing toggle:

- The camera daemon successfully captures and delivers raw data; the failure happens when
  Indigo's **closed-source Metal/GPU render and develop pipeline** processes real frames.
- The XR's A12 GPU triggers `GPURestartReport` and rejected Metal command buffers, then the
  device reboots. That pattern is consistent with an actual GPU fault, not a calibration
  mismatch alone.
- Even if rendering were made to run, the XR has no calibrated Indigo camera profile; the
  current patch uses an iPhone 12 Pro profile on XR hardware, so exposure, colour, lens
  mapping and multi-camera assumptions would be wrong.
- Making the app genuinely functional would require rewriting or replacing the Metal/CoreML/ANE
  image pipeline (lighter shaders, lower-resolution buffers, disabled neural/computational
  processing) and generating XR calibration data — not something possible from the outside
  with small binary patches or configuration flags.
- Disabling preview and development would only remove the app's core function.

Repeated live-frame tests are not recommended: each real-frame attempt risks freezing and
rebooting the phone. A supported iPhone is the practical way to use Project Indigo.

## What was not the cause

- **Not the iOS version or TipKit ABI:** after the Swift rewrite and minimum-OS metadata
  patch, the app launches and sets up normally.
- **Not the app-level device-support gate:** bypassing `LensSpecObjc.isDeviceSupported` gets
  past the eligibility screen, but not the hardware/pipeline failure.
- **Not global device spoofing:** v8 disables the runtime dylib and system-query hooks; the
  same GPU failure remains with only the narrow camera model fallback.
- **Memory is secondary rather than the root cause in the clean run:** the XR's 3 GB RAM does
  suffer severe Jetsam pressure in the earlier run, but the clean live-syslog run shows a
  direct GPU restart/Metal abort with no Indigo Jetsam kill.

## Artifacts and checksums

Only documentation, the build profile, a sanitized patch summary and checksums are
distributed. The original App Store IPA and patched IPA are **not** redistributed here
(Project Indigo/Bonsai is Adobe's proprietary software), and neither are certificates or
provisioning profiles.

To verify a local copy you already have:

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| Original `com.adobelabs.bonsai_v1.2.1` IPA (input) | 234,740,888 | `ee7c147e6c29818baab1ab8d433539a89547854f4c90c881d46fb5bda2b49798` |
| Patched v8 unsigned IPA (output) | 234,414,118 | `dc0f14147ea9570e7668fe3d426c19efa6ba45a6dc61d1fa1d285e76126a3354` |

Repository files:

- [`artifacts/v8-profile.json`](artifacts/v8-profile.json) — the exact `iospatcher` profile used.
- [`artifacts/v8-patch-summary.json`](artifacts/v8-patch-summary.json) — sanitized machine-readable
  summary of the patch report (addresses, replacement bytes, modified files, checksums).
- [`artifacts/checksums.sha256`](artifacts/checksums.sha256) — checksums for this repository's
  artifacts and the two IPA digests.

## Reproducing the patched IPA

The patcher never modifies its input IPA; the output is written atomically and deterministically.
You must supply your own local copy of the original IPA.

```bash
PATCHER=/path/to/ios-compatibility-patcher
REPORT=/path/to/indigo-bonsai-xr-report

git clone https://github.com/MeterCraft/ios-compatibility-patcher.git "$PATCHER"
cd "$PATCHER"
git checkout 80804f9   # or later main
python3.12 -m venv .venv
.venv/bin/pip install -e .

"$PATCHER/.venv/bin/iospatcher" patch \
  /path/to/com.adobelabs.bonsai_v1.2.1.ipa \
  --output /path/to/indigo-v8-unsigned.ipa \
  --config "$REPORT/artifacts/v8-profile.json" \
  --json --report /path/to/v8-report.json
```

The input SHA-256 should be
`ee7c147e6c29818baab1ab8d433539a89547854f4c90c881d46fb5bda2b49798`. The expected output
SHA-256 with the same Python/zlib version is
`dc0f14147ea9570e7668fe3d426c19efa6ba45a6dc61d1fa1d285e76126a3354`.

An unsigned patched IPA is **not installable on stock iOS**. It was tested only on the
author's jailbroken iPhone XR via TrollStore Lite. Do not expect App Store, AltStore, or
stock-iOS installation to accept it, and do not upload or distribute the proprietary IPA.

## Tooling reference

- Patching tool and full docs:
  [MeterCraft/ios-compatibility-patcher](https://github.com/MeterCraft/ios-compatibility-patcher)
  - [Research notes](https://github.com/MeterCraft/ios-compatibility-patcher/blob/main/docs/research.md#6-known-app-level-gate-indigobonsai-isdevicesupported)
  - [Limitations](https://github.com/MeterCraft/ios-compatibility-patcher/blob/main/docs/limitations.md)
- Adobe Project Indigo announcement: <https://research.adobe.com/articles/indigo/indigo.html>
- Apple's public device/OS support information and Indigo's official compatibility notes apply;
  the iPhone XR is not on Adobe's supported list.

## Disclaimer

This is independent research, not affiliated with or endorsed by Adobe. Project Indigo,
Bonsai and Apple iOS are trademarks of their respective owners. No bypass of Apple code-signing
trust, DRM, anti-piracy or anti-cheat protections is provided or claimed. Only the author's own
jailbroken device was used for testing; no third-party devices or accounts were accessed.
