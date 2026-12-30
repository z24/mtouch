# Z ROM for Shanling M5 Ultra · Z V261226

**Pre-built Z ROM for Shanling M5 Ultra 10th Anniversary (`m5u10`) and Shanling M5 Ultra (`m5u`).** Keeps the stock kernel and player binary unchanged. See [README.md](README.md) for highlights and disclaimer.

> [!WARNING]
> **Shanling M5 Ultra 10th Anniversary (`Shanling M5 Ultra_10th`) is NOT Shanling M5 Ultra (`Shanling M5 Ultra`).** They are different models with different firmware. Never cross-flash between `m5u10` and `m5u`. See [disclaimer](README.md#disclaimer).

## Supported models and base stock ROMs

| Field | [M5 Ultra 10th (`m5u10`)](https://en.shanling.com/article/101224) | [M5 Ultra (`m5u`)](https://en.shanling.com/article/101255) |
| --- | --- | --- |
| Status | Hardware-tested | Community-tested |
| Release package | `m5u10-V261226.zip` | `m5u-V261226.zip` |
| Model | `Shanling M5 Ultra_10th` | `Shanling M5 Ultra` |
| Stock version | `V1.43` | `V3.15` |
| Size | 56,555,520 bytes | 56,555,520 bytes |
| MD5 | `b260612e0781f0d5b1ea28142e118f35` | `a44d08d83db6865b763e944eca8e275e` |
| SHA-256 | `e467168806f946a7c809bfd5c32841c36f90bed44444547c94781eedf5c71269` | `aebd549fe386033914adadefa2b46d2444760cc20b79bf1cf17a14d941f5726b` |

## Features

Controls live under System Setting → Z, grouped into **Music**, **System**, and **UI** (ranked by listening and daily-use impact).

Music:
- Volume taper and IEM attenuation: smooth 1.0 dB low-end steps, optional IEM attenuation, and live dB readout.
- Real-time spectrum analyzer: calm track-max FFT on Now Playing to verify real vs transcoded lossless audio.
- Line-Out unplug safety: switches Line-Out back to headphone mode and clamps volume when unplugged.
- Fixed-step in-track seeking: jump forward or back by 5–30 s from Now Playing or Prev/Next long-press.
- Now Playing track-folder jump: open the playing track's folder without stopping playback.

System:
- Battery charge limiter: cap USB charging at 80–90% to reduce battery wear.
- SFTP Sync: sync whole music folders over Wi-Fi with a one-time 6-digit PIN.
- Power-button Standby & Shutdown menu: add a direct Standby choice to the Power long-press dialog.
- Auto-standby: enter deep standby faster (1–5 min) when idle.
- Stock OTA update guard: block accidental stock OTA updates or save them to `/z/ota.bin`.
- Unrestricted Wi-Fi File Transfer: upload and list any file type via stock Wi-Fi File Transfer.

UI:
- In-folder sort: toggle Name vs Modified (newest) right inside any folder.
- Long filenames: stop scrolling in file lists and show either the beginning or end.
- Night brightness and warm display tint: dim below stock's floor and add an optional warm tint.
- Easy edge swipe: widen top and bottom swipe zones so bezels don't block gestures.
- Home Reset guard: block accidental Home layout resets in the quick-config drawer.
- Boot cover: set a custom boot image from `/z/cover/` on your TF card.

### Music

| Feature name | Description | All options | Screenshots |
| --- | --- | --- | --- |
| **Volume taper and IEM attenuation** | Replaces stock's steep low-end jump (+11.5 dB across steps 1–3) with smooth `1.0 dB` steps across `1..60` and live AK4191 dB readout on the top status bar (e.g., `25 (-54 dB)` on M5 Ultra 10th, `25 (-37.5 dB)` on M5 Ultra).<br>• Starts at Stock's Low-Gain step-1 floor (`-92 dB` on M5 Ultra 10th, `-93.5 dB` on M5 Ultra) and reaches full max at `100`.<br>• Bit-perfect DAC attenuation on PCM and DSD; headphone output only (Line-Out stays `LO`).<br>• Path: System Setting → Z → Music → Volume taper. | • **Stock (default)**<br>• Fine low-range<br>• IEM -12 dB<br>• IEM -18 dB | <img src="screenshots/volume_taper_menu.png" alt="Volume taper menu" width="180"><br><img src="screenshots/volume_taper_curve_m5u10.png" alt="M5 Ultra 10th low-gain volume taper curves (wheel 1-10)" width="240"><br><img src="screenshots/volume_taper_curve_m5u.png" alt="M5 Ultra low-gain volume taper curves (wheel 1-10)" width="240"> |
| **Real-time spectrum analyzer** | Inspects cumulative track-max frequency response on Now Playing to spot real vs transcoded lossless audio with minimal battery use.<br>• Adds Spectrum to the top-right album/VU cycle (Album → Spectrum → Stock VU); Off restores stock 2-way toggle.<br>• Passive read-only 1024-point Hann FFT (`-96..0 dB`, 0 fps idle once peaks settle; native DSD shows `DSD Native \| Spectrum N/A`).<br>• Shows `PCM XX.X kHz \| Peak XX.X kHz`, `16 kHz+` check zone, and `16 / 18.5 / 20 / 22 kHz` cutoff markers.<br>• Path: System Setting → Z → Music → Spectrum analyzer. | • **1 Hz (default)**<br>• 0.5 Hz (Ultra-eco)<br>• 3 Hz (Fast)<br>• Off (Stock) | <img src="screenshots/vis_menu.png" alt="Spectrum analyzer menu and lossless guide" width="180"><br><img src="screenshots/playing_vis_full.png" alt="Calm track-max FFT spectrum analyzer" width="180"> |
| **Line-Out unplug safety** | Switches Line-Out back to headphone mode (PO) and clamps volume to at most 15 (never raises low volume) when unplugged on 3.5 mm SE or 4.4 mm BAL jacks.<br>• Saves settings and shows a notice.<br>• Path: System Setting → Z → Music → LO unplug safety. | • **On (default)**<br>• Off (Stock) | — |
| **Fixed-step in-track seeking** | Jumps forward or back by a fixed step using `-Xs` / `+Xs` pills on Now Playing or physical Prev/Next long-press.<br>• Respects 180° rotation swap, pocket keylock, and play/pause state (seeking while paused stays paused).<br>• Path: System Setting → Z → Music → In-track seek. | • **Off (Stock, default)**<br>• 5 seconds<br>• 10 seconds<br>• 15 seconds<br>• 30 seconds | <img src="screenshots/seek_menu.png" alt="In-track seek menu" width="180"><br><img src="screenshots/playing_seek.png" alt="Now Playing with -15s and +15s seek buttons" width="180"> |
| **Now Playing track-folder jump** | Adds a gold folder button next to the top-left return arrow on Now Playing to open the playing track's folder without stopping playback.<br>• Original return arrow still returns to your last browsed folder.<br>• Works in 0° and 180° screen rotation. | • **Always on** | <img src="screenshots/playing_track_folder.png" alt="Now Playing track-folder button" width="180"> |

### System

| Feature name | Description | All options | Screenshots |
| --- | --- | --- | --- |
| **Battery charge limiter** | Caps USB charging at a chosen ceiling to reduce battery wear during desk, standby, or overnight charging.<br>• Top status bar shows `pct / cap` (e.g., `60 / 80` or `60 / 100`), gold while charging and white on battery or paused.<br>• Uses a 5% buffer while awake or off-charging (e.g., pauses at 80%, resumes at 75%), plus BQ25890 hardware charge-voltage limiting during Deep Standby.<br>• Restores stock `4.400 V` limit cleanly when Off; respects USB DAC charge-off mode.<br>• Path: System Setting → Z → System → Charge limit. | • **Off (100%, default)**<br>• 80% cap<br>• 85% cap<br>• 90% cap | <img src="screenshots/charge_limit_menu.png" alt="Charge limit menu" width="180"> |
| **SFTP Sync** | Syncs whole music folders over Wi-Fi straight to your TF card using any SFTP app (**FileZilla**, **Cyberduck**, **WinSCP**, `lftp`, or `rclone`).<br>• Generates a fresh one-time 6-digit PIN on Start; strictly limited to your TF card.<br>• Always off after reboot; stops on Stop, Wi-Fi drop, or deep standby.<br>• Connect via SFTP using the on-screen Host, Port `2223`, User `music`, and 6-digit PIN (first `lftp` run: `lftp -e 'set sftp:auto-confirm yes' sftp://music:<PIN>@<host>:2223`).<br>• Path: System Setting → Z → System → SFTP Sync. | • **Off (default)**<br>• Start SFTP Sync / Stop | <img src="screenshots/sftp_sync.png" alt="SFTP Sync menu" width="180"> |
| **Power-button Standby & Shutdown menu** | Adds a **Standby** choice alongside **Cancel** and **Shutdown** on side Power button long-press.<br>• Enters stock deep standby immediately (even when idle Auto-standby is off).<br>• Other confirmation dialogs stay unchanged. | • **Always on** | <img src="screenshots/power_dialog.png" alt="Power-button Cancel, Standby, and Shutdown dialog" width="180"> |
| **Auto-standby** | Enters deep standby faster when idle to save battery between listening sessions.<br>• Applies when Auto-standby is enabled under System Setting → Idle → standby/shutdown.<br>• Keeps playback, AirPlay, USB, and Sleep Timer behavior intact.<br>• Path: System Setting → Z → System → Auto-standby. | • **5 min (Stock, default)**<br>• 3 min<br>• 2 min<br>• 1 min | <img src="screenshots/auto_standby_menu.png" alt="Auto-standby menu" width="180"> |
| **Stock OTA update guard** | Protects Z builds from accidental stock OTA updates, or downloads newer stock ROMs to `/z/ota.bin` without flashing.<br>• TF card update is never blocked, so flashing Z builds or rolling back to stock `update.bin` always works.<br>• Path: System Setting → Z → System → Stock OTA update. | • **Block (default)**: no network calls; reports latest installed<br>• Save to `/z/ota.bin`: downloads without flashing<br>• Allow (Stock): stock Network Update | <img src="screenshots/stock_ota_menu.png" alt="Stock OTA update menu" width="180"> |
| **Unrestricted Wi-Fi File Transfer** | Lifts browser upload extension and server-side media-only listing filters in stock Wi-Fi File Transfer (`http://<device-ip>:8888`).<br>• Upload and manage any file type (`.bmp`, `.txt`, `.json`, `.lrc`, or extensionless files) from a browser.<br>• Stays restricted to your TF card root and hides OS junk folders (`.Trashes`, `System Volume Information`, `._*`). | • **Always on** | — |

### UI

| Feature name | Description | All options | Screenshots |
| --- | --- | --- | --- |
| **In-folder sort** | Adds a **Sort by** bar inside folders to toggle between alphabetical and newest-first order with instant in-place reload.<br>• Keeps folders above files and preserves CUE track order.<br>• Auto-hides on the root storage screen. | • **Name (default)**<br>• Modified (newest) | <img src="screenshots/folder_sort_mtime.png" alt="Sort by Modified (newest)" width="180"> |
| **Long filenames** | Stops distracting text scrolling for long track and folder names in file lists.<br>• Supports English and CJK filenames.<br>• Path: System Setting → Z → UI → Long filenames. | • **Show beginning (default)**: static start<br>• Show end: static end<br>• Animate (Stock): stock scrolling | <img src="screenshots/long_filenames_menu.png" alt="Long filenames menu" width="180"><br><img src="screenshots/long_filenames_start.png" alt="Show beginning" width="180"><br><img src="screenshots/long_filenames_end.png" alt="Show end" width="180"> |
| **Night brightness and warm display tint** | Lowers minimum backlight below the stock slider floor (fine 1,000-step hardware dimming) and adds an optional warm tint for dark-room listening.<br>• Works in both 0° and 180° rotation; Off has zero CPU overhead.<br>• Path: System Setting → Z → UI → Night brightness / Warm display tint. | Night brightness:<br>• **Off (Stock, default)** (~11% min)<br>• Low (~2% min)<br>• Ultra-low (~0.5% min)<br><br>Warm display tint:<br>• **Off (Stock, default)**<br>• Warm (~3800 K)<br>• Extra warm (~2700 K) | <img src="screenshots/night_bright_menu.png" alt="Night brightness menu" width="180"><br><img src="screenshots/night_tint_menu.png" alt="Warm display tint menu" width="180"> |
| **Easy edge swipe** | Widens top swipe-down and bottom swipe-up edge zones from 50 px to 140 px so tight bezels don't block gestures in 0° or 180° rotation.<br>• Leaves taps and list scrolling unaffected.<br>• Path: System Setting → Z → UI → Easy edge swipe. | • **On (default)** (140 px)<br>• Off (Stock, 50 px) | — |
| **Home Reset guard** | Blocks accidental taps on the Reset button beside Confirm in the Home quick-config drawer with a brief notice.<br>• Use System Setting → Z → UI → **Reset Home layout** whenever you intentionally want to restore default icons. | • **Always on** | — |
| **Boot cover** | Customizes the startup image from JPG, PNG, or BMP files placed in `/z/cover/` on your TF card (max 12 MB).<br>• Validates files before saving; rejects invalid images safely.<br>• Works in 0° and 180° screen rotation.<br>• Path: System Setting → Z → UI → Boot cover. | • **Stock (default)**: built-in Z boot cover<br>• Custom file from `/z/cover/` | <img src="screenshots/boot_logo.png" alt="Default Z boot cover" width="180"> |

### Z menu and About

**Pins a grouped Z menu at the top of System Setting and shows `Z V261226` in About.**

| System Setting | Z menu | About |
| :---: | :---: | :---: |
| <img src="screenshots/settings.png" alt="System Setting with Z menu" width="240"> | <img src="screenshots/z_menu.png" alt="Z menu (UI, Music, System)" width="240"> | <img src="screenshots/about.png" alt="About showing Z V261226" width="240"> |

| UI submenu | Music submenu | System submenu |
| :---: | :---: | :---: |
| <img src="screenshots/z_ui.png" alt="Z UI submenu" width="240"> | <img src="screenshots/z_music.png" alt="Z Music submenu" width="240"> | <img src="screenshots/z_system.png" alt="Z System submenu" width="240"> |

## Verify and install

Unzip the release package for your exact model (`m5u10-V261226.zip` or `m5u-V261226.zip` — each bundles `update.bin`, `md5sum`, and `SHA256SUMS`) and verify before flashing:

```sh
md5sum -c md5sum
sha256sum -c SHA256SUMS
```

1. Copy `update.bin` for your exact model to the TF card root.
2. Charge the player and insert the card.
3. Open System Setting → System Update → TF card update.
4. Wait for reboot, then check System Setting → About for `Z V261226`.

Music stays on your TF card. To restore stock firmware anytime, copy official stock `update.bin` from [Shanling](https://shanling.com/pages/download/shanling-download-113) to the TF card root and flash via the same menu.

## Support

If Z ROM makes your player better, you can support development on [Ko-fi](https://ko-fi.com/z24me).
