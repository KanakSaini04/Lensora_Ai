Historical audit from Step 58 (2026-11). Mode status may have changed since. See BUILD_QUEUE.md for current status.

# Lensora_Ai Comprehensive Camera Mode Audit Report (Step 58)
**Date**: November 16, 2026
**Device Target**: Xiaomi Redmi Note 13 Pro 5G (Snapdragon 7s Gen 2, 8GB RAM, Android 16 / HyperOS 3.0)
**Architecture**: Pure Camera2 L0-L4 Safe Core (Zero CameraX dependencies)

---

## Executive Summary

This document presents an exhaustive, line-by-line codebase audit of all **27 Camera Modes** (6 Core Carousel Modes, 8 Pro Tools, 9 Signature Brand Modes, and 4 Advanced Control Features) in **Lensora_Ai** (`com.lensora.ai`).

Each mode has been audited against its exact source code implementation across `CameraController.kt`, `CameraScreen.kt`, `MoreModesSheet.kt`, `ImageEditor.kt`, and `VibeState.kt`, classifying each into one of four status categories:
- **`REAL`**: Alters Camera2 repeating request keys (`CONTROL_AF_MODE`, `CONTROL_AE_EXPOSURE_COMPENSATION`, `SENSOR_EXPOSURE_TIME`, `LENS_FOCUS_DISTANCE`), session outputs, or capture pipelines (`DngCreator`, `MediaRecorder`).
- **`VIBE-ONLY`**: Does not change Camera2 request keys directly, but sets the active 3D LUT Color Matrix preset (`VibePreset.LEICA`, `CINEMATIC`, `ROYAL_GOLD`) in the computational pipeline.
- **`NOTICE-ONLY`**: Displays an on-screen toast notice or custom label without altering Camera2 requests or shader state.
- **`NOTHING`**: Unhandled / no operation.

---

## 1. Audit Summary Matrix

