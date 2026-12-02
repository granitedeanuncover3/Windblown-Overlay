# Windblown-Overlay

**Author:** granitedeanuncover3
**Domain:** gaming-overlay-utility

---

## Overview

Windblown-Overlay is a lightweight, highly customizable overlay designed for gamers. It shows real‑time statistics, timers, and notifications directly on the game screen while keeping the performance impact to an absolute minimum.

---

## Features

- **Real‑time stats** – FPS, ping, CPU/GPU usage, and custom counters.
- **Timers & alerts** – countdowns, stopwatches, and event notifications.
- **Full customization** – choose fonts, colors, positions, and transparency.
- **Low overhead** – built with performance‑first principles to avoid frame drops.
- **Cross‑game compatibility** – works with DirectX and OpenGL applications.
- **Open source** – contributions and forks are welcome.

---

## Installation

1. Download the latest release from the setup page:

 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.
3. Run `WindblownOverlay.exe`.

---

## Quick Start

```bash
# Navigate to the folder
cd path/to/Windblown-Overlay

# Launch the program
./WindblownOverlay.exe
```

- The overlay will appear on the screen.
- Open the **Settings** window (press **F10**) to adjust appearance and select which metrics to display.

---

### Example `config.json`

```json
{
 "position": "top-right",
 "opacity": 0.75,
 "font": {
    "name": "Consolas",
    "size": 14,
    "color": "#00FF00"
 },
 "metrics": [
    "fps",
    "ping",
    "cpu_usage",
    "gpu_usage"
 ],
 "timers": [
    {
      "label": "Match Countdown",
      "duration_seconds": 300,
      "alert_sound": true
    }
 ]
}
```

Edit the file manually or use the in‑app **Settings** UI to make changes.

---

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome-feature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the improvement.

Please follow the existing code style and include tests for new functionality.

---

## License

Windblown-Overlay is released under the **MIT License**. See the `LICENSE` file for details.

---

## Support

If you encounter any issues or have suggestions, please open an **Issue** on GitHub.

---

### Get Started

<a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Get%20Started-Now-green?style=for-the-badge" alt="Get Started"></a>

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```