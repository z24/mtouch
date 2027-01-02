<h1 align="center">Z ROM for Shanling M5 Ultra</h1>

<p align="center">
  Purist upgrades on stock M5 Ultra firmware — bit-perfect sound, zero bloat.<br>
  For <b>Shanling M5 Ultra 10th Anniversary</b> and <b>Shanling M5 Ultra</b>.
</p>

<p align="center">
  <b><a href="https://github.com/z24/mtouch/releases/latest">Download</a></b> ·
  <b><a href="RELEASE.md">Changelog</a></b> ·
  <b><a href="#dual-boot-and-what-stays-in-stock-rom">Dual-boot &amp; Stock</a></b> ·
  <b><a href="#supported-devices">Supported devices</a></b> ·
  <b><a href="#install-and-restore">Install &amp; restore</a></b> ·
  <b><a href="#feedback">Feedback</a></b> ·
  <b><a href="#support">Support</a></b>
</p>

<p align="center">
  <a href="https://github.com/z24/mtouch/releases/latest"><img src="https://img.shields.io/github/v/release/z24/mtouch" alt="Latest release"></a>
  <a href="https://github.com/z24/mtouch/releases"><img src="https://img.shields.io/github/downloads/z24/mtouch/total" alt="Downloads"></a>
  <a href="https://ko-fi.com/z24me"><img src="https://img.shields.io/badge/Ko--fi-Support-FF5E5B?logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
</p>

<div align="center">

| Library | Now Playing | Control Deck |
| :---: | :---: | :---: |
| <img src="screenshots/screen_library.png" alt="Dark Studio local Library with folders, CUE albums, and cover art" width="220"> | <img src="screenshots/screen_nowplaying.png" alt="Dark Studio Now Playing with cover art, audio format, and waveform progress bar" width="220"> | <img src="screenshots/screen_control.png" alt="Dark Studio Control Deck with EQ, Battery Care, and Timers" width="220"> |

</div>

## Highlights

- Dual-boot on untouched Stock ROM: stock MTouch stays untouched underneath, so you can boot straight back into Stock anytime with one tap and a restart — with automatic fallback if Z ever fails to start cleanly.
- Focused 3-screen Dark Studio design: swipe directly between Library, Now Playing, and Control Deck with no home-screen clutter, a pull-down Quick Shade, and larger, easier-to-read text.
- Pure sound & 64-bit EQ: keeps Shanling's bit-perfect sound untouched, adds smoother low-volume steps, silent Line-Out unplug safety, and fullscreen MSEB and AutoEQ / Squiglink PEQ with automatic clipping protection.
- Rich Now Playing & instant folders: browse folders and CUE albums with zero scan wait, view album art and synced or plain lyrics, check lossless files with a calm spectrum view, and seek accurately with Zoom Scrub.
- Longer battery life & care: estimated ~11–12 h (3.5 mm) / ~9.5–10.2 h (4.4 mm balanced) playback and ~17–22 days Deep Standby, plus 80–90% charge caps, cooler 500 mA / 1.0 A charging, and Wi-Fi + Bluetooth together.
- Fast Wi-Fi library sync: copy music folders straight to your TF card over Wi-Fi (SFTP) at ~3.9 MB/s, and automatically check update files before flashing.

See [RELEASE.md](RELEASE.md) for the release-by-release changelog.

## Dual-boot and what stays in Stock ROM

**Your official Stock ROM stays completely untouched underneath.** Z runs cleanly on top, and you can switch back to Stock MTouch anytime you want:

1. Tap `Revert to Stock ROM` in Control Deck (or place an empty file named `z-off` in the main folder of your TF card) and restart to boot straight into untouched Stock MTouch.
2. Delete `z-off` and restart whenever you want to return to Z.
3. If Z ever fails to start cleanly twice in a row, the player automatically boots back into untouched Stock MTouch so you are never locked out.

Z focuses on fast, distraction-free local music listening. The following stock features are not included in Z and remain available anytime in Stock ROM:

- Streaming & network apps: TIDAL, AirPlay, DLNA, Baidu Netdisk, SyncLink phone remote, and browser Wi-Fi File Transfer *(Z includes ~3.9 MB/s Wi-Fi folder sync instead)*.
- Library views & playlists: Artist, Album, Genre, and Search views, playlist file import/export, and tag editing *(Z uses instant folder & CUE browsing with Favorites and Play Queue)*.
- External accessories & Bluetooth Receiver: USB drives (OTG), external CD player/ripper, USB Audio Out to external DACs, and Bluetooth Receiver *(USB DAC input and Bluetooth headphones/speakers work in Z)*.
- Stock-only settings: DAC digital filters, L/R channel balance, ReplayGain, Car Mode, Bluetooth codec picker, screen rotation toggle, wheel ring LED, custom themes, non-English menus, manual clock/timezone, TF card format, and factory reset *(hardware settings saved in Stock stay intact)*.

## Supported devices

> [!WARNING]
> **Shanling M5 Ultra 10th Anniversary is NOT Shanling M5 Ultra.** They are different models with different firmware. Never flash an `m5u10` ROM onto a standard Shanling M5 Ultra, or an `m5u` ROM onto an M5 Ultra 10th Anniversary.

<div align="center">

| Device | Base stock | Package prefix | Status |
| :---: | :---: | :---: | :---: |
| [Shanling M5 Ultra 10th Anniversary](https://en.shanling.com/article/101224) | `V1.43` | `m5u10-*.zip` | Supported (hardware-tested) |
| [Shanling M5 Ultra](https://en.shanling.com/article/101255) | `V3.15` | `m5u-*.zip` | Supported (community-tested) |

</div>

Currently scoped to the M5 Ultra family only; other Shanling MTouch players are not supported.

## Install and restore

1. Download the release zip for your exact model from [Releases](https://github.com/z24/mtouch/releases/latest), unzip it, and verify the download (`md5sum` or `SHA256SUMS`).
2. Copy `update.bin` to the main folder of your TF card, charge the player, and insert the card.
3. On Stock MTouch, open System Setting → System Update → TF card update and confirm (on Z, tap `Flash Firmware` in Control Deck).

Music stays safe on your TF card. To switch temporarily to Stock, use Dual-Boot (`Revert to Stock ROM` or `z-off`). To remove Z completely anytime, download official firmware from [Shanling](https://shanling.com/pages/download/shanling-download-113), copy it as `update.bin` to the main folder of your TF card, and flash via the same menu.

## Disclaimer

**Flash at your own risk.** Custom firmware can brick your device, and Z is not responsible for bricked hardware or data loss.

- Only flash files made for your exact model.
- Verify the download checksum first.
- Recovery without a working screen is not verified.

## Feedback

Bug reports, feature ideas, and device reports are always welcome.

- GitHub Issues: open an issue on [GitHub](https://github.com/z24/mtouch/issues) for bugs or feature requests.
- Community thread: join the discussion on [r/DigitalAudioPlayer](https://www.reddit.com/r/DigitalAudioPlayer/comments/1yvhixy/custom_rom_for_shanling_m5_ultra_10th_anniversary/).

## Support

If Z ROM makes your player better, you can support development on [Ko-fi](https://ko-fi.com/z24me).

## License

**No single license covers this whole repository.** Each part stays under its original copyright and terms.

- Stock firmware: Shanling's player, graphics, and system files remain property of Shanling.
- Third-party software: open-source components inside `update.bin` stay under their upstream licenses.
- Z additions: Z's customizations are licensed under MIT.
