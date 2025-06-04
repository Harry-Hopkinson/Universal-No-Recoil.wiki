# ⚙️ Configuration Guide

All settings are stored in `Config.toml`. It is generated automatically on first launch.

---

## 📁 Config File Location

- Linux: `~/.config/recoil-tool/Config.toml`
- Windows: `%APPDATA%\\recoil-tool\\Config.toml`

---

## 🧩 Example Config

    [RecoilPresets]
    Mode = 1         # 0 = Low, 1 = Medium, 2 = High, 3 = Ultra
    Enabled = true

    # Vertical recoil values for each mode
    LowSensVertical = 2
    MediumSensVertical = 3
    HighSensVertical = 4
    UltraSensVertical = 5

    # Horizontal recoil values (optional)
    LowSensHorizontal = 0
    MediumSensHorizontal = 2
    HighSensHorizontal = 3
    UltraSensHorizontal = 4

    # Toggle recoil key (e.g. 20 = CAPS LOCK)
    ToggleKey = 20

    [UI]
    DarkTheme = true

---

## 🔁 Switching Modes

Change `Mode` in the config to:

- `0` = Low
- `1` = Medium
- `2` = High
- `3` = Ultra

---

## 💡 Tips

- Set `Enabled = false` to disable recoil entirely.
- Horizontal recoil is optional; leave at `0` to disable it.
- Jitter is added only if horizontal recoil is active.
