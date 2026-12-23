<div align="center">

<img src="app/src/main/assets/icons/bouncesplash.png" alt="Bounce Classic Logo" width="96" />

# Bounce Classic

**Native Android (Java) port of the legendary Nokia J2ME game *Bounce*.**

Rebuilt with pure Java and Android `Canvas` — zero third-party dependencies, crisp pixel-perfect scaling, full physical keypad support, original binary level parsing, and R8 minification down to **~96 KB**.

[App Details](#-app-details) · [Features](#-features) · [Controls](#-controls) · [Cheat Codes](#-cheat-codes) · [Build](#-building-from-source) · [Credits](#-credits)

![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=flat&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/language-Java-007396?style=flat&logo=openjdk&logoColor=white)
![Min SDK](https://img.shields.io/badge/min%20SDK-API%2019%20(KitKat)-8DB600?style=flat)
![Target SDK](https://img.shields.io/badge/target%20SDK-API%2034-0078D7?style=flat)
![Version](https://img.shields.io/badge/version-v1.1-orange?style=flat)
![APK Size](https://img.shields.io/badge/APK%20size-~96%20KB-blue?style=flat)
![R8](https://img.shields.io/badge/R8-minified-purple?style=flat)

<br />

<!-- Opsional: Hapus komentar di bawah setelah kamu upload screenshot ke folder docs/ atau screenshots/ -->
<!-- <img src="screenshots/banner.png" alt="Bounce Classic Gameplay Preview" width="720" /> -->

</div>

---

## 📱 App Details

| Field | Value |
| :--- | :--- |
| **App Name** | Bounce Classic |
| **Package / Application ID** | `com.android.bounce` |
| **Original J2ME ID** | `com.nokia.mid.appl.boun` |
| **Version Name** | `1.1` (`versionCode: 11`) |
| **Minimum Android** | Android 4.4 KitKat (`API 19`) — via `legacy-kitkat` branch |
| **Target SDK** | `API 34` |
| **APK Size** | `~96 KB` (R8 Minify + Shrink Resources) |
| **Dependencies** | None (Pure Java & Android `SurfaceView` / `Canvas`) |

---

## ✨ Features

- **100% Authentic Physics & Original Levels** — Preserves the original collision matrices (normal ball, big ball, diagonal slopes, rubber walls, static & moving thorns) and directly parses original binary level files (`J2MElvl.001` – `J2MElvl.011`).
- **Crisp Pixel-Art Rendering** — Renders onto a `128×128` virtual canvas with nearest-neighbor scaling (`FilterBitmap = false`) so retro graphics stay razor-sharp on any display.
- **3 Control Modes (Touch & Physical Hardware)** — Switch seamlessly between *Simple (3 Buttons)*, *Numeric Keypad (12-key)*, and *Physical Keypad / Keyboard* mode (hides touch overlays and auto-centers the canvas).
- **Full D-Pad Menu Navigation** — Navigate the Main Menu, Level Select grid, Settings, and Pause screens using physical directional keys and `Enter` / `D-Pad Center` with visual focus highlights.
- **Legacy-to-Modern Compatibility** — Runs from **Android 4.4 KitKat (API 19)** with legacy `SoundPool` audio fallback up to modern Android devices, with automatic Portrait/Landscape rotation and Display Cutout (notch) safe area.
- **Classic Audio & Auto-Save** — Low-latency `.ogg` sound effects (`pop`, `pickup`, `up`) via `SoundPool`, plus persistent High Score, unlocked levels, and settings via `SharedPreferences`.

---

## ⌨️ Controls

Play with touch controls or plug in a hardware keyboard / use a keypad-equipped Android phone (e.g., Smartfren Andromax Prime).

| Action | Physical Keypad / Keyboard Mapping |
| :--- | :--- |
| **Move Left** | `D-Pad Left`, Keypad `4`, or `A` |
| **Move Right** | `D-Pad Right`, Keypad `6`, or `D` |
| **Jump** | `D-Pad Up`, `D-Pad Center`, Keypad `2`, Keypad `5`, `W`, or `Space` |
| **Menu Navigation** | `D-Pad Up / Down / Left / Right` or Keypad `2 / 8` |
| **Select / Confirm** | `Enter`, `D-Pad Center`, Keypad `5`, or `Space` |
| **Pause / Back** | `Back Button` or `Escape` |

---

## 🕹️ Cheat Codes

During gameplay, type these classic sequences using either the on-screen **Numeric Keypad** or your **Physical Keypad / Keyboard**:

| Sequence | Effect |
| :--- | :--- |
| **`787898`** | **God Mode** — Invincibility against static thorns and moving enemies. |
| **`787899`** | **Developer Cheat Mode** — Unlocks the shortcut keys below: |
| ↳ **`1`** | Warp to the **Previous Level** |
| ↳ **`3`** | Warp to the **Next Level** |
| ↳ **`#`** | Activate **Gravity Power-Up** (inverted gravity / fly) |

---

## 📂 Project Structure

Refactored from the obfuscated J2ME classes (`b.java`, `d.java`, `e.java`, `f.java`) into a clean Android structure:

```text
app/src/main/
 ├── assets/
 │    ├── icons/                # Original sprite sheet (objects_nm.png) & splash screens
 │    ├── levels/               # Original binary level data (J2MElvl.001 - J2MElvl.011)
 │    └── sounds/               # Game sound effects (.ogg)
 │
 └── java/com/android/bounce/
      ├── MainActivity.java     # Lifecycle, Immersive Fullscreen, & hardware KeyEvent routing
      ├── GameView.java         # SurfaceView, Game Loop (~25 FPS), 3D Bevel UI, & Input
      ├── core/
      │    ├── Ball.java        # Physics, gravity, buoyancy, & collision matrices (ex-f.java)
      │    ├── LevelLoader.java # J2ME binary level format parser
      │    ├── LevelData.java   # Tile matrix & moving thorn coordinates
      │    ├── TileIDs.java     # World tile ID constants
      │    ├── HoopLookup.java  # Hoop/ring sprite lookup tables (ex-d.java)
      │    ├── SoundManager.java# SoundPool wrapper (API 19+ & API 21+ compatible)
      │    └── Vec2S.java       # 2D short coordinate vector
      └── graphics/
           ├── GameRenderer.java# Tile map renderer, exit door animation, & HUD (ex-b.java)
           └── SpriteSheet.java # Bitmap slicing, rotation (90/180/270°), & flipping
```

---

## 🌿 Branches

| Branch | Description |
| :--- | :--- |
| **`main`** | Standard build configured for local JStudio builds (`minSdk 21` / Android 5.0+) |
| **`legacy-kitkat`** | Extended compatibility branch (`minSdk 19` / Android 4.4 KitKat) with legacy `SoundPool` fallback |

---

## 🛠️ Building from Source

```bash
# Clone the KitKat-compatible branch (or omit -b legacy-kitkat for main)
git clone -b legacy-kitkat [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
cd YOUR_REPO_NAME

# Build debug APK (R8-optimized)
bash gradlew assembleDebug
```

The compiled APK will be generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

---

## 🙏 Credits

- **[rndtrash/nokia-bounce-decomp](https://github.com/rndtrash/nokia-bounce-decomp)** — Decompiled J2ME (`MIDP 1.0 / Nokia UI API`) source code and assets used as the primary reference for this native Android rewrite.
- **Nokia Corporation** — Original creator and copyright holder of **Bounce**.

---

<div align="center">
  <sub>Created for educational purposes, game preservation, and studying J2ME-to-Android porting.<br />All original sprites, level designs, and the <b>Bounce</b> trademark belong to Nokia Corporation.</sub>
</div>