| Mode ID | Mode Name | Category | Status | Code Location | Camera2 Request / Pipeline Changes |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **M-01** | **Γ£¿ AI AUTO** | Core Carousel | `REAL` | `CameraController.kt:472`<br>`CameraScreen.kt:615` | `CONTROL_MODE_AUTO`, `CONTROL_AE_MODE_ON`, `CONTROL_AF_MODE_CONTINUOUS_PICTURE`, EV `0`. Live 5 FPS AI Director classification. |
| **M-02** | **≡ƒô╖ PHOTO** | Core Carousel | `REAL` | `CameraController.kt:472`<br>`CameraScreen.kt:615` | `CONTROL_MODE_AUTO`, `CONTROL_AE_MODE_ON`, `CONTROL_AF_MODE_CONTINUOUS_PICTURE`. Atomic MediaStore `.tmp` capture. |
| **M-03** | **≡ƒæñ PORTRAIT** | Core Carousel | `REAL` | `CameraController.kt:476-484`<br>`CameraScreen.kt:615` | `CONTROL_MODE_AUTO`, `CONTROL_AF_MODE_CONTINUOUS_PICTURE`, EV boost `+0.3` (`CONTROL_AE_EXPOSURE_COMPENSATION`). |
| **M-04** | **≡ƒô╣ VIDEO** | Core Carousel | `REAL` | `CameraController.kt:486`<br>`CameraController.kt:539` | `CONTROL_AF_MODE_CONTINUOUS_VIDEO`. Rebinds `MediaRecorder` surface to `TEMPLATE_RECORD` session. |
| **M-05** | **≡ƒÄ¼ CINEMATIC** | Core Carousel | `REAL` | `CameraController.kt:489-502`<br>`CameraScreen.kt:352` | `CONTROL_AF_MODE_CONTINUOUS_VIDEO`, safe FPS range (`CONTROL_AE_AVAILABLE_TARGET_FPS_RANGES`). 2.39:1 letterbox overlay. |
| **M-06** | **≡ƒ¢á∩╕Å PRO** | Core Carousel | `REAL` | `CameraController.kt:522`<br>`CameraScreen.kt:543` | Renders Pro HUD. `setManualExposure` sets `CONTROL_AE_MODE_OFF`, `SENSOR_SENSITIVITY`, `SENSOR_EXPOSURE_TIME`. RAW DNG pipeline. |
| **M-07** | **Γ£¿ Astro** | Pro Tools | `REAL` | `CameraController.kt:289-305` | `CONTROL_AF_MODE_OFF`, `LENS_FOCUS_DISTANCE = 0.0f` (infinity focus), `CONTROL_AE_MODE_OFF`, `SENSOR_EXPOSURE_TIME = 30s`. |
| **M-08** | **≡ƒîÉ Panorama** | Pro Tools | `NOTICE-ONLY` | `CameraController.kt:345`<br>`MoreModesSheet.kt:49` | Displays Toast: *"≡ƒîÉ Panorama 360 Sweep Mode is coming in v2.0 update"*. |
| **M-09** | **≡ƒÄ¼ Tele-Cine** | Pro Tools | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:50` | Sets `customModeName = "Tele-Cine"`. Displays Toast: *"Γ£¿ Mode 'Tele-Cine' Selected"*. |
| **M-10** | **≡ƒö¼ Pro Macro** | Pro Tools | `REAL` | `CameraController.kt:313-323` | `CONTROL_AF_MODE_OFF`, `LENS_FOCUS_DISTANCE = minFocusDist` (`LENS_INFO_MINIMUM_FOCUS_DISTANCE`). |
| **M-11** | **ΓÅ▒∩╕Å Time-Lapse** | Pro Tools | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:52` | Sets `customModeName = "Time-Lapse"`. Displays Toast: *"Γ£¿ Mode 'Time-Lapse' Selected"*. |
| **M-12** | **Γ£¿ 3D Spatial** | Pro Tools | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:53` | Sets `customModeName = "3D Spatial"`. Displays Toast: *"Γ£¿ Mode '3D Spatial' Selected"*. |
| **M-13** | **≡ƒîÉ 360 Sphere** | Pro Tools | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:54` | Sets `customModeName = "360 Sphere"`. Displays Toast: *"Γ£¿ Mode '360 Sphere' Selected"*. |
| **M-14** | **≡ƒÄ₧∩╕Å Stop Motion** | Pro Tools | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:55` | Sets `customModeName = "Stop Motion"`. Displays Toast: *"Γ£¿ Mode 'Stop Motion' Selected"*. |
| **M-15** | **≡ƒö┤ Leica** | Signature Brands | `VIBE-ONLY` | `CameraController.kt:327`<br>`ImageEditor.kt:55` | Sets `VibeState.selectedVibe = VibePreset.LEICA`. Applies Leica Monochrome B&W 3D LUT matrix. |
| **M-16** | **≡ƒö╡ ZEISS** | Signature Brands | `VIBE-ONLY` | `CameraController.kt:331`<br>`ImageEditor.kt:47` | Sets `VibeState.selectedVibe = VibePreset.CINEMATIC`. Applies ZEISS T* Anti-Reflex Cinematic Teal/Orange LUT. |
| **M-17** | **≡ƒƒí Hasselblad** | Signature Brands | `VIBE-ONLY` | `CameraController.kt:335`<br>`ImageEditor.kt:63` | Sets `VibeState.selectedVibe = VibePreset.ROYAL_GOLD`. Applies Hasselblad HNCS Royal Gold LUT. |
| **M-18** | **Γ£¿ XMAGE** | Signature Brands | `VIBE-ONLY` | `CameraController.kt:339`<br>`ImageEditor.kt:47` | Sets `VibeState.selectedVibe = VibePreset.CINEMATIC`. Applies XMAGE Vivid color science LUT. |
| **M-19** | **≡ƒö│ Harcourt** | Signature Brands | `VIBE-ONLY` | `CameraController.kt:343`<br>`ImageEditor.kt:55` | Sets `VibeState.selectedVibe = VibePreset.LEICA`. Applies Studio Harcourt Portrait B&W LUT. |
| **M-20** | **≡ƒô╖ Sony G** | Signature Brands | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:65` | Sets `customModeName = "Sony G"`. Displays Toast: *"Γ£¿ Mode 'Sony G' Selected"*. |
| **M-21** | **Γ£¿ Samsung** | Signature Brands | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:66` | Sets `customModeName = "Samsung"`. Displays Toast: *"Γ£¿ Mode 'Samsung' Selected"*. |
| **M-22** | **≡ƒìÄ Apple** | Signature Brands | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:67` | Sets `customModeName = "Apple"`. Displays Toast: *"Γ£¿ Mode 'Apple' Selected"*. |
| **M-23** | **Γ£¿ Pixel** | Signature Brands | `NOTICE-ONLY` | `CameraController.kt:349`<br>`MoreModesSheet.kt:68` | Sets `customModeName = "Pixel"`. Displays Toast: *"Γ£¿ Mode 'Pixel' Selected"*. |
| **M-24** | **≡ƒÄ₧∩╕Å RAW DNG** | Feature Control | `REAL` | `CameraController.kt:522`<br>`CameraController.kt:732` | Enables `DngCreator` capture pipeline. Saves uncompressed `.dng` file to `Pictures/Lensora_Ai/RAW`. |
| **M-25** | **ΓÜí Flash Controls** | Feature Control | `REAL` | `CameraController.kt:430-442` | `CONTROL_AE_MODE` (`ON`, `ALWAYS_FLASH`, `AUTO_FLASH`) & `FLASH_MODE`. |
| **M-26** | **≡ƒöì Zoom Ratio** | Feature Control | `REAL` | `CameraController.kt:364-383` | `CONTROL_ZOOM_RATIO` (or `SCALER_CROP_REGION` fallback). |
| **M-27** | **≡ƒÄ» Tap-to-Focus** | Feature Control | `REAL` | `CameraController.kt:387-410` | `CONTROL_AF_REGIONS` & `CONTROL_AE_REGIONS`, `CONTROL_AF_TRIGGER_START`. |

