# M5 Ultra · Z V261226

**Pre-built Z ROM for Shanling M5 Ultra.** Keeps the stock kernel and player binary unchanged.

> [!WARNING]
> **Shanling M5 Ultra (`Shanling M5 Ultra`) is NOT Shanling M5 Ultra 10th Anniversary.** Never flash this ROM onto a Shanling M5 Ultra 10th Anniversary.
>
> **Untested on physical M5 Ultra hardware:** This build is verified offline via static binary checks and QEMU userspace emulation only. Flash at your own risk; see [disclaimer](../../README.md#disclaimer).

## Features and screenshots

**All features, controls, and screenshots are shared with M5 Ultra 10th.** See the [unified Z V261226 release guide](../../m5u10/V261226/README.md#features).

The only firmware calibration difference is the AK4191 Low-Gain volume floor (`-93.5 dB` at step 1, vs `-92 dB` on M5 Ultra 10th):

| M5 Ultra low-gain curve (wheel 1–10) |
| :---: |
| <img src="screenshots/volume_taper_curve.png" alt="M5 Ultra low-gain volume taper curves (wheel 1-10)" width="480"> |

## Base stock ROM

| Field | Value |
| --- | --- |
| Model | `Shanling M5 Ultra` |
| Stock version | `V3.15` |
| Size | 56,555,520 bytes |
| MD5 | `a44d08d83db6865b763e944eca8e275e` |
| SHA-256 | `aebd549fe386033914adadefa2b46d2444760cc20b79bf1cf17a14d941f5726b` |

## Files and checksums

| File | Size | Checksum |
| --- | ---: | --- |
| `update.bin` | 57,231,360 bytes | MD5: `2e9281a9a174a81b69fb5e7d233db490`<br>SHA-256: `fdc567e142907ccc07b667841f772f3afdc24642de0875504c2ccbca7e705802` |
| [md5sum](md5sum) | 45 bytes | MD5 file |
| [SHA256SUMS](SHA256SUMS) | 77 bytes | SHA-256 file |

## Verify and install

Check the file before flashing:

```sh
md5sum -c md5sum
sha256sum -c SHA256SUMS
```

1. Copy `update.bin` to the TF card root.
2. Charge the player and insert the card.
3. Open System Setting → System Update → TF card update.
4. Wait for reboot, then check System Setting → About for `Z V261226`.
