# Release Changelog

Each release keeps the stock kernel and player binary unchanged. See [README.md](README.md) for highlights, install steps, and disclaimer.

## V261226

Initial release for **Shanling M5 Ultra 10th Anniversary** (`m5u10-V261226.zip`, stock `V1.43`) and **Shanling M5 Ultra** (`m5u-V261226.zip`, stock `V3.15`).

Music:
- Volume taper and IEM attenuation: smooth `1.0 dB` low-range steps, `-12 / -18 dB` bit-perfect DAC attenuation, and live status-bar dB readout (Stock default).
- Real-time spectrum analyzer: calm track-max FFT on Now Playing to verify real vs transcoded lossless audio (`1 Hz` default, `0 fps` idle).
- Line-Out unplug safety: auto-resets Line-Out to headphone mode and clamps volume `<= 15` on unplug (On default).
- Fixed-step in-track seeking: `5–30 s` seek buttons on Now Playing and Prev/Next long-press, preserving pause state (Off default).
- Now Playing track-folder jump: opens the playing track's folder directly without stopping playback.

System:
- Battery charge limiter: caps USB charging at `80 / 85 / 90%` with status-bar `pct / cap` readout and Deep Standby voltage cap (Off default).
- SFTP Sync: Wi-Fi folder sync to TF card using a one-time 6-digit PIN on port `2223` (Off default).
- Power-button Standby menu: adds **Standby** alongside Cancel and Shutdown on Power long-press.
- Auto-standby timer: adds `1 / 2 / 3 min` options alongside stock `5 min` deep standby.
- Stock OTA update guard: blocks accidental official OTA overwrites or downloads to `/z/ota.bin` without flashing (Block default).
- Unrestricted Wi-Fi File Transfer: lifts upload extension and listing filters on stock `:8888` web transfer.

UI:
- Grouped Z menu and version label: pins `Z` (`Music`, `System`, `UI`) at the top of System Setting and shows `Z V261226` in About.
- In-folder sort: toggles alphabetical vs newest-modified order in place inside folders (Name default).
- Long filenames: stops list scrolling with static `Show beginning` (default) or `Show end` modes.
- Night brightness and warm display tint: lowers backlight below stock's floor (`Low` / `Ultra-low`) and adds optional warm tints (Off default).
- Easy edge swipe: widens top/bottom swipe zones from `50 px` to `140 px` in 0° and 180° rotation (On default).
- Home Reset guard: blocks accidental Home layout resets in the quick-config drawer.
- Boot cover: built-in Z boot cover plus custom JPG/PNG/BMP picker from `/z/cover/` on TF card.

| M5 Ultra 10th low-gain curve | M5 Ultra low-gain curve |
| :---: | :---: |
| <img src="screenshots/volume_taper_curve_m5u10.png" alt="M5 Ultra 10th low-gain volume taper curves" width="360"> | <img src="screenshots/volume_taper_curve_m5u.png" alt="M5 Ultra low-gain volume taper curves" width="360"> |

| Lossless spectrum analyzer | Default Z boot cover |
| :---: | :---: |
| <img src="screenshots/playing_vis_full.png" alt="Track-max FFT lossless spectrum analyzer" width="220"> | <img src="screenshots/boot_logo.png" alt="Default Z boot cover" width="220"> |
