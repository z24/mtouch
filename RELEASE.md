# Release Changelog

Each release leaves Shanling's stock audio engine and bit-perfect sound unchanged. See [README.md](README.md) for highlights, install steps, and disclaimer.

## V270101

New features:
- System-wide 64-bit Equalizer (MSEB & PEQ): 10 MSEB sliders or up to 12-band AutoEQ / Squiglink `.txt` profiles in `/z/eq/` with a live `20 Hz – 20 kHz` frequency curve across local files, Tidal, DLNA, AirPlay, and Bluetooth RX (Off default; native DSD stays bit-perfect).
- Cooler playback, longer battery & faster boot: skips wasted MQA decoding on regular FLAC/WAV tracks, cuts idle battery drain when the screen is off, boots ~2 seconds faster, and prioritizes music playback from your TF card.
- Battery-friendly charging care: adds gentle `500 mA` / `1.0 A` cool charging and a `500 mA` USB port limit alongside the `80 / 85 / 90%` charge cap (Stock default).
- 6.5× faster Wi-Fi folder sync (SFTP): lifts real-world upload speed from ~`0.6 MB/s` to ~`3.9 MB/s` (`57 MB` in ~`14 s`).
- dB-based Max & Default Volume: sets volume limits in hardware DAC dB matching the status bar, keeping loudness steady when switching volume curves.
- Top pull-down Z shortcut: replaces the bottom-right quick tile with a direct Z button (System Setting stays one Back tap away).
- Power-button Restart: adds Restart alongside Cancel, Standby, and Shutdown on Power long-press, remembering your playback position.
- Smoother list scrolling: stops fast swipes from jumping straight to the bottom of long folders while keeping slow scrolling 1:1.

Fixes:
- Fixed the `80%` charge cap being exceeded during auto-shutdown or when powered off.
- Fixed music starting muted after a cold boot until you turn the volume wheel.
- Fixed Tidal needing a reboot after Deep Standby (now reconnects and keeps your login active).
- Fixed volume-knob lag after idle and the grayed-out System Setting shortcut when returning from Now Playing.

<div align="center">

| Equalizer — MSEB | Equalizer — PEQ |
| :---: | :---: |
| <img src="screenshots/eq_mseb.png" alt="MSEB equalizer with live frequency curve" width="220"> | <img src="screenshots/eq_peq.png" alt="PEQ loader with live frequency curve" width="220"> |

</div>

## V261226

Initial release for **Shanling M5 Ultra 10th Anniversary** and **Shanling M5 Ultra**.

Music:
- Volume curve & IEM attenuation: smooth `1 dB` low-volume steps, `-12 / -18 dB` bit-perfect DAC attenuation, and live dB readout in the status bar (Stock default).
- Real-time lossless spectrum analyzer: spots real lossless vs transcoded files on Now Playing with minimal battery use (`1 Hz` default, pauses when idle).
- Line-Out unplug safety: automatically switches back from Line-Out to headphone mode and lowers volume to `<= 15` on unplug (On default).
- Fixed-step track seeking: `5–30 s` seek buttons on Now Playing and Prev/Next long-press, keeping pause state intact (Off default).
- Now Playing folder jump: opens the current song's folder directly without stopping playback.

System:
- Battery charge limiter: caps USB charging at `80 / 85 / 90%` with status-bar `level / cap` readout (Off default).
- Wi-Fi folder sync (SFTP): sync music folders directly to your TF card over Wi-Fi using a one-time 6-digit PIN (Off default).
- Power-button Standby menu: adds Standby alongside Cancel and Shutdown on Power long-press.
- Faster auto-standby: adds `1 / 2 / 3 min` timers alongside stock `5 min` deep standby.
- Stock update guard: blocks accidental official OTA overwrites, or saves the file to `/z/ota.bin` without flashing (Block default).
- Unrestricted Wi-Fi File Transfer: removes file-type and folder restrictions in stock web transfer.

UI:
- Grouped Z menu: adds a clean `Z` (`Music`, `System`, `UI`) menu at the top of System Setting and shows the Z version in About.
- In-folder sort: switches between alphabetical and newest-first order right inside any folder (Name default).
- Static long filenames: stops distracting scrolling text with `Show beginning` (default) or `Show end` modes.
- Night brightness & warm tint: dims the screen below stock's lowest level (`Low` / `Ultra-low`) with optional warm tints (Off default).
- Easier edge swipes: widens top and bottom swipe areas in normal and flipped orientations (On default).
- Home Reset guard: prevents accidental Home screen layout resets in the quick drawer.
- Custom boot cover: includes the Z boot cover plus your own JPG/PNG/BMP picker from `/z/cover/` on TF card.

<div align="center">

| M5 Ultra 10th low-gain curve | M5 Ultra low-gain curve |
| :---: | :---: |
| <img src="screenshots/volume_taper_curve_m5u10.png" alt="M5 Ultra 10th low-gain volume curves" width="360"> | <img src="screenshots/volume_taper_curve_m5u.png" alt="M5 Ultra low-gain volume curves" width="360"> |

</div>

<div align="center">

| Lossless spectrum analyzer | Default Z boot cover |
| :---: | :---: |
| <img src="screenshots/playing_vis_full.png" alt="Real-time lossless spectrum analyzer" width="220"> | <img src="screenshots/boot_logo.png" alt="Default Z boot cover" width="220"> |

</div>
