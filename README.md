<div align="center">

# 🟣 Sheru — Offline Floating Virtual Pet

**Your lightweight, 100% offline desktop-style companion for Android.**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Language](https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![UI](https://img.shields.io/badge/UI-Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io/)
[![Privacy](https://img.shields.io/badge/Internet-Zero%20Access-00C853?style=for-the-badge)](#privacy--permissions)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

*Float, bounce, play mini-games, and interact on top of any app — with zero internet access and local-only memory.*

</div>

---

## ✨ Overview

**Sheru** is a native Android floating virtual pet designed to bring personality to your screen without draining battery or compromising privacy. Built with **Kotlin** and **Material Design 3**, Sheru runs smoothly as a system overlay, reacts to touch and screen-edge physics, speaks through customizable speech bubbles, plays crisp offline sound effects, and includes a built-in **Mini-Games Hub**.

---

## 🚀 Features

### 🫧 Interactive Floating Overlay
- **Physics-Based Bouncing:** Drag, toss, and bounce Sheru off screen edges with configurable bounce intensity (**Low**, **Medium**, **High**).
- **Colour-Matched Trail Effect:** Smooth motion trails that dynamically match Sheru's active theme colour.
- **Quick Radial Menu:** Tap to trigger instant actions — **Dance**, **Sparkle**, **Treat**, **Nap**, **Settings**, or **Hide**.
- **Persistent Notification Controls:** Quickly **Hide**, **Restore**, or **Stop** Sheru directly from the notification shade.

### 🎨 Deep Customization
- **Themes & Sizing:** Switch between **Purple**, **Blue**, and **Pink** character styles and **Small**, **Medium**, or **Large** sizes.
- **Custom Pet Name:** Rename Sheru anytime with local persistence.
- **Speech Bubbles:** Control **Message Frequency** (*Quiet*, *Normal*, *Chatty*) and **Speech Bubble Duration** (*2.5s*, *3.8s*, *5.5s*).
- **Toggleable Animations & Audio:** Independently enable or disable floating/blinking animations and sound effects.

### 🔊 Offline Sound Engine
- **10 Bundled `.wav` Sound Effects:** Includes cartoon bounces (`boing`, `bounce`), playful reactions (`chirp`, `squeak`, `pop`, `sparkle`, `happy`, `eat`), and voice chirps.
- **Smart Playback Guard:** Enforces non-overlapping audio playback, cooldown timers, and subtle pitch jitter for natural-sounding feedback.

### 🎮 Mini-Games Hub
- Built-in offline mini-games accessible directly from the app for quick, distraction-free breaks.

### 🧠 Local Memory Only
- Saves total taps, mood state, custom name, preferred size, and last screen position locally on your device.
- Includes a one-tap **Reset Memory** option to restore defaults.

---

## 📸 Screenshots

> *Add your app screenshots inside a `docs/screenshots/` folder and update the filenames below.*

| Home & Overlay | Radial Menu | Settings | Mini-Games Hub |
| :---: | :---: | :---: | :---: |
| ![Overlay](docs/screenshots/overlay.png) | ![Menu](docs/screenshots/menu.png) | ![Settings](docs/screenshots/settings.png) | ![Games](docs/screenshots/games.png) |

---

## 🛠️ Tech Stack

- **Language:** Kotlin
- **UI Framework:** Android XML Views + Material Components (`1.12.0`)
- **Architecture:** Foreground Service (`FloatingPetService`) + `WindowManager` System Overlay (`OverlayController`)
- **Concurrency:** Kotlin Coroutines
- **Audio:** Offline `.wav` resources (`res/raw/`) with non-overlapping playback & cooldown management
- **Storage:** Local offline persistence (Zero cloud/network dependencies)

---

## 🔒 Privacy & Permissions

Sheru is built **100% offline** with **zero internet permissions**, no analytics, and no trackers.

| Permission | Why It's Needed |
| :--- | :--- |
| **Display over other apps** (`SYSTEM_ALERT_WINDOW`) | Allows Sheru to float, bounce, and react on top of other apps. |
| **Notifications** (`POST_NOTIFICATIONS`) | Displays persistent Hide / Show / Stop controls while Sheru is active in the background. |

---

## 📥 Installation

### Option 1: Download APK (Recommended)
1. Go to the [**Releases**](https://github.com/vk9625593872-star/sheru-floating-pet/releases) page.
2. Download the latest `Sheru-v1.0.0.apk`.
3. Install the APK on your Android device (allow *Install from unknown sources* if prompted).
4. Grant the **Display over other apps** permission and tap **Start Floating**.

### Option 2: Build from Source
```bash
# 1. Clone the repository
git clone [https://github.com/vk9625593872-star/sheru-floating-pet.git](https://github.com/vk9625593872-star/sheru-floating-pet.git)
cd sheru-floating-pet

# 2. Build the debug APK
./gradlew assembleDebug

# 3. Output APK location
# app/build/outputs/apk/debug/app-debug.apk
