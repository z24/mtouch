<h1 align="center">Z ROM for Shanling M5 Ultra</h1>

<p align="center">
  Purist upgrades on stock M5 Ultra firmware — bit-perfect sound, zero bloat.<br>
  For <b>Shanling M5 Ultra 10th Anniversary</b> and <b>Shanling M5 Ultra</b>.
</p>

<p align="center">
  <b><a href="https://github.com/z24/mtouch/releases/latest">Download</a></b> ·
  <b><a href="RELEASE.md">Changelog</a></b> ·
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

| System-wide MSEB | AutoEQ / Squiglink PEQ | Lossless spectrum check |
| :---: | :---: | :---: |
| <img src="screenshots/eq_mseb.png" alt="MSEB equalizer with live frequency curve" width="220"> | <img src="screenshots/eq_peq.png" alt="AutoEQ and Squiglink PEQ loader with live curve" width="220"> | <img src="screenshots/playing_vis_full.png" alt="Lossless spectrum analyzer on Now Playing" width="220"> |

</div>

## Highlights

- Pure stock sound: leaves Shanling's audio engine, Tidal, AirPlay, USB DAC, and bit-perfect playback untouched.
- System-wide 64-bit EQ: 10-slider MSEB and 12-band AutoEQ / Squiglink PEQ with a live frequency curve (bit-perfect bypass on Off and native DSD).
- Precision volume & IEM control: smooth 1 dB low-volume steps, -12 / -18 dB hardware DAC attenuation, dB volume limits, and Line-Out unplug safety.
- Cooler playback & longer battery: skips wasted MQA decoding on regular FLAC, caps charging at 80–90% with gentle 500 mA mode, and boots ~2 seconds faster.
- Built for local libraries: ~3.9 MB/s Wi-Fi folder sync, real-time lossless spectrum check, smoother list scrolling, newest-first folder sort, and static filenames.
- Daily polish, fully reversible: quick Z shortcut, Power Restart, night dimming, and update guard — official stock firmware flashes back anytime.

See [RELEASE.md](RELEASE.md) for the release-by-release changelog.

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

1. Download the release zip for your exact model from [Releases](https://github.com/z24/mtouch/releases/latest), unzip it, and check the file checksum (`md5sum` or `SHA256SUMS`).
2. Copy `update.bin` to your TF card root, charge the player, and insert the card.
3. Open System Setting → System Update → TF card update and confirm.

Music stays on your TF card. To restore stock firmware anytime, download official firmware from [Shanling](https://shanling.com/pages/download/shanling-download-113), copy it as `update.bin` to the TF card root, and flash via the same menu.

## Disclaimer

**Flash at your own risk.** Custom firmware can brick your device, and Z is not responsible for bricked hardware or data loss.

- Only flash files made for your exact model.
- Check the MD5 or SHA-256 checksum first.
- Recovery without a working UI is not verified.

## Feedback

Bug reports, feature ideas, and device reports are always welcome.

- GitHub Issues: open an issue on [GitHub](https://github.com/z24/mtouch/issues) for bugs or feature requests.
- Community thread: join the discussion on [r/DigitalAudioPlayer](https://www.reddit.com/r/DigitalAudioPlayer/comments/1yvhixy/custom_rom_for_shanling_m5_ultra_10th_anniversary/).

## Support

If Z ROM makes your player better, you can support development on [Ko-fi](https://ko-fi.com/z24me).

## License

**No single license covers this whole repository.** Each part stays under its original copyright and terms.

- Stock firmware: Shanling's player, UI assets, and binaries remain property of Shanling.
- Third-party software: open-source components inside `update.bin` stay under their upstream licenses.
- Z additions: Z's customizations are licensed under MIT.
