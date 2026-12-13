# Feature guide

### Customize the clock and layout
Open **General → Clock & date → Stack hours and minutes** for a two-line, colon-free clock. Optional seconds and AM/PM appear below minutes. Configure the weekday/date/clock fonts using Cinnamon's font chooser. Narrow layouts stack rather than automatically shrinking chosen fonts or the weather sprite.

### Choose animated background and sprite appearance
Under **Pixel animation → Bayer-dithered background**, choose Aurora, Ocean tide, Rose plasma or Off. Strength, cell size and motion speed are independent of the 16×16 condition sprite; zero speed keeps a static pattern. Weather illustrations are generated locally; forecast cards are static. The timer stops when the background is hidden, disabled or frozen.

### Understand weather data
Current weather and forecast come from Open-Meteo. Set coordinates intentionally; they are sent to the provider over HTTPS. The desklet displays humidity, pressure, wind, feels-like and a five-day forecast. Coordinate settings are stored locally and not rendered on the dashboard. Review Open-Meteo's terms for commercial use.

## Detailed references

- [README](https://github.com/myrqyry/pixel-weather-desklet/blob/1889eaa1f4464bb837476013334b285b2f8af5f1/README.md)

---

Documented against [public source 1889eaa](https://github.com/myrqyry/pixel-weather-desklet/tree/1889eaa1f4464bb837476013334b285b2f8af5f1) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/pixel-weather-desklet/blob/main/README.md).
