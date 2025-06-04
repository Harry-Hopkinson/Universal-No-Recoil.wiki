# 🛠️ Features

The Recoil Compensation Tool offers powerful yet simple features to make recoil handling feel more natural and effective.

---

## ⚙️ Config Example
```toml
[RecoilPresets]
# 0 = LOW, 1 = MEDIUM, 2 = HIGH, 3 = ULTRA
Mode = 1
Enabled = true

# Vertical recoil amounts for each preset
LowSensVertical = 2
MediumSensVertical = 3
HighSensVertical = 4
UltraSensVertical = 5

# Horizontal recoil amounts for each preset
LowSensHorizontal = 0
MediumSensHorizontal = 0
HighSensHorizontal = 0
UltraSensHorizontal = 0

# Toggle Key (e.g. 20 = CAPS LOCK)
ToggleKey = 20

# Dark Theme
[UI]
DarkTheme = true
```

## Recoil Modes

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
```toml
LowSensVertical = 2
HighSensVertical = 5
```
---

## ↔️ Horizontal Recoil

Simulates side-to-side compensation for more advanced spray patterns.

Example:
```toml
MediumSensHorizontal = 3
```

Horizontal recoil alternates left and right per tick to avoid robotic-looking movements.

---

## 🎲 Random Jitter

Small random offsets are added to both axes to improve realism.  
Jitter is **only applied if horizontal recoil is non-zero**.

---

## 🖱️ Toggle Key

Choose a key (e.g., CAPS LOCK = 20) to toggle recoil on or off.
```toml
ToggleKey = 20
```
---

## 🌑 Dark Theme

Enable dark mode for the UI:
```toml
[UI]
DarkTheme = true
```