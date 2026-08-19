# 🏛️ NIRA (നിര) - Royal Kerala Heritage Edition

> **A traditional 3-stone strategy board game from Kerala, modernized as an Installable Offline PWA with Realtime Multiplayer & Heuristic AI.**

[![PWA](https://img.shields.io/badge/PWA-100%25_Offline_Ready-success?style=for-the-badge&logo=pwa)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
[![Firebase](https://img.shields.io/badge/Firebase-Realtime_Multiplayer-FFCA28?style=for-the-badge&logo=firebase)](https://firebase.google.com/)
[![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural_Carnatic-blueviolet?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 📖 About the Game

**Nira (നിര)** is a classic strategy game historically played across the verandas (*thinnas*) of traditional Kerala households using scarlet seeds (*Manjadikuru*) and river stones (*Karinkallu*). Comparable to *Three Men's Morris*, this project revives the indigenous pastime with an elegant digital aesthetic, responsive gameplay, procedural traditional music, and intelligent minimax AI.

---

## ✨ Key Features

- 📱 **100% Offline & PWA Ready:** Service Worker caching allows instant loading without an internet connection. Can be installed directly to home screen on iOS, Android, and Desktop.
- 🤖 **Adaptive Heuristic Minimax AI:**
  - 🌱 **Novice (കുട്ടി):** Casual, randomized heuristic moves.
  - ⚖️ **Tactician (കാരണവർ):** Smart blocking and center node prioritization.
  - 👑 **Grandmaster (മാന്ത്രികൻ):** Full alpha-beta minimax lookahead.
- 🎨 **4 Heritage Visual Themes:**
  - 🪵 *Nilambur Teak & Brass*
  - 🎨 *Temple Kalamezhuthu Mural*
  - 🪨 *Granite & Quartz Shrine*
  - 🪞 *Aranmula Royal Brass*
- 🪕 **Zero-Asset Procedural Audio:** Uses Web Audio API oscillators to dynamically synthesize real-time Chenda bass taps, ceramic clicks, temple bells, and meditative Tanpura drone harmonics (*Raga Mohanam*).
- 🌐 **Live Multiplayer & Taunts:** Realtime room synchronization with live in-game Malayalam reaction taunts via Firebase.
- 🏆 **Tournament Series:** Best-of-3 and Best-of-5 tournament options with persistent career win/loss telemetry via LocalStorage.

---

## 🕹️ Game Rules

1. **Placement Phase:** Players take turns placing their 3 tokens onto empty node intersections on the $3 \times 3$ grid.
2. **Movement Phase:** Once all 6 stones are placed, players move one stone per turn along the lines to an adjacent empty spot.
3. **Victory:** The first player to align 3 stones in a continuous straight line (horizontal, vertical, or diagonal) wins the round.

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML5, JavaScript (ES6 Modules), Tailwind CSS
- **Audio Engine:** Web Audio API (Procedural Synthesizer)
- **Database & Sync:** Firebase Realtime Database
- **Offline Architecture:** Service Worker API, Cache Storage, Web App Manifest
- **Fonts:** Cinzel, Manjari, Plus Jakarta Sans

---

## 🚀 Installation & Local Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/nira-board-game.git](https://github.com/your-username/nira-board-game.git)
   cd nira-board-game
