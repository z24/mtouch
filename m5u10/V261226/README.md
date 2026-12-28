# Shanling M5 Ultra 10th & M5 Ultra · Z V261226

**Pre-built Z ROM for Shanling M5 Ultra 10th Anniversary (`m5u10`) and Shanling M5 Ultra (`m5u`).** Keeps the stock kernel and player binary unchanged.

> [!WARNING]
> **Shanling M5 Ultra 10th Anniversary (`Shanling M5 Ultra_10th`) is NOT Shanling M5 Ultra (`Shanling M5 Ultra`).** They are different models with different firmware. Never cross-flash between `m5u10` and `m5u`.
>
> **Untested on physical M5 Ultra (`m5u`) hardware:** verified offline via static binary checks and QEMU userspace emulation only. Flash at your own risk; see [disclaimer](../../README.md#disclaimer).

## Supported models and base stock ROMs

| Field | M5 Ultra 10th (`m5u10`) | M5 Ultra (`m5u`) |
| --- | --- | --- |
| Status | Hardware-tested | Experimental (QEMU-verified only) |
| Model | `Shanling M5 Ultra_10th` | `Shanling M5 Ultra` |
| Stock version | `V1.43` | `V3.15` |
| Size | 56,555,520 bytes | 56,555,520 bytes |
| MD5 | `b260612e0781f0d5b1ea28142e118f35` | `a44d08d83db6865b763e944eca8e275e` |
| SHA-256 | `e467168806f946a7c809bfd5c32841c36f90bed44444547c94781eedf5c71269` | `aebd549fe386033914adadefa2b46d2444760cc20b79bf1cf17a14d941f5726b` |

## Features

Controls live under System Setting → Z, grouped into **Music**, **System**, and **UI** (ranked below by listening and daily-use impact). Every feature highlights its **default** value.

### Music

#### Volume taper and IEM attenuation

**Replaces stock's steep low-end volume jump with smooth 1.0 dB low-range steps, optional IEM attenuation, and live dB readout on the top status bar.** Open System Setting → Z → Music → Volume taper.

- Wheel UI numbers stay 0–100 (0 = hard mute); the top status bar shows the active AK4191 attenuation next to the step — for example `25 (-54 dB)` on M5 Ultra 10th or `25 (-37.5 dB)` on M5 Ultra.
- **Stock (default)**: original AK4191 volume table (+11.5 dB jump across steps 1–3).
- Fine low-range: starts at Stock's Low-Gain step-1 floor (`-92 dB` on M5 Ultra 10th, `-93.5 dB` on M5 Ultra) with smooth `1.0 dB` steps across `1..60`, reaching full max loudness at `100`.
- IEM -12 dB and IEM -18 dB: shifts the smooth curve quieter for sensitive earphones (bit-perfect hardware DAC attenuation on PCM and DSD).
- Applies to headphone output only; Line-Out stays fixed (`LO`).

| Volume taper menu |
| :---: |
| <img src="../../screenshots/V261226/volume_taper_menu.png" alt="Volume taper menu" width="240"> |

| M5 Ultra 10th low-gain curve (wheel 1–10) | M5 Ultra low-gain curve (wheel 1–10) |
| :---: | :---: |
| <img src="screenshots/volume_taper_curve.png" alt="M5 Ultra 10th low-gain volume taper curves (wheel 1-10)" width="380"> | <img src="../../m5u/V261226/screenshots/volume_taper_curve.png" alt="M5 Ultra low-gain volume taper curves (wheel 1-10)" width="380"> |

#### Real-time spectrum analyzer

**Inspect cumulative frequency response on Now Playing to verify real vs fake (transcoded) lossless audio with minimal battery use.** Open System Setting → Z → Music → Spectrum analyzer (includes a quick guide at the bottom).

- **1 Hz (default)**, 0.5 Hz (Ultra-eco), 3 Hz (Fast), or Off (Stock).
- Adds Spectrum Analyzer to the top-right album/VU toggle on Now Playing (Album → Spectrum → Stock VU → Album; stock dB VU stays available). Off restores stock 2-way switching (Album ↔ Stock VU).
- Draws a calm track-max peak-hold envelope (no jittery bouncing bars) and skips redraws completely once peaks settle (0 fps idle).
- Reads playback audio passively (zero audio modification, idle when closed or screen off) using a 1024-point Hann FFT across `-96..0 dB`.
- Centered `PCM XX.X kHz | Peak XX.X kHz` header, subtle `16 kHz+` check zone, and dashed `16 / 18.5 / 20 / 22 kHz` brickwall cutoff markers make MP3/AAC transcodes easy to spot (native DSD shows `DSD Native | Spectrum N/A`).

| Spectrum analyzer menu | Track-max spectrum (0..22.1 kHz) |
| :---: | :---: |
| <img src="../../screenshots/V261226/vis_menu.png" alt="Spectrum analyzer menu and lossless guide" width="240"> | <img src="../../screenshots/V261226/playing_vis_full.png" alt="Calm track-max FFT spectrum analyzer" width="240"> |

#### Line-Out unplug safety

**Automatically switches Line-Out back to headphone mode and clamps volume when a plug is removed.** Open System Setting → Z → Music → LO unplug safety.

- **On (default)**: detects unplug on both 3.5 mm SE and 4.4 mm BAL jacks while Line-Out is active, resets output to headphone mode (PO), clamps volume to at most 15 (never turns low volume up), saves settings, and shows a notice.
- Off (Stock): restores stock behavior.

#### Fixed-step in-track seeking

**Jump forward or backward by a fixed step from Now Playing or the physical Prev/Next keys.** Open System Setting → Z → Music → In-track seek.

- **Off (Stock, default)**, 5 seconds, 10 seconds, 15 seconds, or 30 seconds.
- Shows `-Xs` / `+Xs` pill buttons on Now Playing beside the track counter when enabled, and maps physical Prev/Next long-press (with 180° rotation swap and pocket keylock respected) to the same step.
- Preserves play/pause state: seeking while paused jumps to the new timestamp without starting playback.

| In-track seek menu | Now Playing seek buttons |
| :---: | :---: |
| <img src="../../screenshots/V261226/seek_menu.png" alt="In-track seek menu" width="240"> | <img src="../../screenshots/V261226/playing_seek.png" alt="Now Playing with -15s and +15s seek buttons" width="240"> |

#### Now Playing track-folder jump

**Jump straight to the playing track's folder without stopping playback.**

- **Always on**: gold folder button next to the top-left return arrow.
- Original return arrow still goes back to your last browsed folder.
- Works in 0° and 180° screen rotation.

| Now Playing |
| :---: |
| <img src="../../screenshots/V261226/playing_track_folder.png" alt="Now Playing track-folder button" width="240"> |

### System

#### Battery charge limiter

**Caps USB charging at a selectable ceiling to reduce battery wear during desk, standby, or overnight charging.** Open System Setting → Z → System → Charge limit.

- **Off (100%, default)**, 80% cap, 85% cap, or 90% cap.
- Top status bar replaces the battery percentage and duplicate icon with `pct / cap` (for example `60 / 80`, or `60 / 100` when Off), highlighted in gold while actively charging and white on battery or when paused at the cap.
- Uses the battery gauge with a 5% buffer while awake or off-charging (for example, pauses at 80% and resumes at 75%), plus BQ25890 hardware charge-voltage limiting so charging also stops during Deep Standby.
- Restores normal charging and stock `4.400 V` limit cleanly when set to Off, and respects stock USB DAC charge-off mode.

| Charge limit menu |
| :---: |
| <img src="../../screenshots/V261226/charge_limit_menu.png" alt="Charge limit menu" width="240"> |

#### SFTP Sync

**Sync whole music folders over Wi-Fi directly to your TF card using any SFTP app.** Open System Setting → Z → System → SFTP Sync.

- **Off (default)** and always off after reboot; stays on in the background while you browse or play music, and stops automatically on Stop, Wi-Fi drop, or deep standby.
- Generates a fresh one-time 6-digit PIN every time you tap **Start SFTP Sync** (no keys or account setup needed).
- Strictly limited to your TF card.

How to connect:

1. Connect the player to Wi-Fi, open System Setting → Z → System → SFTP Sync, and tap **Start SFTP Sync**.
2. On your computer, open a free SFTP app such as **FileZilla** (Windows / Mac / Linux), **Cyberduck** (Mac / Windows), or **WinSCP** (Windows). Power users can also use `lftp` or `rclone`.
3. Pick **SFTP** as the protocol, enter the **Host**, **Port** (`2223`), **User** (`music`), and **6-digit PIN** shown on screen, then drag and drop or sync your music folders.
4. For `lftp` on the first connection, accept the device host key once with `lftp -e 'set sftp:auto-confirm yes' sftp://music:<PIN>@<host>:2223` (subsequent connections work without that flag).

| SFTP Sync |
| :---: |
| <img src="../../screenshots/V261226/sftp_sync.png" alt="SFTP Sync menu" width="240"> |

#### Power-button Standby & Shutdown menu

**Adds a Standby choice directly to the side Power button long-press dialog.**

- **Always on** (no toggle needed): long-pressing the Power button shows **Cancel**, **Standby**, and **Shutdown**.
- Standby enters stock deep standby immediately (even when idle Auto-standby is off).
- Other confirmation dialogs (such as format card or factory reset) stay unchanged.

| Power-button dialog |
| :---: |
| <img src="../../screenshots/V261226/power_dialog.png" alt="Power-button Cancel, Standby, and Shutdown dialog" width="240"> |

#### Auto-standby

**Enter deep standby faster when idle to save battery between listening sessions.** Open System Setting → Z → System → Auto-standby.

- **5 min (Stock, default)**, 3 min, 2 min, or 1 min.
- Works when Auto-standby is turned on under System Setting → Idle → standby/shutdown (does nothing if Auto-shutdown is selected instead).
- Keeps all stock playback, AirPlay, USB, and Sleep Timer behavior intact.

| Auto-standby menu |
| :---: |
| <img src="../../screenshots/V261226/auto_standby_menu.png" alt="Auto-standby menu" width="240"> |

#### Stock OTA update guard

**Protects your Z build from accidental stock OTA updates, and can save newer stock ROMs to `/z/ota.bin` without flashing.** Open System Setting → Z → System → Stock OTA update.

- **Block (default)**: Network Update makes zero network calls and reports the latest firmware is installed.
- Save to `/z/ota.bin`: checks for official updates and downloads via stock Network Update straight to `/z/ota.bin` on your TF card without touching `update.bin` or starting the flasher.
- Allow (Stock): restores stock Network Update (download to `update.bin` and install).
- TF card update is never blocked, so flashing newer Z builds or rolling back to stock `update.bin` always works.

| Stock OTA update menu |
| :---: |
| <img src="../../screenshots/V261226/stock_ota_menu.png" alt="Stock OTA update menu" width="240"> |

#### Unrestricted Wi-Fi File Transfer

**Upload and list any file type through stock Wi-Fi File Transfer (`http://<device-ip>:8888`).**

- **Always on**: lifts the browser upload extension filter and server-side media-only listing filter.
- Lets you upload and manage any file type (such as `.bmp`, `.txt`, `.json`, `.lrc`, or extensionless files) directly from a web browser without removing the TF card.
- Stays restricted to your TF card root and hides OS junk folders (`.Trashes`, `System Volume Information`, `._*`).

### UI

#### In-folder sort

**Toggle between Name and Modified (newest) right inside any folder.**

- **Name (default)**: stock alphabetical sort.
- Modified (newest): newest files first, keeping folders above files and preserving CUE track order.
- Tap the Sort by bar to reload the folder in place; auto-hides on the root storage screen.

| Sort by Modified (newest) |
| :---: |
| <img src="../../screenshots/V261226/folder_sort_mtime.png" alt="Sort by Modified (newest)" width="240"> |

#### Long filenames

**Stop long filenames from scrolling in file lists.** Open System Setting → Z → UI → Long filenames.

- **Show beginning (default)**: static, shows start.
- Show end: static, shows end (supports English and CJK).
- Animate (Stock): stock scrolling.

| Long filenames menu | Show beginning | Show end |
| :---: | :---: | :---: |
| <img src="../../screenshots/V261226/long_filenames_menu.png" alt="Long filenames menu" width="240"> | <img src="../../screenshots/V261226/long_filenames_start.png" alt="Show beginning" width="240"> | <img src="../../screenshots/V261226/long_filenames_end.png" alt="Show end" width="240"> |

#### Night brightness and warm display tint

**Lowers minimum backlight brightness below the stock slider floor and adds an optional warm tint for dark-room listening.** Open System Setting → Z → UI → Night brightness or Warm display tint.

- Night brightness: **Off (Stock, default)** (~11% min duty), Low (~2% min duty), or Ultra-low (~0.5% min duty) via fine 1,000-step hardware backlight dimming.
- Warm display tint: **Off (Stock, default)** (zero CPU overhead), Warm (~3800 K), or Extra warm (~2700 K), working in both 0° and 180° rotation.

| Night brightness | Warm display tint |
| :---: | :---: |
| <img src="../../screenshots/V261226/night_bright_menu.png" alt="Night brightness menu" width="240"> | <img src="../../screenshots/V261226/night_tint_menu.png" alt="Warm display tint menu" width="240"> |

#### Easy edge swipe

**Fixes top swipe-down and bottom swipe-up in both 0° and 180° rotation.** Open System Setting → Z → UI → Easy edge swipe.

- **On (default)**: widens top and bottom edge zones from 50 px to 140 px so tight bezels don't block swipes.
- Pulls down quick settings in one swipe and returns to Home from the bottom bar without affecting taps or list scrolling.
- Off (Stock): restores original 50 px edge zones.

#### Home Reset guard

**Protects against accidental Home layout resets in the quick-config drawer.**

- **Always on** (no toggle needed): blocks accidental taps on the Reset button beside Confirm in the Home quick-config drawer with a brief notice.
- Tap System Setting → Z → UI → **Reset Home layout** to pop up a direct confirmation dialog whenever you intentionally want to restore default Home icons.

#### Boot cover

**Customize the boot image from your TF card.** Open System Setting → Z → UI → Boot cover.

- **Stock (default)**: built-in Z boot cover.
- Custom: put JPG, PNG, or BMP files in `/z/cover/` on your TF card (max 12 MB); invalid files are rejected safely before saving.
- Works in 0° and 180° screen rotation.

| Default Z boot cover |
| :---: |
| <img src="../../screenshots/V261226/boot_logo.png" alt="Default Z boot cover" width="240"> |

### Z menu and About

**Pins a grouped Z menu at the top of System Setting and shows `Z V261226` in About.**

| System Setting | Z menu | About |
| :---: | :---: | :---: |
| <img src="../../screenshots/V261226/settings.png" alt="System Setting with Z menu" width="240"> | <img src="../../screenshots/V261226/z_menu.png" alt="Z menu (UI, Music, System)" width="240"> | <img src="../../screenshots/V261226/about.png" alt="About showing Z V261226" width="240"> |

| UI submenu | Music submenu | System submenu |
| :---: | :---: | :---: |
| <img src="../../screenshots/V261226/z_ui.png" alt="Z UI submenu" width="240"> | <img src="../../screenshots/V261226/z_music.png" alt="Z Music submenu" width="240"> | <img src="../../screenshots/V261226/z_system.png" alt="Z System submenu" width="240"> |

## Files and checksums

| Device | File | Size | Checksum |
| --- | --- | ---: | --- |
| M5 Ultra 10th (`m5u10`) | `update.bin` ([md5sum](md5sum) · [SHA256SUMS](SHA256SUMS)) | 57,231,360 bytes | MD5: `b91f799a4890d4c56765aa9fa9df1230`<br>SHA-256: `ad2a991a184db098ba18bd2a9b585abb84338ab9836c72b97f395dfe95899f2b` |
| M5 Ultra (`m5u`) | `update.bin` ([md5sum](../../m5u/V261226/md5sum) · [SHA256SUMS](../../m5u/V261226/SHA256SUMS)) | 57,231,360 bytes | MD5: `2e9281a9a174a81b69fb5e7d233db490`<br>SHA-256: `fdc567e142907ccc07b667841f772f3afdc24642de0875504c2ccbca7e705802` |

## Verify and install

Check the file for your exact model before flashing:

```sh
md5sum -c md5sum
sha256sum -c SHA256SUMS
```

1. Copy `update.bin` for your exact model to the TF card root.
2. Charge the player and insert the card.
3. Open System Setting → System Update → TF card update.
4. Wait for reboot, then check System Setting → About for `Z V261226`.
