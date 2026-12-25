# Big Time Butter Baron (Unity WebGL Remake)

A 3D grid-based puzzle game built with **Unity** and **C#**, inspired by the classic Flash title *Big Time Butter Baron*. Developed, localized, and published as a commercial WebGL release on **Yandex Games**.

📺 **[Watch Gameplay Video]([https://vkvideo.ru](https://vkvideo.ru/video374926248_456239164?pl=374926248_13))**

---

## 📸 Screenshots

| Russian Version | Chinese Localization |
| :---: | :---: |
| ![Russian Gameplay](RussianScreen1.png) | ![Chinese Gameplay](ChineseScreen1.png) |

---

## 🎮 Gameplay Overview

You work at a butter factory where efficiency means profit:
* **Grid Placement:** Drag, rotate, and fit polyomino-style colored butter blocks onto a `9×9` factory floor.
* **Line Clearing & Progression:** Fill complete horizontal rows or vertical columns to score points and advance through levels.
* **Obstacles & Special Mechanics:**
  * **Blocker Tiles:** Multi-layered obstacles appear on empty tiles at the end of levels and require multiple line clears to unlock.
  * **Transparent Eraser Shapes:** Special semi-transparent pieces clear occupied or blocked cells upon placement.
  * **Discard Bin:** Allows players to skip an unwanted piece (available once per level for free, and repeatable via Rewarded Video ads).
* **Deadlock Detection:** Automatically checks if the current or upcoming shape can fit anywhere on the board (both before and after level clearing) to trigger level transitions or Game Over states.

---

## 🛠 Tech Stack & Integrations

* **Engine & Language:** Unity (WebGL), C#
* **Platform SDK:** Yandex Games SDK (`PluginYG`) — cloud/local progress saving, Rewarded Video ads, device detection (Desktop/Mobile UI adaptation), and language detection.
* **Analytics:** Yandex.Metrica — custom event tracking for player retention and session duration (`level5`, `four` min playtime, `lose`).
* **Localization:** RU / EN / ZH (Custom graphic-based localization pipeline for Simplified Chinese).

---

## 🏗 Project Architecture

The codebase separates board state, piece manipulation, UI, and persistence into modular components:

* **`GameData.cs`** — Core game loop controller managing state transitions, shape queue spawning, line completion checks, level-clearing animations, ad rewards, and save/load serialization.
* **`GridManager.cs`** — Manages the `9×9` `Cell` matrix, provides row/column queries, and tracks empty board spaces.
* **`Cell.cs`** — Represents individual board tiles (`Empty`, `Butter`, `Blocker`), handles visual hover highlights, blocker durability levels, and level-end cleaner triggers.
* **`Shape.cs`** — Handles 3D piece movement via raycasting onto a mathematical plane, 90-degree rotations, placement validation, bin trigger interactions, and board-wide deadlock checks (`CanBePlacedAnywhere` / `CanBePlacedAfterClear`).
* **`QueueManager.cs` & `UI.cs`** — Synchronizes the upcoming 4-piece UI preview queue, score/record formatting, and level notifications.
* **`ChineseLocalization.cs`** — Custom localization handler built to bypass WebGL font glyph limitations and SDK restrictions when serving Simplified Chinese to players from China and Singapore.

---

## 💡 Key Technical Highlights

* **Custom Chinese Localization (`ChineseLocalization.cs`):** Traffic analytics revealed significant player acquisition from China and Singapore. Because the default WebGL font and SDK lacked Chinese character support, a sprite-replacement system was engineered to swap standard `Text` components with pre-rendered Chinese UI graphics at runtime while destroying unused assets on other locales to save WebGL memory.
* **Full State Persistence:** Saves and restores the exact board state (tile colors, blocker durability levels), current score, high score, active shape, transparent modifiers, and queue order across sessions.
* **Cross-Platform WebGL Controls:** Supports keyboard rotation (`Left/Right Arrow`) on desktop and dedicated on-screen UI controls on mobile browsers.

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open the project folder via **Unity Hub**.
3. Switch the build target to **WebGL** (`File -> Build Settings -> WebGL`) to ensure `PluginYG` and platform-specific compilation symbols work properly.
4. Open the main game scene and press **Play**.
