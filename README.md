# Project Indigo / Bonsai on iPhone XR and iPhone SE (3rd generation)

**Unofficial compatibility investigation for Project Indigo / Bonsai
(`com.adobelabs.bonsai`) 1.2.1 on unsupported iPhones.**

> **iPhone XR (iOS 18.3, jailbroken):** the app can be launched, set up and navigated, and
> the camera daemon successfully streams, captures and delivers a raw still. Rendering and
> developing real camera frames, however, triggers an Apple GPU/Metal hard fault, a GPU
> restart and a device reboot. The iPhone XR is not an officially supported device and has
> neither its own calibrated camera profile nor an A12-compatible Indigo render/develop
> pipeline. **This is not fixed by the patches and there is no evidence a small software-only
> patch can make the camera functional on the XR.**
>
> **iPhone SE (3rd generation, iOS 26.7.1, stock):** with only the opt-in device-support gate
> bypass, camera device-model fallback and external signing, the app launches, takes photos
> and develops them. The SE 3 is also unsupported and uncalibrated. Its 375x667 pt camera
> screen had overlapping controls and a clipped shutter ring. A first UI layout candidate
> (iPad geometry and row heights) fixed the overlap and clipping on device and kept
> capture/develop working, but left about 21.4 pt side borders around the preview. A
> follow-up candidate keeps the full-width phone viewfinder and enlarges the bottom panel to
> 140 pt; the owner confirmed on device that it shows a nice, large preview and that capture
> and photo development still work and look good. Tapping the preview to focus crashed the
> app; that crash was traced to a zero-sized GPU AE tap-weight-mask texture and fixed by an
> opt-in dimension fix. The owner confirmed on device that **tapping to focus now works,
> nothing crashes anymore, and photo capture/development still work** (see
> [iPhone SE (3rd generation) on iOS 26.7.1](#iphone-se-3rd-generation-on-ios-2671)).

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

A second unsupported test device, an iPhone SE (3rd generation) on stock iOS 26.7.1, is
covered [below](#iphone-se-3rd-generation-on-ios-2671).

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

## iPhone SE (3rd generation) on iOS 26.7.1

| | |
| --- | --- |
| Device | iPhone SE (3rd generation, `iPhone14,6`, board `D49AP`), Apple A15 Bionic, 4 GB RAM, 375x667 pt screen |
| OS | iOS 26.7.1, stock (no jailbreak) |
| App | Project Indigo / Bonsai `1.2.1` (`com.adobelabs.bonsai`), signed externally by the owner |
| Test date | 2026-12-20 (camera/develop), 2026-12-21 (first UI layout candidate), 2026-12-22 (full-width preview candidate verified on device; tap-to-focus crash report), 2026-12-23 (tap-mask dimension fix built and verified on device: focus works, no crashes, capture/develop still work) |

### Patches used

The SE 3 profile enables only the opt-in rules that are needed on iOS 26.7.1 and leaves the
runtime dylib and global device spoofing disabled:

| Patch | What it does |
| --- | --- |
| `patches.minimumOSVersion` | Disabled: iOS 26.7.1 already satisfies the app's iOS 18.5 minimum. |
| `patches.swiftABICompatibility` | Disabled: iOS 26.7.1 already provides the TipKit symbol missing on iOS 18.3. |
| `patches.bypassDeviceSupportGate` | Replaces the verified `LensSpecObjc.isDeviceSupported` body at `0x100474858` with `mov w0, #1; ret`. |
| `patches.cameraDeviceModelFallback` | Replaces `nextcam::apple::deviceModel()` at `0x1023da650` with `mov w0, #101; ret` (`DEVICE_MODEL_IPHONE_12_PRO`). `iPhone14,6` is absent from Bonsai's device-model table and embedded camera characteristics, so the fallback uses an iPhone 12 Pro profile; there is no SE 3 calibration. |
| `patches.cameraUILayoutFix` | Keeps the phone's full-width viewfinder geometry, changes `CameraUIView.bottomPanelHeight`'s `-64.0` reserve to `-7.0` so the bottom panel is 140 pt instead of 83 pt, and changes three row-height instructions to `nop` so the rows are 63 pt/77 pt instead of two equal 41.5 pt rows. **Verified on device:** the owner confirmed the preview is nice and large and that photos capture, develop and look good. |
| `patches.cameraTapMaskDimensionFix` | In `AeGpuBackend::updateTapWeightMask`, changes the four instructions computing `tap_weight_mask` dimensions as `ae_zsl_frame.width / 4` and `height / 4` to `(width + 4) >> 2` and `(height + 4) >> 2`, so degenerate 1x1 startup ZSL frames produce a valid 1x1 Metal texture descriptor instead of a 0x0 descriptor that aborts. **Verified on device:** the owner confirmed tap-to-focus works, nothing crashes anymore, and capture/develop still work. |

### Camera capture and photo development work

With the gate bypass and iPhone 12 Pro camera-model fallback (the SE 3 profile without
`cameraUILayoutFix`), the app launches, takes photos and develops them successfully. A
developed photo (`IDG_20261220_141347_373.jpg`, 3024x4032) confirmed that the capture and
development pipeline works on the SE 3 despite the device not being officially supported.
The camera daemon and the photo-development code are not modified by any of these patches.

### Compact-screen camera UI overlap

A screenshot from the SE 3 (750x1334 px = 375x667 pt) showed the phone layout's bottom
controls overlapping and the shutter ring clipped by the bottom of the screen:

- `CameraView.body` phone geometry uses height
  `min(max(0, H - 64), W / 0.75) = 500` pt and full width `375` pt (`H = 647`, `W = 375`),
  so the preview occupies y = 84..583.5 pt.
- `CameraUIView.bottomPanelHeight` computes `max(0, (647 - 64) - 500) = 83` pt for the
  bottom panel.
- `CameraUIView.bottomPane` splits that 83 pt panel into two `0.5 * panel = 41.5` pt rows
  on the phone branch, causing the mode row and capture row to overlap while the roughly
  67.5 pt shutter ring is clipped by the screen bottom.

The shipped iPad branches avoid that collision: the iPad geometry uses
`height = min(max(0, (H - 64) - 140), W / 0.75)` and `width = height * 0.75`, yielding a
332.25x443 pt centered preview with side margins and a 140 pt bottom panel, and the iPad row
heights are `min(0.45 * panel, 144) = 63` pt for the mode row and
`min(0.55 * panel, 120) = 77` pt for the capture rows.

### First UI layout candidate (tested on device)

The first `patches.cameraUILayoutFix` candidate (`indigo-camera-small-screen-layout`,
patcher commit `7c75999`) selected the iPad geometry branch and the three iPad row-height
branches by replacing four arm64 instructions with `nop` (`1f2003d5`):

| Address | Site | Original | Patched |
| --- | --- | --- | --- |
| `0x10001d9c8` | `CameraView.body` geometry branch (`b.ne`) | `c1010054` | `1f2003d5` (`nop`) |
| `0x100092200` | bottom pane row 1 `isIpad` `fcsel` | `001c611e` | `1f2003d5` (`nop`) |
| `0x1000922c8` | bottom pane row 2 `isIpad` `fcsel` | `001c611e` | `1f2003d5` (`nop`) |
| `0x100093e04` | bottom pane inner row `isIpad` `fcsel` | `001c611e` | `1f2003d5` (`nop`) |

After external signing and installation on the SE 3, that candidate fixed the mode/capture
row overlap and shutter clipping, and capture/photo development still worked. Its screenshot
showed, however, a centered 332.25x443 pt preview with about 21.4 pt side borders (preview
about y = 84..527 pt; mode pill about 10 pt above the panel; shutter row about 590..667 pt),
which the owner found too narrow.

### Full-width preview candidate (verified on device)

The follow-up keeps the phone geometry branch (verified byte-exact as an unchanged guard)
so the preview remains full-width 375x500 pt at y = 84..584 pt, keeps the three iPad
row-height branches, and enlarges the bottom panel from 83 pt to 140 pt by changing only the
low two bytes of the `mov x8` immediate in `CameraUIView.bottomPanelHeight` (`-64.0` to
`-7.0`): `647 - 7 - 500 = 140` pt, placed at y = 527..667 pt. The 140 pt panel overlays the
lower 57 pt of the preview, leaving a full-width 375x443 pt visible image with no side
borders and the same HUD/control geometry as the tested candidate:

| Address | Site | Original | Patched |
| --- | --- | --- | --- |
| `0x10001d9c8` | `CameraView.body` phone geometry guard (`b.ne`) | `c1010054` | unchanged (must remain original) |
| `0x10008eea4` | `CameraUIView.bottomPanelHeight` reserve (`-64.0` -> `-7.0`) | `080af8d2` | `8803f8d2` |
| `0x100092200` | bottom pane row 1 `isIpad` `fcsel` | `001c611e` | `1f2003d5` (`nop`) |
| `0x1000922c8` | bottom pane row 2 `isIpad` `fcsel` | `001c611e` | `1f2003d5` (`nop`) |
| `0x100093e04` | bottom pane inner row `isIpad` `fcsel` | `001c611e` | `1f2003d5` (`nop`) |

The other `isIpad` branches are deliberately left on phone behavior: the HUD keeps its
`MacroModeView` and the phone tool buttons (including Zebra) stay available. The rule fails
closed unless the guard and all four rewrite sites match their exact known original contexts
(or all four rewrite sites already carry the exact patched contexts with the guard original);
a binary that already carries the earlier iPad-geometry layout is refused. Unrelated
binaries are left byte-identical.

### Build and verification status

The rebuild of the full-width preview candidate differs from the original IPA only in
`Payload/Indigo.app/Indigo`: 29 bytes across 7 ranges (2 bytes for the `bottomPanelHeight`
immediate, 12 bytes in 3 row-height instruction ranges, 7 gate bytes in 2 ranges, 8
camera-fallback bytes). No plist, extension, framework or dylib entries changed relative to
the original (269 entries). Relative to the tested first UI candidate, only 6 bytes in 2
ranges differ: the geometry branch is restored to its original `b.ne` (`1f2003d5` ->
`c1010054`) and the panel-height immediate changes (`080a` -> `8803`). The build is
deterministic and byte-verified against the original Bonsai binary.

After external signing and installation, the owner confirmed on the SE 3 that the full-width
preview looks nice and large, and that photos capture, develop and look good. The camera
capture/develop results and the overlap/clipping fix are therefore verified on device with
this layout. Tapping the preview to focus still crashed the app.

### Tap-to-focus crash and dimension fix (verified on device)

The owner provided the SE 3 crash report `Indigo-2026-12-22-110229.ips`. It reports
`EXC_CRASH`/`SIGABRT` on a GPU auto-exposure timer thread inside
`nextcam::AeGpuBackend::updateTapWeightMask` -> `recreateTexture2dIfStale` ->
`MTLTextureDescriptorInternal validateWithDevice:` -> `abort`. No assertion string is present
in the `.ips`; the rejected descriptor field was inferred from the Metal validation stack and
the dimension math.

In `AeGpuBackend::updateTapWeightMask`, the `tap_weight_mask` texture dimensions are computed
as `ae_zsl_frame.width / 4` and `height / 4`, where the divisor is the integer `AeConfig`
field `4`. On a degenerate startup ZSL frame, `rgbFromRawExtents` min-clamps the frame to
1x1, so `1 / 4` truncates to 0 and `newTextureWithDescriptor:` aborts while validating the
0x0 descriptor. The new `patches.cameraTapMaskDimensionFix` rule
(`indigo-camera-tap-mask-min-dimensions`) rewrites the four arm64 instructions at
`0x1004b411c..0x1004b412b` in a main arm64/arm64e `MH_EXECUTE` slice:

| Address | Instruction word (little-endian bytes) | Original | Patched | Effect |
| --- | --- | --- | --- | --- |
| `0x1004b411c` | `0x1ad70ea8` -> `0x910012a8` (`a80ed71a` -> `a8120091`) | `sdiv w8, w21, w23` | `add x8, x21, #4` | Start of the width computation |
| `0x1004b4120` | `0x93407d04` -> `0xd342fd04` (`047d4093` -> `04fd42d3`) | `sxtw x4, w8` | `lsr x4, x8, #2` | Width is at least 1 |
| `0x1004b4124` | `0x1ad80ec8` -> `0x910012c8` (`c80ed81a` -> `c8120091`) | `sdiv w8, w22, w24` | `add x8, x22, #4` | Start of the height computation |
| `0x1004b4128` | `0x93407d05` -> `0xd342fd05` (`057d4093` -> `05fd42d3`) | `sxtw x5, w8` | `lsr x5, x8, #2` | Height is at least 1 |

The divisor registers `w23`/`w24` hold the integer `AeConfig` field `4`. The patched window
disassembles as `add x8, x21, #4; lsr x4, x8, #2; add x8, x22, #4; lsr x5, x8, #2`. Twelve
bytes change across 4 aligned ranges (the top byte of each instruction word is unchanged):
`0x4b411d`, `0x4b4121`, `0x4b4125`, `0x4b4129` (3 bytes each). The rule is located by a
unique 40-byte context fingerprint at `context_vm=0x1004b4110` (site offset 12, length 16)
and fails closed on partial, mismatched or duplicate contexts. The 16-byte patch window
changes from `a80ed71a047d4093c80ed81a057d4093` to
`a812009104fd42d3c812009105fd42d3`.

Normal full-resolution frames keep essentially the same mask; degenerate startup frames get
a harmless 1x1 mask instead of aborting. A known minor trade-off is that the tap-parameter
cache can leave that tap with a 1x1 mask until the user taps again. Tap focus still runs, and
camera capture, photo development and non-tap AE code are untouched.

The tap-fix rebuild differs from the original IPA only in `Payload/Indigo.app/Indigo`:
41 bytes across 11 ranges (the same 29 layout/gate/fallback bytes plus 12 bytes in 4 ranges at
`0x4b411d`, `0x4b4121`, `0x4b4125`, `0x4b4129`). Relative to the full-width candidate
(confirmed on device for preview/capture/develop), only those 12 bytes differ; the 269 archive
entries are unchanged and the build is deterministic (two builds produced identical output).
The fix is covered by synthetic Mach-O tests and verified byte-exact against the original
Bonsai binary. After external signing and installation, the owner confirmed on the SE 3 that
**the tap-to-focus crash is gone, focus works, nothing crashes anymore, and photo capture and
development still work**.

## Artifacts and checksums

Only documentation, build profiles, sanitized patch summaries and checksums are distributed.
The original App Store IPA and patched IPAs are **not** redistributed here (Project
Indigo/Bonsai is Adobe's proprietary software), and neither are certificates or provisioning
profiles.

To verify local copies you already have:

| File | Size (bytes) | SHA-256 |
| --- | ---: | --- |
| Original `com.adobelabs.bonsai_v1.2.1` IPA (input) | 234,740,888 | `ee7c147e6c29818baab1ab8d433539a89547854f4c90c881d46fb5bda2b49798` |
| Patched XR v8 unsigned IPA (output) | 234,414,118 | `dc0f14147ea9570e7668fe3d426c19efa6ba45a6dc61d1fa1d285e76126a3354` |
| Patched SE 3 unsigned IPA, camera-working candidate without UI layout fix (output) | 234,414,152 | `86a0ec9eb9f4b6780ffa47b451c27bcb2abfd30ca570dad84c00f01e841059e3` |
| Patched SE 3 unsigned IPA, first UI layout candidate (iPad geometry), tested on device (output) | 234,414,186 | `a7d2c35b52c1ac1f96307dc66083cb7db80e825d11c6420130282eaff642bce3` |
| Patched SE 3 unsigned IPA, full-width preview UI candidate, preview/capture/develop verified on device (output) | 234,414,156 | `4b04f2f3a3c354923eba8e2319eff1084ead8ca92986dc3f9daa720fb0e9419e` |
| Patched SE 3 unsigned IPA, full-width preview + tap-mask dimension fix, verified on device (output) | 234,414,154 | `b7a10445e75d0ea814ce22f53073e36625f93b95259abb81e15b757fb7d30db8` |

Repository files:

- [`artifacts/v8-profile.json`](artifacts/v8-profile.json) — the exact `iospatcher` profile used for the XR v8 build.
- [`artifacts/v8-patch-summary.json`](artifacts/v8-patch-summary.json) — sanitized machine-readable
  summary of the XR v8 patch report (addresses, replacement bytes, modified files, checksums).
- [`artifacts/se3-ios26-profile.json`](artifacts/se3-ios26-profile.json) — the exact `iospatcher`
  profile for the SE 3 / iOS 26.7.1 build, including `cameraUILayoutFix` and
  `cameraTapMaskDimensionFix`.
- [`artifacts/se3-ios26-patch-summary.json`](artifacts/se3-ios26-patch-summary.json) — sanitized
  summary of the first SE 3 UI layout candidate (iPad geometry) report.
- [`artifacts/se3-ios26-fullwidth-patch-summary.json`](artifacts/se3-ios26-fullwidth-patch-summary.json) —
  sanitized summary of the full-width preview SE 3 UI candidate report.
- [`artifacts/se3-ios26-tapfix-patch-summary.json`](artifacts/se3-ios26-tapfix-patch-summary.json) —
  sanitized summary of the full-width preview + tap-mask dimension fix candidate report.
- [`artifacts/checksums.sha256`](artifacts/checksums.sha256) — checksums for this repository's
  artifacts and local IPA digests.

## Reproducing the patched IPAs

The patcher never modifies its input IPA; the output is written atomically and deterministically.
You must supply your own local copy of the original IPA.

XR v8:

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
`ee7c147e6c29818baab1ab8d433539a89547854f4c90c881d46fb5bda2b49798`. The expected XR v8
output SHA-256 with the same Python/zlib version is
`dc0f14147ea9570e7668fe3d426c19efa6ba45a6dc61d1fa1d285e76126a3354`.

SE 3 / iOS 26.7.1 full-width preview + tap-mask dimension fix (verified on device):

```bash
git checkout 332de2c   # or later main

"$PATCHER/.venv/bin/iospatcher" patch \
  /path/to/com.adobelabs.bonsai_v1.2.1.ipa \
  --output /path/to/indigo-se3-ios26-fullwidth-tapfix-unsigned.ipa \
  --config "$REPORT/artifacts/se3-ios26-profile.json" \
  --json --report /path/to/se3-fullwidth-tapfix-report.json
```

The expected output SHA-256 with the same Python/zlib version is
`b7a10445e75d0ea814ce22f53073e36625f93b95259abb81e15b757fb7d30db8`. The previous
full-width preview candidate (no tap-mask key, confirmed on device for preview/capture/develop
but crashing on tap) reproduces with patcher commit `7b0d7d4` and this repository at commit
`78fa841`: expected output SHA-256
`4b04f2f3a3c354923eba8e2319eff1084ead8ca92986dc3f9daa720fb0e9419e`. The same profile at patcher
commit `7c75999` produced the tested first UI layout candidate
(`a7d2c35b52c1ac1f96307dc66083cb7db80e825d11c6420130282eaff642bce3`). The earlier
camera-working SE 3 candidate used the same profile with `cameraUILayoutFix` disabled.

An unsigned patched IPA is **not installable on stock iOS**. The XR v8 build was tested on
the author's jailbroken iPhone XR via TrollStore Lite; SE 3 builds were signed externally by
the device owner (no certificates or provisioning profiles are distributed here). Do not
expect App Store, AltStore, or stock-iOS installation to accept an unsigned IPA, and do not
upload or distribute the proprietary IPA.

## Tooling reference

- Patching tool and full docs:
  [MeterCraft/ios-compatibility-patcher](https://github.com/MeterCraft/ios-compatibility-patcher)
  - [Research notes](https://github.com/MeterCraft/ios-compatibility-patcher/blob/main/docs/research.md#6-known-app-level-gate-indigobonsai-isdevicesupported)
  - [Limitations](https://github.com/MeterCraft/ios-compatibility-patcher/blob/main/docs/limitations.md)
- Adobe Project Indigo announcement: <https://research.adobe.com/articles/indigo/indigo.html>
- Apple's public device/OS support information and Indigo's official compatibility notes apply;
  neither the iPhone XR nor the iPhone SE (3rd generation) is on Adobe's supported list.

## Disclaimer

This is independent research, not affiliated with or endorsed by Adobe. Project Indigo,
Bonsai and Apple iOS are trademarks of their respective owners. No bypass of Apple code-signing
trust, DRM, anti-piracy or anti-cheat protections is provided or claimed. Only the author's own
jailbroken device was used for testing; no third-party devices or accounts were accessed.