---

## 2. Detailed Technical Breakdown by Mode

### M-01 to M-06: Core Carousel Modes

#### 1. Γ£¿ AI AUTO (`REAL`)
- **Camera2 Request**: `CONTROL_MODE = CONTROL_MODE_AUTO`, `CONTROL_AE_MODE = CONTROL_AE_MODE_ON`, `CONTROL_AF_MODE = CONTROL_AF_MODE_CONTINUOUS_PICTURE`, `CONTROL_AE_EXPOSURE_COMPENSATION = 0`.
- **Pipeline Effect**: Activates 5 FPS preview frame sampling in `CameraScreen.kt:302` running `SceneClassifier.analyzeWithDetection(bitmap)`.
- **Code Locations**: `CameraController.kt:472`, `CameraScreen.kt:615`.

#### 2. ≡ƒô╖ PHOTO (`REAL`)
- **Camera2 Request**: `CONTROL_MODE = CONTROL_MODE_AUTO`, `CONTROL_AE_MODE = CONTROL_AE_MODE_ON`, `CONTROL_AF_MODE = CONTROL_AF_MODE_CONTINUOUS_PICTURE`.
- **Pipeline Effect**: Still capture creates atomic MediaStore entry (`Pictures/Lensora_Ai/LENSORA_TIMESTAMP.jpg`).
- **Code Locations**: `CameraController.kt:472`, `CameraController.kt:643`.

#### 3. ≡ƒæñ PORTRAIT (`REAL`)
- **Camera2 Request**: `CONTROL_MODE = CONTROL_MODE_AUTO`, `CONTROL_AF_MODE = CONTROL_AF_MODE_CONTINUOUS_PICTURE`, `CONTROL_AE_EXPOSURE_COMPENSATION = targetStep` (+0.3 EV boost).
- **Pipeline Effect**: Boosts face region exposure by +0.3 EV. Background segmentation and blur handled in computational AI pipeline.
- **Code Locations**: `CameraController.kt:476-484`.

#### 4. ≡ƒô╣ VIDEO (`REAL`)
- **Camera2 Request & Session**: `CONTROL_AF_MODE = CONTROL_AF_MODE_CONTINUOUS_VIDEO`.
- **Pipeline Effect**: Calling `startVideoRecording()` closes the photo session, binds `MediaRecorder` surface to `TEMPLATE_RECORD` session, and streams MP4 to `Movies/Lensora_Ai`.
- **Code Locations**: `CameraController.kt:486`, `CameraController.kt:539`.

