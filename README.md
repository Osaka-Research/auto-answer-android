# Auto Answer Android

**Hands-free Android auto-answer and speakerphone call recorder built on native `InCallService` — zero root, zero accessibility hacks, zero cloud.**

![Android](https://img.shields.io/badge/Android-10%2B%20(API%2029%E2%80%9334)-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9.24-7F52FF?logo=kotlin&logoColor=white)
[![Release](https://img.shields.io/github/v/release/Osaka-Research/auto-answer-android)](https://github.com/Osaka-Research/auto-answer-android/releases)
[![Stars](https://img.shields.io/github/stars/Osaka-Research/auto-answer-android?style=social)](https://github.com/Osaka-Research/auto-answer-android/stargazers)

[Quick Start](#quick-start) · [Why This Exists](#why-this-exists) · [Features](#features) · [How It Works](#how-it-works) · [Configuration & Specs](#configuration--specs) · [Limitations](#limitations)

```mermaid
sequenceDiagram
    participant T as Android Telecom
    participant S as CallHandlerService (InCallService)
    participant P as Prefs (SharedPreferences)
    participant R as CallRecorder (MediaRecorder)

    T->>S: onCallAdded(call) [STATE_RINGING]
    S->>P: isAutoAnswerEnabled()
    alt Auto-answer enabled
        Note over S: Wait 400 ms for telecom attach
        S->>T: call.answer(STATE_AUDIO_ONLY)
    end
    T->>S: onStateChanged(STATE_ACTIVE)
    S->>P: isRecordEnabled()
    alt Record enabled
        S->>R: start() -> Speakerphone ON + MIC -> .m4a
    end
    T->>S: onStateChanged(STATE_DISCONNECTED)
    S->>R: stop() -> Release & restore audio routing
```

---

## Why This Exists

Modern Android blocks third-party call answering and restricts `VOICE_CALL` audio capture on non-rooted devices. Most workarounds rely on fragile `AccessibilityService` UI-clicking or route audio through paid cloud VoIP services.

`auto-answer-android` uses Android's official `RoleManager.ROLE_DIALER` and `InCallService` telecom binding to answer calls directly at the OS layer, paired with local speakerphone + microphone `.m4a` recording that works on stock Android 10+ devices.

| Capability | `auto-answer-android` | Accessibility / UI-Click Apps | Root / System Modules |
| :--- | :--- | :--- | :--- |
| **Root required** | No | No | Yes |
| **Answering mechanism** | Native `InCallService` API | Screen scraping / tap simulation | System hooks / framework mods |
| **Android compatibility** | Android 10–14 (`minSdk 29`, `targetSdk 34`) | Varies by OEM lockscreen UI | Depends on ROM / Magisk |
| **Call recording** | Local AAC `.m4a` (Speakerphone + Mic) | Often blocked or silent | Direct `VOICE_CALL` stream |
| **Network / telemetry** | None (`INTERNET` not requested) | Often ad-supported or cloud-backed | None |

---

## Features

- **OS-Level Auto-Answer**: `CallHandlerService` listens to telecom `Call` state events and automatically answers `STATE_RINGING` calls as audio-only (`VideoProfile.STATE_AUDIO_ONLY`) after a 400 ms stabilization delay.
- **Stock-Android Call Recording**: When a call enters `STATE_ACTIVE` and recording is enabled, `CallRecorder` switches `AudioManager` to `MODE_IN_COMMUNICATION`, enables speakerphone, and records `MediaRecorder.AudioSource.MIC` to AAC `.m4a` (128 kbps, 44.1 kHz).
- **Automatic Audio Cleanup**: Restores the previous speakerphone state and `AudioManager.MODE_NORMAL` when the call disconnects, and discards empty partial files if a call drops immediately.
- **Built-In Dialer & Recordings Browser**: `MainActivity` provides an `ACTION_CALL` dialer input (`tel:`) and a `RecyclerView` list of saved recordings with timestamps, file sizes, and one-tap `FileProvider` playback.
- **Independent Background State**: Auto-answer and recording toggles persist in `SharedPreferences` (`auto_answer_prefs`), so `CallHandlerService` handles incoming calls even when the UI is closed.
- **Small, Auditable Codebase**: 5 Kotlin source files (`com.harvest.autoanswer`) using only AndroidX Core/AppCompat/Activity/RecyclerView and Material Components—zero analytics or network permissions.

---

## Quick Start

> **Prerequisites**: Android 10+ device (API 29+), Android SDK 34, JDK 17, and Gradle 8+ (or Android Studio). Note that this repository does not bundle a `gradlew` wrapper script.

1. **Clone and build the debug APK**:
   ```bash
   git clone https://github.com/Osaka-Research/auto-answer-android.git
   cd auto-answer-android
   # Update local.properties if needed so sdk.dir points to your Android SDK
   gradle assembleDebug
   ```

2. **Install onto a connected device**:
   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```

3. **Grant permissions & activate**:
   - Launch **Auto Answer** on your phone.
   - Tap **Grant permissions** and accept the runtime prompts.
   - Tap **Make default dialer** to grant `RoleManager.ROLE_DIALER`.
   - Confirm the status header displays:
     ```text
     ✓ Permissions granted
     ✓ Set as default dialer
     ```
   - Toggle **Auto-answer incoming calls** (and **Record calls** if desired).

---

## How It Works

1. **Role & Permission Setup (`MainActivity.kt`)**: Requests phone, call-log, contacts, microphone, and notification permissions, then launches `RoleManager.createRequestRoleIntent(RoleManager.ROLE_DIALER)` so Android binds the app's `InCallService`.
2. **Telecom Call Lifecycle (`CallHandlerService.kt`)**: Android's telecom stack binds `CallHandlerService` whenever a call rings or connects. On `STATE_RINGING`, it waits 400 ms (preventing race conditions on OEM telecom stacks before the call fully attaches) and calls `call.answer(VideoProfile.STATE_AUDIO_ONLY)`.
3. **Speakerphone Capture (`CallRecorder.kt`)**: On `STATE_ACTIVE`, if recording is enabled, `CallRecorder` routes audio to the speaker and captures `.m4a` audio to external app storage. On `STATE_DISCONNECTED` or `onCallRemoved`, it stops `MediaRecorder` and restores audio routing.
4. **Playback (`RecordingsAdapter.kt`)**: Lists files from `recordings/` sorted newest-first and opens them with `Intent.ACTION_VIEW` (`audio/mp4`) through `androidx.core.content.FileProvider`.

### Project Structure

| File | Responsibility |
| :--- | :--- |
| [`MainActivity.kt`](app/src/main/kotlin/com/harvest/autoanswer/MainActivity.kt) | Permission prompts, default-dialer role request, status checks, toggles, dialer input, recordings list |
| [`CallHandlerService.kt`](app/src/main/kotlin/com/harvest/autoanswer/CallHandlerService.kt) | `InCallService` handling `STATE_RINGING` auto-answer and `STATE_ACTIVE` / `STATE_DISCONNECTED` recording hooks |
| [`CallRecorder.kt`](app/src/main/kotlin/com/harvest/autoanswer/CallRecorder.kt) | Speakerphone routing (`AudioManager`) and AAC `.m4a` `MediaRecorder` lifecycle |
| [`Prefs.kt`](app/src/main/kotlin/com/harvest/autoanswer/Prefs.kt) | `SharedPreferences` wrapper (`auto_answer_prefs`) shared between `MainActivity` and `CallHandlerService` |
| [`RecordingsAdapter.kt`](app/src/main/kotlin/com/harvest/autoanswer/RecordingsAdapter.kt) | `RecyclerView.Adapter` displaying `.m4a` recordings and launching `FileProvider` playback |
| [`AndroidManifest.xml`](app/src/main/AndroidManifest.xml) | Telecom `BIND_INCALL_SERVICE`, `ACTION_DIAL` filters, `FileProvider`, and runtime permissions |

---

## Configuration & Specs

| Setting / Component | Value / Default | Details |
| :--- | :--- | :--- |
| **Application ID** | `com.harvest.autoanswer` | Defined in `app/build.gradle.kts` (`versionName "1.0.0"`) |
| **SDK Targets** | `minSdk 29` / `compileSdk 34` / `targetSdk 34` | `RoleManager.ROLE_DIALER` requires Android 10 (API 29+) |
| **Auto-answer delay** | `400 ms` | Hardcoded telecom attach delay in `CallHandlerService.kt` |
| **Preferences file** | `auto_answer_prefs` (`MODE_PRIVATE`) | Keys: `auto_answer_enabled` (`false`), `record_enabled` (`false`) |
| **Recording format** | MPEG-4 / AAC (`128 kbps`, `44.1 kHz`) | Recorded via `MediaRecorder.AudioSource.MIC` |
| **Recording output path** | `<getExternalFilesDir>/recordings/call_yyyy-MM-dd_HH-mm-ss.m4a` | Exposed internally via `${applicationId}.fileprovider` |
| **Build toolchain** | AGP `8.7.3`, Kotlin `1.9.24`, Java `17` | Set `sdk.dir` in `local.properties` before building |

---

## Limitations

- **Default dialer required**: Android does not bind `InCallService` unless the user sets the app as the device's default Phone/Dialer app (`ROLE_DIALER`).
- **Speakerphone-based recording**: Because third-party non-rooted apps cannot access `MediaRecorder.AudioSource.VOICE_CALL` on modern Android, `CallRecorder` forces the speakerphone on and records from the device microphone. Audio quality depends on speaker volume and ambient noise.
- **Instant disconnects**: If a call hangs up before `MediaRecorder` captures any audio frames, `stop()` throws and the empty partial file is deleted automatically.

---

## Contributing

Issues and pull requests are welcome—especially for configurable auto-answer delays, caller allowlist/blocklist filtering, and Gradle wrapper setup.

If this saved you time, consider starring the repo so others can find it.
