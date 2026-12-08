# Claude_instructor.md - Handover & Project Reference for Claude

Owner (Kanak) gives Claude ONLY this file at the start of a new chat. Read it fully, then follow Section 9 (Start Procedure).
Last updated: 2026-12-08 (synced with `dev` HEAD `c0541b0`, PR #136).

---

## 1. Owner Preferences
- Answers in minimum words, terse, structured. Complete copy-paste-ready commands/prompts, not vague snippets.
- End every answer with `Next step: ...` (`agent.md` rule 15).
- Be honest. Say `"I'm not sure"` / `"NOT VERIFIED"` when unsure or unverified. Never claim something was tested if it was not.
- Separate **Done / Not done / Needs my decision**.

---

## 2. Project Identity & Tech Stack
- **Path**: `C:\Users\kanak\AndroidStudioProjects\Lensora_Ai`
- **Repo**: `https://github.com/KanakSaini04/Lensora_Ai` (`main` = release, `dev` = integration). Step branches branch from latest `dev` (`step-<NN>-<slug>`).
- **App**: `Lensora_Ai`, package `com.lensora.ai`, `versionCode = 1`, `versionName = "1.0.0"`.
- **Purpose**: Offline-first and free of cost computational photography Android app with pure Camera2 L0–L4 architecture, TFLite neural AI pipeline (scene classification, LaMa object eraser, Real-ESRGAN 2x net super-res), VN-style Media3 video/photo editor, 3D LUT/AGSL vibes, and Google Drive Cloud Vault sync (free tier).
- **Build & SDK (`gradle/libs.versions.toml`, `app/build.gradle.kts`, `gradle-wrapper.properties`)**:
  - Gradle `9.4.1`, AGP `9.2.1`, Kotlin `2.1.20`, KSP `2.1.20-1.0.31`, Java 11 source/target compatibility
  - `compileSdk = 36`, `minSdk = 33`, `targetSdk = 35`
  - Compose BOM `2025.02.00`, Material 3, Navigation Compose `2.8.8`, SplashScreen `1.0.1`
  - Hilt `2.60.1`, WorkManager `2.10.0`, Coil `2.7.0`, OkHttp `4.12.0`, Security Crypto `1.0.0`, ZXing Core `3.5.3`
  - TensorFlow Lite `2.16.1` (`tensorflow-lite` + `tensorflow-lite-gpu`)
  - Media3 `1.11.1` (`media3-exoplayer`, `media3-transformer`, `media3-effect`, `media3-common`)
  - Kotlinx Serialization JSON `1.8.0`
- **Truth Sources (read in this order)**:
  1. `GEMINI.md` (v2 rulebook for implementing agents; Section 0 = locks, Section 8 = run/device policy, Section 9 = `reply.md`, Section 12 = quality bar, Section 13 = owner gate, Section 15 = Device State Guard)
  2. `agent.md` (mandatory AI agent & prompt rules 1–21)
  3. `PROJECT_HANDOFF.md` (architecture, roadmap, repo map)
  4. `progress.md`, `CHANGELOG.md`, `report.md`, `BUILD_QUEUE.md`, `reply.md` (latest agent report)
  5. `docs/MODEL_AUDIT.md`, `docs/MODEL_SUPPLY_PLAN.md`, `docs/probe/camera_probe_report.json`, `docs/Document/*`

---

## 3. Locked Decisions (Never Change Without Explicit Owner OK)
- **Camera Engine**: Pure **Camera2 API** only. **Strictly zero CameraX** dependencies anywhere.
- **Architecture**: L0–L4 computational camera pipeline (see Section 11).
- **Theme (Obsidian Royal)**: Background `#0E0E0E` (`PitchBlackBackground`), Surface `#131313` (`CharcoalSurface`), Primary Royal Blue `#2563EB` (`RoyalBlue`), Highlight Cyan `#00E5FF`, Inter font. Existing pills, emoji mode labels, and translucent glass overlays stay. New UI must reuse theme tokens. Never use `Modifier.blur()` on containers with text or icons.
- **Navigation**: 5 fixed bottom tabs (`Camera`, `Studio`, `Gallery`, `Vibes`, `Settings`) + nested routes `probe_lab` and `quick_view`. Back from a secondary tab returns to `Camera`.
- **Camera Modes**: All 27 camera modes stay (`SOON` badge allowed; deleting any mode is forbidden).
- **Free-of-Cost Policy**: Offline-first and free of cost. All AI inference runs on-device. Network is allowed only for free services the owner has approved: GitHub Release model downloads and Google Drive Cloud Vault (free tier). No paid API, no billing account, no API key or secret in the APK or repo, no analytics or ads. Any new network feature needs owner approval.
- **Never remove a feature.** Never touch `local.properties`, keystores, tokens, or personal data. Never change gradle/SDK/manifest/Room/signing unless the task explicitly requires it or the owner approves.

---

## 4. Roles & Active Agents
- **Owner (Kanak)**: Sets goals and acceptance criteria (WHAT). Only the owner types `VERIFIED <feature>` (`OWNER-VERIFIED`).
- **Claude (architect + reviewer)**: Audits code/evidence by severity, writes ONE prompt per task for the implementing agent, verifies claims against real files/outputs on disk. Does not write app code unless asked.
- **Implementing Agents** (choose HOW, implement, build, run unit tests, run emulator/device checks, Break-It, commit, push branch, PR into `dev`, merge only after Section 12 gates pass, overwrite `reply.md`):
  - Gemini / Codex / Antigravity agents in Android Studio / Antigravity IDE.
  - Must read `GEMINI.md`, `agent.md`, `PROJECT_HANDOFF.md` at the start of every task and overwrite `reply.md` at the end.

---

## 5. Devices & Run Policy (`GEMINI.md` §§8, 15)
- **Default Emulator (`EMULATOR`)**: `Medium_Phone`, Android 16 / API 35/36, serial `emulator-5554`. Always pass `-s emulator-5554` to `adb`. Never store emulator PIN in repo files, logs, commits, or PRs.
- **Physical Device (`DEVICE`)**: Xiaomi Redmi Note 13 Pro 5G (`2312DRA50I`, codename `garnet`, Snapdragon 7s Gen 2, 8 GB RAM, Android 16 / HyperOS 3.0, serial `5ceab3e6`).
  - **Redmi Access Protocol (MANDATORY)**: Before touching the Redmi, send `"I need the Redmi for <what>, about <N> minutes. Reply READY."`, then STOP and wait. When done, say `"Redmi free"`.
  - **Hardware Probe Facts (`docs/probe/camera_probe_report.json`)**:
    - Camera `0` (`BACK`, `LEVEL_3`): binned `4080x3060` (12.5 MP; 200 MP raw stream not exposed by Camera2 HAL), ISO `50–3200`, exposure `0.083 ms–1000.0 ms` (1 s max), `minFocusDistanceDiopters = 10`, AE FPS ranges `[1,5]`, `[5,5]`, `[10,10]`, `[14,14]`, `[15,15]`, `[12,24]`, `[24,24]`, `[7,30]`, `[14,30]`, `[30,30]`, supports `RAW_SENSOR`, `CONSTRAINED_HIGH_SPEED_VIDEO`, `MANUAL_SENSOR`, `YUV_REPROCESSING`, `OIS`, `VIDEO_STABILIZATION`. `isLogicalMultiCamera = false`, `concurrentCameras = []`.
    - Camera `1` (`FRONT`, `LEVEL_3`): `2304x1728`, ISO `50–801`, exposure `0.072 ms–294.9 ms`, `minFocusDistanceDiopters = 0`.
- **Device State Guard (`GEMINI.md` §15)**: Required on EVERY `adb` tap/key batch: pre-flight (`dumpsys power` awake, `dumpsys window` unlocked & `com.lensora.ai/.MainActivity` focused, active mode confirmed) -> single recovery max -> post-check (`L0 Still Capture HAL Result Proof` + JPEG in DCIM) -> incident log in `reply.md`.
- **Result Labeling**: Every verification MUST be labeled **EMULATOR** or **DEVICE**. Emulator never counts as Redmi HAL verification.

---

## 6. Rules for Every Prompt Claude Writes (`agent.md` & `GEMINI.md`)
1. One task per prompt; no mixing features. Include context, exact goal (what, not how), files to touch, constraints, test steps, acceptance criteria.
2. Demand real compiling code only (no stubs, TODOs, placeholders, fake sample generators, or swallowed `catch`/`!!`/`@Suppress`).
3. Demand one branch from `dev` (`step-<NN>-<slug>`), atomic commits (`type(scope): Step NN - summary`), push, PR into `dev`, merge only after Section 12 gates pass. Never push to `main` or force-push.
4. Demand Section 14 completion protocol: build + unit tests + emulator run + `adb -s emulator-5554 logcat -d -s AndroidRuntime:E` + scaled Break-It (5 small fix / 10 step / 25 feature) + self-code-review (including Compose `rememberUpdatedState` stale-value check) + docs sync (`progress.md`, `CHANGELOG.md`, `PROJECT_HANDOFF.md`, `report.md`, `README.md` if behavior changed) + overwrite `reply.md` with Reviewer Verification Block (items `a`–`i`).
5. Demand review package before review: `.\scripts\prepare_claude_review.ps1 -Step "<name>" -Since <commit>` -> `Claude_review.zip`.
6. Review by severity: **privacy/data loss > crash > wrong behavior > performance**.
7. Status ladder: `IMPLEMENTED` -> `AGENT-VERIFIED` -> `OWNER-VERIFIED` (owner types `VERIFIED <feature>`). Never allow agents to write `OWNER-VERIFIED` or `DONE` without owner confirmation.

---

## 7. Current State & Verified Metrics (as of `dev` `c0541b0`, 2026-12-08)
- **Git**: Branch `dev` at `c0541b0` (`fix(camera): Step 31c6 - evidence-only correction pass (#136)`).
- **Recent Merged PRs**:
  - `#136` (`c0541b0`): Step 31c6 - evidence-only correction pass (Redmi 5-mode HAL proof, NIGHT VISION `ControlMode=2, SceneMode=5`, DOCUMENT `EdgeMode=0` scratch echo, ASTRO 30.00 FPS preview).
  - `#135` (`f360cba`): Step 31c5 - sub-second ms formatting, honest NIGHT VISION toast, Section 15 Device State Guard, raw evidence in `docs/evidence/31c5/`.
  - `#134` (`5e2841c`): Step 31c4 - ISO 3200 clamped with `lower <= upper` guard, `formatModeFeedbackLabel`, `ControlMode`/`SceneMode` proof logging.
  - `#133` (`ed1c3f4`): Step 31c3 - ASTRO 1s still-only exposure (30 FPS preview), `Slow-Motion` marked `SOON`, `TotalCaptureResult` proof log.
  - `#132` (`aa279c0`): Step 31c2 - removed wrong barcode scene override on FOOD & 120fps lock on SLOW-MOTION.
  - `#131` (`7fe2fdc`): Step OG - Owner Verification Gate (§13) & Completion Protocol (§14).
  - `#130` (`3c00630`): Step 31c - `ModeSettingsHelper.kt` still-capture capability clamping.
  - `#126`–`#129`: Step 3.0/3.1 Camera Capability Probe & 27-mode audit (`docs/probe/camera_probe_report.json`).
  - `#122`–`#125`: Step M1 Real TFLite models (`scene_classifier.tflite`, `real_esrgan_v2.tflite`), non-blocking `AiProcessorService` Channel queue, 50MP ~8160x6120 Redmi output.
  - `#116` (`f271b7a`): Step Z14f Studio brush stale-value fix & layout weights (owner verified on Redmi).
  - `#102`–`#107`: Master Build P0–P9 + Z-series (Studio Lightroom layout, Gallery Media3 playback, portrait lock + EXIF sensor orientation, video toast main-thread fix, strings extraction).
- **Unit Test Suite (verified from `app/build/test-results/testDebugUnitTest/*.xml`)**: **24 test classes, 152 tests, 0 failures, 0 errors, 0 skipped**.
- **Owner-Verified vs Agent-Verified**:
  - Owner confirmed on Redmi in `progress.md` / `BUILD_QUEUE.md`: Z5, Z7, Z8, Z10, Z10b, Z11, Z12, Z14f.
  - Camera modes & recent Step 31c–31c6 remain `AGENT-VERIFIED` awaiting owner check (`reply.md` §12).

---

## 8. Open Gaps, Known Issues & Needs Owner Decision
1. **Launch Gate (`GEMINI.md` §11) — NOT Launch-Ready**:
   - `app/build.gradle.kts` `release` buildType has `isMinifyEnabled = false` (`releaseTest` has `isMinifyEnabled = true`, `isShrinkResources = true` with debug signing).
   - Release keystore missing; `PRIVACY_DRAFT` / in-app Privacy Policy & Terms need owner legal review, public URL, and custom domain/support email; adaptive/monochrome icon audit pending.
2. **Dehaze Model Missing**: `app/src/main/assets/manifest.json` has `"dehaze": { "file_name": "dehaze.tflite", "url": null, "sha256": null }`. Night Vision currently uses HAL scene mode (`CONTROL_SCENE_MODE_NIGHT`), not neural dehaze.
3. **ASTRO vs DEEP SKY Duplication**: Both request 1s max HAL-clamped exposure, ISO 3200, infinity focus without multi-frame stacking. Needs owner decision: (a) keep both with honest labels, (b) implement multi-frame stacking in DEEP SKY, or (c) mark DEEP SKY `SOON` until stacking is built.
4. **DOCUMENT Edge Mode Proof**: HAL write echo (`EDGE_MODE_OFF -> EdgeMode=0`) is proven, but `EDGE_MODE_HIGH_QUALITY` visual sharpening effect is not separately measurable from logcat alone.
5. **Flash Policy Observation**: `reply.md` notes NIGHT VISION, PRO MACRO, DOCUMENT showed `AeMode=3` (`ON_ALWAYS_FLASH`) or `2` when flash icon was not toggled OFF.
6. **Hardcoded UI Strings Remaining**: Unextracted strings reported in `GalleryScreen.kt`, `QuickViewScreen.kt`, `CameraScreen.kt`, and `MoreModesSheet.kt`.
7. **RAW DNG in Studio**: `GalleryRepository.getAllPhotos()` uses `GalleryFilter.PHOTOS`, which excludes `.dng` files from Studio filmstrip.
8. **Doc Drift Note**: `PROJECT_HANDOFF.md` §0 still reflects Step 31c5 (`step-31c5-evidence-correction`) instead of Step 31c6 (`c0541b0`), and its older sections (§§5, 13, 14, 16) reference historical test counts (21/83) from earlier phases. Trust `c0541b0` / `reply.md` / test XMLs (`152` tests across `24` classes).
9. **Mode List Count Audit**: `CameraMode.kt` has 6 carousel modes; `MoreModesSheet.kt` has 13 `proToolsList` items + 9 `signatureBrandsList` items (28 UI entries total, including `Tele-Cine`, `3D Spatial`, `360 Sphere`, `Stop Motion`, `Sony G`, `Samsung`, `Apple`, `Pixel` as `SOON`), while `README.md` / `CameraController.kt` also track `FOOD`, `BEAUTY`, `WATERMARK`, `RAW DNG`, `SCAN`, `ULTRA MACRO`, `DUAL-VIDEO`. Do NOT delete any mode; reconcile only with owner OK.

---

## 9. Start Procedure for a New Chat
1. Read this file (`Claude_instructor.md`), then `GEMINI.md`, `agent.md`, `PROJECT_HANDOFF.md`, `progress.md`, and `reply.md`.
2. Inspect `git status` and `git log --oneline -5` before proposing work.
3. Reply concisely: current state in 3 lines, then `Next step: ...`.
4. Wait for the owner's goal before sending a task prompt to an implementing agent.

---

## 10. Verified Commands
```powershell
# Run all JVM unit tests
./gradlew cleanTestDebugUnitTest testDebugUnitTest --rerun-tasks

# Sum unit test XML results
$xmls = Get-ChildItem app\build\test-results\testDebugUnitTest\*.xml
$c=0;$t=0;$f=0;$e=0;$s=0; foreach($x in $xmls){ [xml]$d=Get-Content $x.FullName; $ts=$d.testsuite; $c++; $t+=[int]$ts.tests; $f+=[int]$ts.failures; $e+=[int]$ts.errors; $s+=[int]$ts.skipped }; "Classes: $c, Tests: $t, Failures: $f, Errors: $e, Skipped: $s"

# Build & install Debug APK on emulator
./gradlew assembleDebug
adb -s emulator-5554 install -r app/build/outputs/apk/debug/app-debug.apk
adb -s emulator-5554 shell pm grant com.lensora.ai android.permission.CAMERA
adb -s emulator-5554 shell pm grant com.lensora.ai android.permission.RECORD_AUDIO
adb -s emulator-5554 shell am start -n com.lensora.ai/.MainActivity

# Logcat crash audit
adb -s emulator-5554 logcat -d -s AndroidRuntime:E

# Package Claude review bundle
.\scripts\prepare_claude_review.ps1 -Step "<step-name>" -Since <commit>
```

---

## 11. Architecture & Code Map Reference
- **L0–L4 Computational Pipeline**:
  - `L0 Safe Core HAL` (`camera/CameraController.kt`, `camera/VideoRecorder.kt`, `camera/ModeSettingsHelper.kt`): Camera2 `CameraDevice` / `CameraCaptureSession`, 1080p `SurfaceTexture` preview, 12.5MP JPEG `ImageReader`, atomic `.tmp` MediaStore journal, `OrientationEventListener` EXIF/video rotation, `TotalCaptureResult` HAL proof logging.
  - `L1 Light AI Director` (`ai/SceneClassifier.kt`, `ai/SceneLabelMap.kt`, `ai/ModelManager.kt`): 2 FPS / 500 ms loop on `Dispatchers.Default`; runs `scene_classifier.tflite` (Places365 ResNet-18 FP16 NCHW `[1,3,224,224]` -> `[1,365]`) with heuristic fallback + `CoachingHintHelper`.
  - `L2 AI Planner` (`ai/AiPlanner.kt`): Rule-based scene-to-camera parameter orchestration.
  - `L3 Heavy AI Pipeline` (`ui/studio/ObjectEraser.kt`, `ai/RealEsrganEngine.kt`, `ai/TiledPipelineEngine.kt`, `ai/AiProcessorWorker.kt`, `service/AiProcessorService.kt`): 512x512 tiled processing (`BitmapRegionDecoder` + `tile.recycle()`); LaMa GPU inpainting; Real-ESRGAN 2x net super-res (4x tile scale, 8px overlap, 266 tiles -> ~50MP); serial `Channel<AiJobRequest>` foreground service (`dataSync`) with progress notification & cancel action.
  - `L4 Anti-AI Validator` (`ai/Validator.kt`): Rejects corrupt/blank tiles outside luminance bounds (`2 < avgLum < 253`).
- **AI Models (`app/src/main/assets/manifest.json` schema v2, parsed by `ManifestParser.kt`)**:
  - `scene_classifier.tflite` (22.78 MB, Places365 FP16, `url` & `sha256` active on GitHub release `models-v1`)
  - `lama_dilated.tflite` (182.65 MB, two-input `"image"` `[1,512,512,3]` + `"mask"` `[1,512,512,1]` -> `[1,512,512,3]`, `url` & `sha256` active)
  - `real_esrgan_v2.tflite` (4.88 MB, `[1,128,128,3]` -> `[1,512,512,3]`, `url` & `sha256` active)
  - `dehaze.tflite` (`url: null`, `sha256: null` — unavailable)
  - Validated at load by `ModelContractChecker.kt` & `ModelFileGuard.kt`.
- **5 Core Tabs (`ui/navigation/Navigation.kt`)**:
  - `Camera` (`ui/camera/CameraScreen.kt`, `CameraTopBar.kt`, `CameraPreview.kt`, `CameraModeCarousel.kt`, `MoreModesSheet.kt`, `ProModeControls.kt`, `AgslShaders.kt`, `FilmGrainShader.kt`)
  - `Studio` (`ui/studio/StudioScreen.kt`, `StudioViewModel.kt`, `ImageEditor.kt`, `ObjectEraser.kt`, `LutParser.kt`, `LutShader.kt`, + `editor/ui/ProjectsScreen.kt`, `EditorScreen.kt`, `ProjectViewModel.kt` for VN-style video editing via `TimelineEditEngine.kt`, `ProjectRepository.kt`, `ProjectImporter.kt`, `TemplateLoader.kt`, `ExportPlanBuilder.kt`, `ExportWorker.kt`)
  - `Gallery` (`ui/gallery/GalleryScreen.kt`, `QuickViewScreen.kt`, `QuickViewVideoPlayer.kt`, `VideoThumbnailLoader.kt`, `data/GalleryRepository.kt`)
  - `Vibes` (`ui/vibes/VibesScreen.kt`, `VibeState.kt`)
  - `Settings` (`ui/settings/SettingsScreen.kt`, `utils/SystemMonitor.kt`, `ai/ModelDownloaderWorker.kt`, `auth/GoogleAuthManager.kt`, `ai/CloudSyncWorker.kt`, `data/VaultCrypto.kt`)
- **27+ Camera Modes (`CameraMode.kt` & `MoreModesSheet.kt`)**:
  - Carousel (6): `✨ AI AUTO`, `PHOTO`, `PORTRAIT`, `VIDEO`, `CINEMATIC`, `PRO`.
  - Pro Tools (13): `High-Res`, `Astro`, `Deep Sky`, `Night Vision`, `Document`, `Panorama`, `Slow-Motion` (`SOON`), `Tele-Cine` (`SOON`), `Pro Macro`, `Time-Lapse`, `3D Spatial` (`SOON`), `360 Sphere` (`SOON`), `Stop Motion` (`SOON`).
  - Signature Brands (9): `Leica`, `ZEISS`, `Hasselblad`, `XMAGE`, `Harcourt`, `Sony G` (`SOON`), `Samsung` (`SOON`), `Apple` (`SOON`), `Pixel` (`SOON`).
  - Legacy/README mode specs also handled in `CameraController` / `ModeSettingsHelper`: `FOOD`, `BEAUTY`, `WATERMARK`, `RAW DNG`, `SCAN`, `ULTRA MACRO`, `DUAL-VIDEO`.
- **Hardware Probe (`domain/probe/`)**: `CameraProbeP1.kt`, `CameraProbeP2.kt`, `CameraProbeP3.kt`, `FullCameraProbeExporter.kt`, `ui/probe/ProbeLabScreen.kt`.
- **Tests (`app/src/test/java/com/lensora/ai/` & `app/src/androidTest/java/com/lensora/ai/`)**: 24 JVM unit test classes (152 tests) + 3 instrumented test classes (`NavigationTest.kt`, `ExampleInstrumentedTest.kt`, `FullCameraProbeExporterDeviceTest.kt`).