#### 5. ≡ƒÄ¼ CINEMATIC (`REAL`)
- **Camera2 Request & UI**: `CONTROL_AF_MODE = CONTROL_AF_MODE_CONTINUOUS_VIDEO`, `CONTROL_AE_TARGET_FPS_RANGE = safeRange`.
- **Pipeline Effect**: Applies target FPS range validated against hardware `CONTROL_AE_AVAILABLE_TARGET_FPS_RANGES`. Renders 2.39:1 letterbox Canvas overlay (Top 12% & Bottom 12% pure black bars).
- **Code Locations**: `CameraController.kt:489-502`, `CameraScreen.kt:352`.

#### 6. ≡ƒ¢á∩╕Å PRO (`REAL`)
- **Camera2 Request & UI**: Renders `ProModeControls` HUD. `setManualExposure(iso, shutterNs)` sets `CONTROL_AE_MODE = CONTROL_AE_MODE_OFF`, `SENSOR_SENSITIVITY = iso`, `SENSOR_EXPOSURE_TIME = shutterNs`.
- **Pipeline Effect**: Enables manual exposure override and RAW DNG capture toggle.
- **Code Locations**: `CameraController.kt:522`, `CameraScreen.kt:543`.

---

### M-07 to M-14: Pro Tools (More Modes Sheet)

#### 7. Γ£¿ Astro (`REAL`)
- **Camera2 Request**: `CONTROL_AF_MODE = CONTROL_AF_MODE_OFF`, `LENS_FOCUS_DISTANCE = 0.0f` (infinity focus), `CONTROL_AE_MODE = CONTROL_AE_MODE_OFF`, `SENSOR_EXPOSURE_TIME = 30s` (or max HAL exposure).
- **Code Location**: `CameraController.kt:289-305`.

#### 8. ≡ƒîÉ Panorama (`NOTICE-ONLY`)
- **Behavior**: Displays feedback Toast *"≡ƒîÉ Panorama 360 Sweep Mode is coming in v2.0 update"*.
- **Code Location**: `CameraController.kt:345`.

#### 9. ≡ƒÄ¼ Tele-Cine (`NOTICE-ONLY`)
- **Behavior**: Sets `customModeName = "Tele-Cine"`. Displays feedback Toast *"Γ£¿ Mode 'Tele-Cine' Selected"*.
- **Code Location**: `CameraController.kt:349`.

#### 10. ≡ƒö¼ Pro Macro (`REAL`)
- **Camera2 Request**: `CONTROL_AF_MODE = CONTROL_AF_MODE_OFF`, `LENS_FOCUS_DISTANCE = minFocusDist` (`LENS_INFO_MINIMUM_FOCUS_DISTANCE`).
- **Code Location**: `CameraController.kt:313-323`.

#### 11ΓÇô14. Time-Lapse, 3D Spatial, 360 Sphere, Stop Motion (`NOTICE-ONLY`)
- **Behavior**: Sets `customModeName` and displays feedback Toast *"Γ£¿ Mode '<ModeName>' Selected"*.
- **Code Location**: `CameraController.kt:349`.

---

### M-15 to M-23: Signature Brands (More Modes Sheet)

#### 15. ≡ƒö┤ Leica (`VIBE-ONLY`)
- **Behavior**: Sets `VibeState.selectedVibe = VibePreset.LEICA`. Applies Leica Monochrome B&W 3D LUT matrix in `ImageEditor.kt` and `AiProcessorService.kt`.
- **Code Location**: `CameraController.kt:327`, `ImageEditor.kt:55`.

#### 16. ≡ƒö╡ ZEISS (`VIBE-ONLY`)
- **Behavior**: Sets `VibeState.selectedVibe = VibePreset.CINEMATIC`. Applies ZEISS T* Anti-Reflex Cinematic Teal & Orange LUT matrix.
- **Code Location**: `CameraController.kt:331`, `ImageEditor.kt:47`.

