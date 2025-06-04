# 🛠️ Features

The Recoil Compensation Tool offers powerful yet simple features to make recoil handling feel more natural and effective.

---

## 🎚️ Recoil Modes

The tool supports four sensitivity presets:

- **Low**  
- **Medium**  
- **High**  
- **Ultra**  

Each mode can have separate vertical and horizontal recoil values set in `Config.toml`.

---

## ↕️ Vertical Recoil

Simulates mouse movement downwards per frame. Each mode has its own `Vertical` sensitivity setting.

Example:

    LowSensVertical = 2
    HighSensVertical = 5

---

## ↔️ Horizontal Recoil

Simulates side-to-side compensation for more advanced spray patterns.

Example:

    MediumSensHorizontal = 3

Horizontal recoil alternates left and right per tick to avoid robotic-looking movements.

---

## 🎲 Random Jitter

Small random offsets are added to both axes to improve realism.  
Jitter is **only applied if horizontal recoil is non-zero**.

---

## 🖱️ Toggle Key

Choose a key (e.g., CAPS LOCK = 20) to toggle recoil on or off.

    ToggleKey = 20

---

## 🌑 Dark Theme

Enable dark mode for the UI:

    [UI]
    DarkTheme = true
