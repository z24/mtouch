<h1 align="center">Z ROM for Shanling M5 Ultra</h1>

<p align="center">
  Focused audiophile and daily-use upgrades for <b>Shanling M5 Ultra 10th Anniversary</b> and <b>Shanling M5 Ultra</b>.<br>
  Built on official stock MTouch firmware — stock kernel, player binary, and bit-perfect sound stay untouched.
</p>

<p align="center">
  <b><a href="https://github.com/z24/mtouch/releases/latest">Download</a></b> ·
  <b><a href="RELEASE.md">Full feature guide</a></b> ·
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

## Highlights

- Pure stock core: keeps stock playback, sound quality, Tidal, AirPlay, and USB DAC completely untouched.
- Fine volume & IEM control: smooth 1.0 dB low-end steps, -12 / -18 dB bit-perfect DAC attenuation, and live dB readout.
- Real-time lossless check: calm track-max spectrum analyzer on Now Playing spots transcoded files with minimal battery use.
- Battery & hardware care: USB charge limit (80–90%), Line-Out unplug safety, faster deep standby, and Power-button Standby.
- Effortless daily use: Wi-Fi SFTP folder sync (6-digit PIN), in-folder newest sort, static long filenames, night dimming, and custom boot covers.
- Reversible & stock-safe: music stays on your TF card, built-in Stock OTA guard prevents accidental overwrites, and stock firmware flashes back anytime.

See [RELEASE.md](RELEASE.md) for the complete feature list, options, base stock ROMs, and screenshots.

## Supported devices

> [!WARNING]
> **Shanling M5 Ultra 10th Anniversary is NOT Shanling M5 Ultra.** They are different models with different firmware. Never flash an `m5u10` ROM onto a standard Shanling M5 Ultra, or an `m5u` ROM onto an M5 Ultra 10th Anniversary.

| Device | Package prefix | Status |
| --- | --- | --- |
| [Shanling M5 Ultra 10th Anniversary](https://en.shanling.com/article/101224) | `m5u10-*.zip` | Supported (hardware-tested) |
| [Shanling M5 Ultra](https://en.shanling.com/article/101255) | `m5u-*.zip` | Supported (community-tested) |

Currently scoped to the M5 Ultra family only; other Shanling MTouch players are not supported.

## Install and restore

1. Download the release zip for your exact model from [Releases](https://github.com/z24/mtouch/releases/latest), unzip it, and verify `md5sum` or `SHA256SUMS`.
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
