# 2D Ninja Fighter Game ⚔️

An action-packed 2D platformer and combat game built with **Godot Engine (GDScript)** featuring **4 escalating levels**, unique level challenges, coin collection, score tracking, and a 3-lives-per-level system.

---

## 🎮 Features
- **4 Progressive Levels:** Every stage introduces tougher enemies, faster speeds, higher enemy HP, and new environmental struggles.
- **Lives System:** Players start each level with **3 lives**. Losing all 3 restarts the current level.
- **Coins & Scoring:** Collect coins and defeat enemies to boost your score (**1 Coin = 100 Points**).
- **Responsive Combat & Movement:** Run, jump, double-jump, and perform melee attacks with smooth knockback/invincibility frames.

---

## 🗺️ Level Breakdown

| Level | Stage Name | Challenges / Struggles | Enemy Speed | Enemy HP | Lives |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **1** | Forest Outskirts | Basic patrol enemies and introductory jumps | 90 | 1 | 3 |
| **2** | Bamboo Bridge | Faster enemies and moving platforms/traps | 130 | 2 | 3 |
| **3** | Shadow Courtyard | Stronger enemies, spikes, and tight platforming | 170 | 3 | 3 |
| **4** | Shogun Citadel | High-speed enemies, dense traps, and final boss | 210 | 5 | 3 |

---

## 🕹️ Controls

| Action | Key |
| :--- | :--- |
| Move Left / Right | `Left` / `Right` Arrow Keys (or `A` / `D`) |
| Jump / Double Jump | `Space` / `Enter` (`ui_accept`) |
| Attack | `Z` / `J` / `Left Click` (configured as `attack` in Input Map) |

---

## 🛠️ Built With
- **Engine:** Godot Engine 4
- **Language:** GDScript
- **Architecture:** Autoload singleton (`GameManager.gd`) for global state, level progression, lives, coins, and scoring.

---

## 🚀 How to Run Locally
1. Clone or download this repository:
   ```bash
   git clone [https://github.com/omprakash0606/2D-NINJA-FIGHTER-GAME.git](https://github.com/omprakash0606/2D-NINJA-FIGHTER-GAME.git)