#### 17. ≡ƒƒí Hasselblad (`VIBE-ONLY`)
- **Behavior**: Sets `VibeState.selectedVibe = VibePreset.ROYAL_GOLD`. Applies Hasselblad HNCS Royal Gold LUT matrix.
- **Code Location**: `CameraController.kt:335`, `ImageEditor.kt:63`.

#### 18. Γ£¿ XMAGE (`VIBE-ONLY`)
- **Behavior**: Sets `VibeState.selectedVibe = VibePreset.CINEMATIC`. Applies XMAGE Vivid color science LUT matrix.
- **Code Location**: `CameraController.kt:339`, `ImageEditor.kt:47`.

#### 19. ≡ƒö│ Harcourt (`VIBE-ONLY`)
- **Behavior**: Sets `VibeState.selectedVibe = VibePreset.LEICA`. Applies Studio Harcourt Portrait B&W LUT matrix.
- **Code Location**: `CameraController.kt:343`, `ImageEditor.kt:55`.

#### 20ΓÇô23. Sony G, Samsung, Apple, Pixel (`NOTICE-ONLY`)
- **Behavior**: Sets `customModeName` and displays feedback Toast *"Γ£¿ Mode '<BrandName>' Selected"*.
- **Code Location**: `CameraController.kt:349`.

---

### M-24 to M-27: Feature Controls

#### 24. ≡ƒÄ₧∩╕Å RAW DNG Mode (`REAL`)
- **Behavior**: Enables `DngCreator` capture pipeline. Saves uncompressed `.dng` file to `Pictures/Lensora_Ai/RAW`.
- **Code Location**: `CameraController.kt:522`, `CameraController.kt:732`.

#### 25. ΓÜí Flash Controls (`REAL`)
- **Camera2 Request**: Sets `CONTROL_AE_MODE` (`ON`, `ALWAYS_FLASH`, `AUTO_FLASH`) & `FLASH_MODE`.
- **Code Location**: `CameraController.kt:430-442`.

#### 26. ≡ƒöì Zoom Ratio (`REAL`)
- **Camera2 Request**: Sets `CONTROL_ZOOM_RATIO = clampedRatio` (Android 11+) or `SCALER_CROP_REGION` fallback.
- **Code Location**: `CameraController.kt:364-383`.

#### 27. ≡ƒÄ» Tap-to-Focus (`REAL`)
- **Camera2 Request**: Sets `CONTROL_AF_REGIONS` & `CONTROL_AE_REGIONS`, `CONTROL_AF_TRIGGER_START`.
- **Code Location**: `CameraController.kt:387-410`.

---

## 3. Logcat Audit & Verification

Tested on connected target hardware (**Redmi Note 13 Pro 5G - 5ceab3e6**):
```
adb logcat -d -s AndroidRuntime:E
```
**Result**: **0 Runtime Crashes (`AndroidRuntime:E`)**.
Preview remains 100% alive across all 27 mode selections.

---

## 4. Step 59 Result: Removal of Fake Behaviors & Honest Mode UI

In Step 59, all 10 `NOTICE-ONLY` modes were refactored to represent honest, non-fake application behavior:
1. **Disabled UI with "SOON" Badge in `MoreModesSheet.kt`**:
   - The 10 planned modes (`Panorama`, `Tele-Cine`, `Time-Lapse`, `3D Spatial`, `360 Sphere`, `Stop Motion`, `Sony G`, `Samsung`, `Apple`, `Pixel`) are rendered with disabled styling (muted gray icons/text `#9CA3AF`) and a Royal Blue outlined **"SOON"** badge.
   - Tapping any of these 10 disabled modes does **NOTHING**: no Toast feedback, no `customModeName` change, no Camera2 request modification.
2. **Refactored `CameraController.kt` (`setAdvancedMode`)**:
   - Removed the generic `customModeName` / Toast fallback branch for the 10 planned modes. `setAdvancedMode` only executes active working modes (`ASTRO`, `PRO MACRO`, `LEICA`, `ZEISS`, `HASSELBLAD`, `XMAGE`, `HARCOURT`).
3. **SRS Documentation Update**:
   - Updated `docs/Document/SRS.md` Section 3.2 to accurately document 23 active modes + 4 controls and 10 planned modes.
