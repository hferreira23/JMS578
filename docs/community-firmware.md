# Community-sourced firmware

The images described here were collected from two public community posts.
They are not vendor releases with release notes, and this collection has
**not flashed or hardware-tested any of them**.

Each section keeps three kinds of information apart:

- **Source claims**: what the original poster says. These are self-reported
  and unverified.
- **Local inspection**: what the bytes of the image show. NVRAM fields are
  decoded with the map in
  [Firmware layout and configuration](firmware-layout-and-configuration.md#selected-nvram-fields).
  That map is reverse-engineered, and firmware code can interpret the same
  NVRAM differently.
- **Caveats**: where a source's procedure conflicts with this collection's
  [backup and flashing guide](flashing-and-backup.md).

"Code section" below means image range `0x0400–0xC3F7`. Two images with an
identical code section run the same executable code, whatever their
filenames say.

## ADATA HM800 image (Winraid)

| | |
| --- | --- |
| File | `JMS578-AdataHM800.bin` (50,688 B) |
| Source | [JMS578 USB to SATA firmware update: remove UASP and enable TRIM](https://winraid.level1techs.com/t/jms578-usb-to-sata-firmware-update-remove-uasp-and-enables-trim/98621), Winraid forum, posted by `boombastik` on 25 December 2023 |
| Bundle | Attachment `JMS578 Update.zip`: this image, `FwUpdateTool_v1_19_16_24.exe` (byte-identical to the copy already in this collection), and `FwUpdateTool.ini` (archived here as [`updater-config/FwUpdateTool-561Series-1058-0A10.ini`](../updater-config/FwUpdateTool-561Series-1058-0A10.ini)) |

### Source claims

The poster says the image is used on an **ADATA HM800** enclosure. The
problem it addresses: the JMS578 "has problems to work reliably with uasp and
trim at the same time". The poster says this is worse on a Fresco Logic
FL1100 USB 3.0 host controller under Windows 10/11.

According to the post, the firmware:

1. disables UASP;
2. supports TRIM for SSDs, including manual TRIM from Windows' drive
   optimizer;
3. enables controller power saving, so the controller deactivates after a
   period of inactivity "without creation of problems".

The thread has no replies, so there are no independent success or failure
reports.

### Local inspection

| Field | Value | Notes |
| --- | --- | --- |
| USB VID:PID (`0xC400`) | `125f:a37a` | `125f` is ADATA's vendor ID, not JMicron's `152d`. Host drivers and quirks keyed on `152d:0578`, such as `usb-storage.quirks=152d:0578:u`, will **not** match. |
| `0xC4E7` transport bitmap | `82` | BOT bit set, **UAS bit clear**. This is consistent with "disables UASP". |
| `0xC4F2` power bitmap | `38` | Idle-power-saving bit set. |
| `0xC4F6–0xC4F7` idle timer | `00 B4` = 180 s | Consistent with "enables power saving". |
| `0xC4F3` feature bitmap | `C7` | UNMAP gate (bit 6) set. Bits 1 and 2 differ from Hardkernel's `C1`; their meaning is unknown. |
| Code section | Unique | Not byte-identical to any other image in this collection. It has not been checked for the [ATA-major-version TRIM gate](experimental-ata8-trim.md). |

### Procedure in the post (condensed)

1. Connect the enclosure with a drive inside and open the update tool.
2. Tick **RD Version**, then **Erase All Flash Only**, and click **Run**.
3. When prompted, remove the enclosure's power, reconnect it, and wait about
   10 seconds.
4. Untick the erase option and choose this image with **Load File**.
5. Make sure **Include JMS577 NVRAM** is **ticked**, then click **Run**.
6. After a successful update, remove power again.

### Caveats

- The post has no backup step. Take and compare two backups first, as
  described in the [backup guide](flashing-and-backup.md#3-back-up-twice-before-changing-anything).
- With **Include JMS577 NVRAM** ticked, the tool writes this image's NVRAM:
  the ADATA USB identity, UAS disabled, and a 180-second idle timer. On a
  non-ADATA enclosure, that replaces the enclosure's own identity and
  settings.
- This collection's guide advises against using **Erase All Flash Only** as a
  routine step. After an erase, the only route back is a working flash or a
  hardware recovery.

## Crystal enclosure PPE image (russinnes)

| | |
| --- | --- |
| Files | `JMS578_PPE_v124.01.00.02.bin` (50,688 B) and the [bundled notes](jms578-ppe-v124-notes.md) |
| Source | [russinnes/jMicron-JMS578-Firmware-Linux](https://github.com/russinnes/jMicron-JMS578-Firmware-Linux), folder `JMicron JMS578 Sata Crystal Enclosure FWUpdate` |
| Bundle | This image and notes, `FwUpdateTool_v1_19_16_24.exe` (byte-identical to the existing copy), `FwUpdateTool.ini` (byte-identical to the HM800 bundle's; archived here as [`updater-config/FwUpdateTool-561Series-1058-0A10.ini`](../updater-config/FwUpdateTool-561Series-1058-0A10.ini)), and an `Other Firmwares` folder ([below](#other-firmwares-folder)) |

The upstream repository carries a GPL-3.0 `LICENSE`. It re-hosts vendor
firmware and tools, and that licence does not grant rights to JMicron's
binaries. The licence file is not copied here.

### Source claims

The upstream README says JMS578 USB 3.0 docks "have some issues with USB3
commands in Linux, resulting in poor performance, disconnects, errors etc."
It refers to [Ralim's JMS578 article](https://ralimtek.com/posts/2021/jms578/).

Its procedure has two goals:

- reset all configuration memory to blank, so the bridge runs on defaults;
- flash a firmware that defaults to sane values with auto-sleep **off**
  (some firmwares default to 10 minutes).

The README lists these expected results:

- no automatic power-off;
- the drive's correct model number;
- a valid, unique serial number (the author notes it is "not always correct");
- otherwise normal enclosure behaviour.

The bundled notes come from a different poster, who flashed a Crystal slim
USB 3.0 case. Their goal was to stop drive spin-down, which a Nintendo Wii
could not recover from. They describe this image as a "PPE (PowerPlus)"
firmware, "not the latest" but the one that worked best for them.

### Local inspection

| Field | Value | Notes |
| --- | --- | --- |
| USB VID:PID | `152d:0578` | Generic JMicron identity. |
| `0xC4E7` transport bitmap | `C2` | BOT and UAS bits set. |
| `0xC4F2` power bitmap / idle timer | `38` / 180 s | Idle power saving bit set and 180 s idle timer configured in this image's NVRAM block (runtime interpretation by this firmware is unverified). |
| NVRAM block | Byte-identical to `JMS578_STD_v00.01.00.03_SelfPower.bin`'s | |
| Code section | Unique | |

### Caveats: the two NVRAM instructions conflict

| Source | Erase first? | Include JMS577 NVRAM |
| --- | --- | --- |
| Upstream README | Yes, **Erase All Flash Only**, then power-cycle | **Untick** (the tool ticks it automatically) |
| [Bundled notes](jms578-ppe-v124-notes.md) | No | **Tick** |

These instructions conflict, and the actual spin-down behavior of this image is
uncertain:

- The upstream README claims that erasing flash and leaving NVRAM blank yields
  "no auto power-off" from firmware defaults, but those fallback defaults have
  not been verified here.
- The bundled notes recommend ticking **Include JMS577 NVRAM**—which writes
  the image's NVRAM block containing idle power saving enabled (`0xC4F2=38`)
  and a configured 180-second idle timer (`0xC4F6–0xC4F7=00 B4`)—yet still
  reports that spin-down stopped on the poster's enclosure.
- Because `JMS578_PPE_v124.01.00.02.bin` has not been disassembled or
  hardware-tested here, it is unknown whether this firmware honors, overrides,
  or ignores the configured NVRAM idle timer, or how it behaves when NVRAM is
  left blank.

Decide deliberately whether to program NVRAM, and verify actual spin-down
behavior after a cold power-cycle.

The README's recovery section describes shorting the SPI flash's MISO pin to
ground at power-up, which forces a boot-ROM start so the flash can be erased.
The author says they are "not 1000% on this". This collection's guide
[cautions against generic pin-shorting](flashing-and-backup.md#rollback-and-recovery)
without the chip's datasheet and board details.

## Other Firmwares folder

These images came from the same russinnes bundle. They have no release notes;
the facts below come from filenames and local inspection only.

| File | Local inspection |
| --- | --- |
| `BIN-16005 JMS578_STD_v00.04.00.05_Bus Power + ODD-20170324.bin` | Code section **identical to `JMS578-v0.1.0.5.bin`**. Headers and NVRAM differ: `C4E7=C7`, `C4F2=78`, 180 s idle timer. |
| `JMS578_46.01.00.01_NVRAM.BIN` | Despite the name, a full 50,688-byte image with a unique code section. Toshiba-branded NVRAM: manufacturer `TOSHIBA`, product `External USB 3.0`, INQUIRY `TO External USB 3.0`, serial `2015033100069`, 1,800 s idle timer. The VID:PID field reads `0080:a001`, which is not Toshiba's registered VID `0480`, so that decode is uncertain. Treat it as vendor-specific. |
| `JMS578_Beihuan_v68.01.00.02.bin` | Unique code section. `C4E7=40`: BOT bit clear, UAS bit set. 180 s idle timer. |
| `JMS578_Powerplus_v108.01.00.01_Bus Power.bin` | Unique code section. It is **not** the same code as the PPE v124 image. `C4E7=43`: BOT bit clear. 180 s idle timer. |
| `JMS578_STD_v00.02.00.02_BUSPower.bin` | Unique code section. NVRAM identical to `v00.02.00.03`'s. 180 s idle timer. |
| `JMS578_STD_v00.02.00.03_BUSPower.BIN` | Headers and code section **identical to `JMS578_STD_v00.01.00.03_SelfPower.bin`**. Only the NVRAM block differs. The higher version in the filename does not reflect a different code build. |
| `JMS578_STD_v00.04.00.07 Original da Case - Backup.bin` | A backup from one user's enclosure ("Original da Case" is Portuguese for "the case's original"). Unique code section. Product `External Disk 3.0`, INQUIRY `JMicron Tech`, device-specific serial `0000000045A9`, 1,800 s idle timer. |
| `JMS578_v255.01.00.01_beta.bin` | Unique code section. `C4E7=C6`, `C4F3=C9`, 600 s idle timer. |

Upstream also has five copies of the v255 beta, named `ACASIS`, `ACASIS B`,
`HTS`, `KESU USB 3.0` and `USB móvel HGST G-DRIVE`. All five are
byte-identical to `JMS578_v255.01.00.01_beta.bin`: the enclosure names do not
indicate tailored builds. They are not duplicated here.

The folder's other five images are byte-identical to files already in this
collection: `JMS578-Hardkenel-Release-v173.01.00.02-20190306.bin`,
`JMS578-v0.1.0.5.bin`, `JMS578_Hardkernel_v173.01.00.01.bin`,
`JMS578_STD_v00.01.00.03_SelfPower.bin` and
`JMS578_STD_v00.04.01.04_Self Power + ODD.bin`.

## Archived updater configuration

Both community bundles (the Winraid ADATA HM800 attachment and the russinnes
Crystal enclosure folder) ship the exact same 207-byte CRLF `FwUpdateTool.ini`
next to `FwUpdateTool_v1_19_16_24.exe`. In this repository it is archived at
[`updater-config/FwUpdateTool-561Series-1058-0A10.ini`](../updater-config/FwUpdateTool-561Series-1058-0A10.ini)
with its original CRLF bytes preserved verbatim (protected from Git
line-ending normalization by `.gitattributes`) and tracked in `SHA256SUMS`.

It sets the window caption `JM2033x FW Update Utility`, a `561Series` VID/PID
of `1058:0A10` (Western Digital's vendor ID), a placeholder serial number, and
`ChipReset=0`. The section names refer to the JMS561 family, and its effect on
JMS578 updates has not been established. Keeping it in a dedicated archive
directory under a scoped filename isolates `FwUpdateTool_v1_19_16_24.exe` at
the repository root so the Windows updater will not automatically pick up an
unrelated `561Series` configuration file.
