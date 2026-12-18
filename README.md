# JMicron JMS578 firmware collection

Archived JMicron USB-to-SATA bridge firmware, Linux/Windows update utilities,
and notes on identifying, backing up, and validating an enclosure.

**Firmware is not interchangeable merely because a device reports
`152d:0578`, contains a `JMS579` header, or has the same version number.**
Board wiring, power management, sector translation, and vendor features can
differ. These files are provided without a compatibility guarantee.

> **Experimental image:** the [ATA8/TRIM patch](docs/experimental-ata8-trim.md)
> is format/checksum-validated but **has not been flashed or hardware-tested**.
> It is not a recommended production update.

## Documentation

- [Backup, flashing, verification, and recovery](docs/flashing-and-backup.md)
- [Firmware layout, multiple banks, and NVRAM settings](docs/firmware-layout-and-configuration.md)
- [Experimental ATA8/TRIM patch: reason, exact changes, and reproduction](docs/experimental-ata8-trim.md)
- [Community-sourced firmware: ADATA HM800, Crystal enclosure PPE, and others](docs/community-firmware.md)
- [Windows: select BOT instead of UAS without flashing](docs/windows-bot-without-flashing.md)

### Contributing

Every change, including a documentation-only PR, must update `AGENTS.md`,
`README.md`, and the relevant guide in `docs/` together. See the
[contribution checklist](docs/contributing.md) for what to include and verify.

## Firmware inventory

Descriptions distinguish known release information from filenames and local
byte comparisons. Missing release notes are not evidence of compatibility.
Version numbers from different firmware families are not directly comparable.

| File | Size | Description / caveats |
| --- | ---: | --- |
| `JMS578-v0.1.0.5.bin` | 50,688 B | Legacy initial Hardkernel release. Predates the later SAT/TRIM fixes; retained for reference. |
| `JMS578_Hardkernel_v173.01.00.01.bin` | 50,688 B | Hardkernel release documented as adding SAT and `fstrim` support. Later superseded by its TRIM-fix release. |
| `JMS578-Hardkenel-Release-v173.01.00.02-20190306.bin` | 50,688 B | Hardkernel release documented as fixing TRIM and supporting ACS-4. Its advertised ATA-major-version gate can still exclude an SSD that supports native TRIM. |
| `v173.1.0.2 with SMART + Serial + Powermode Support.bin` | 50,688 B | Executable code and NVRAM are identical to the preceding Hardkernel release. Only five bank-state metadata/checksum bytes differ; the filename does not represent an additional executable feature patch. |
| `JMS578_STD_v00.01.00.03_SelfPower.bin` | 50,688 B | Older standard self-powered variant. No complete release notes or hardware compatibility matrix are included. |
| `JMS578_STD_v00.04.01.04_Self Power + ODD.bin` | 50,688 B | Standard self-powered / optical-disc-drive variant. Different executable code and configuration from the Hardkernel family; not a universally newer replacement. |
| `JMS579_1031_MyBook.bin` | 50,176 B | My Book-labelled code image without the trailing 512-byte NVRAM block. Board-specific; not a generic JMS578 upgrade. |
| `JMS579_1031_MyBook_EEP.bin` | 50,688 B | Corresponding My Book-labelled image including NVRAM. Do not assume cross-flashing preserves vendor features or data access. |
| `experimental/JMS578-HK173.01.00.02-EXPERIMENTAL-ATA8-TRIM.bin` | 50,688 B | Experimental Hardkernel-based ATA8/TRIM compatibility patch. One executable byte plus regenerated checksums; unchanged NVRAM. **Not hardware-tested.** |

#### Community-sourced images

These come from public community posts, not vendor release pages. Claims are
the posters' own and have not been hardware-tested here. See
[Community-sourced firmware](docs/community-firmware.md) for sources,
procedures, NVRAM decodes, and conflicting instructions.

| File | Size | Description / caveats |
| --- | ---: | --- |
| `JMS578-AdataHM800.bin` | 50,688 B | From an ADATA HM800 enclosure ([Winraid](https://winraid.level1techs.com/t/jms578-usb-to-sata-firmware-update-remove-uasp-and-enables-trim/98621)). Poster claims it disables UASP, supports TRIM, and enables power saving. NVRAM agrees: UAS bit clear, 180 s idle timer. Uses ADATA's USB ID `125f:a37a`, so `152d:0578` host quirks will not match. |
| `JMS578_PPE_v124.01.00.02.bin` | 50,688 B | "PowerPlus" image for a Crystal slim enclosure ([russinnes](https://github.com/russinnes/jMicron-JMS578-Firmware-Linux)), aimed at Linux USB 3.0 errors and unwanted spin-down. The source's README and [bundled notes](docs/jms578-ppe-v124-notes.md) give **opposite** NVRAM instructions. The NVRAM block enables idle power saving with a 180 s timer; actual spin-down behavior is unverified. |
| `JMS578_STD_v00.02.00.02_BUSPower.bin` | 50,688 B | Standard bus-powered variant. Unique code; no release notes. |
| `JMS578_STD_v00.02.00.03_BUSPower.BIN` | 50,688 B | Code and headers identical to `JMS578_STD_v00.01.00.03_SelfPower.bin`; only NVRAM differs. Not a newer code build. |
| `BIN-16005 JMS578_STD_v00.04.00.05_Bus Power + ODD-20170324.bin` | 50,688 B | Code identical to `JMS578-v0.1.0.5.bin`; headers and NVRAM differ. |
| `JMS578_STD_v00.04.00.07 Original da Case - Backup.bin` | 50,688 B | One user's backup from their own enclosure, including its device-specific serial and 1,800 s idle timer. |
| `JMS578_Powerplus_v108.01.00.01_Bus Power.bin` | 50,688 B | Powerplus bus-powered variant. Different code from the PPE v124 image. |
| `JMS578_Beihuan_v68.01.00.02.bin` | 50,688 B | Beihuan-labelled vendor variant. NVRAM has the BOT bit clear and the UAS bit set. |
| `JMS578_46.01.00.01_NVRAM.BIN` | 50,688 B | Full image despite its name, with Toshiba "External USB 3.0" identity in NVRAM. Vendor-specific. |
| `JMS578_v255.01.00.01_beta.bin` | 50,688 B | Beta image. Upstream's ACASIS, HTS, KESU, and HGST G-DRIVE-named copies are byte-identical, so they are not duplicated here. |

Many full vendor images contain a 50,176-byte code/metadata section followed
by 512 bytes of NVRAM. A matching size or a `JMicron JMS579` string is **not**
a sufficient compatibility check.

### Verify downloaded files

From the repository root:

```sh
sha256sum --check SHA256SUMS
```

The manifest covers the firmware, bundled update utilities, and the archived
updater configuration. These hashes identify the files in this collection; they
are not vendor signatures and do not establish that a firmware is appropriate
for a particular enclosure.

## Included utilities

| File | Platform | Purpose |
| --- | --- | --- |
| `JMS578FwUpdate` | Linux, 32-bit ARM hard-float | Bundled current vendor updater: version query, backup, and firmware update. |
| `JMS578FwUpdate.v1.00` | Linux, 32-bit ARM | Older vendor updater, retained for reference. Do not assume identical behavior or options. |
| `FwUpdateTool_v1_19_16_24.exe` | Windows | Vendor GUI with backup-only and firmware-update options. |
| `updater-config/FwUpdateTool-561Series-1058-0A10.ini` | Windows (archived) | Originally shipped as `FwUpdateTool.ini` next to the GUI in both community bundles. Kept separately to avoid accidental loading by the updater. Its sections refer to a JMS561-family `1058:0A10` device and [its effect on JMS578 updates is unknown](docs/community-firmware.md#archived-updater-configuration). |

The ARM tools are **not native x86-64 or native AArch64 executables**.
An ARM64 Linux system needs compatible 32-bit userspace/kernel support.
Do not assume emulation provides reliable SCSI passthrough.

The collection also references the independent open-source
[jms578flash](https://github.com/BertoldVdb/jms578flash) project. It is not
bundled here, and its ROM-dump operation is **destructive**; see the
[backup guide](docs/flashing-and-backup.md#other-tools).

## Before doing anything

1. Back up the **data** separately from the bridge firmware.
2. Identify the enclosure, bridge, SSD/HDD model, and correct device path.
3. Do maintenance from another boot device. Unmount the target and stop
   applications, swap, RAID, LVM, or encryption mappings using it.
4. Take two firmware backups and compare them. Keep copies off the target drive.
5. Verify the exact image, its configuration, and the recovery procedure.
6. Use stable power and avoid hubs or unreliable cables during an update.

**Do not update a bridge carrying a live root filesystem. Do not write these
files to an SSD with `dd`, and never use `blkdiscard` as a TRIM test on a disk
containing data.** A bridge update is a vendor operation, not disk imaging.

See the [step-by-step guide](docs/flashing-and-backup.md) before running an
updater. Downloading this repository does not execute or install anything.

## TRIM, UAS, and Linux

These are separate concerns:

- An SSD can support ATA TRIM while its USB bridge does not expose SCSI UNMAP.
- A bridge can expose UNMAP while Linux leaves discard disabled.
- UAS can be enabled in NVRAM while a host quirk deliberately selects BOT.
- TRIM can work over BOT with suitable firmware; enabling UAS is not a
  prerequisite.
- On Windows, a per-device registry flag can make the hub driver select BOT
  for one VID/PID/REV without touching the firmware. If the goal is only to
  stop `uaspstor` Event 129 stalls, see
  [Windows: select BOT instead of UAS without flashing](docs/windows-bot-without-flashing.md)
  before flashing an image.

Start with read-only checks:

```sh
lsusb -t
lsblk -D /dev/sdX
sudo smartctl -i -d sat /dev/sdX
sudo sg_vpd -p bl /dev/sdX
sudo sg_vpd -p lbpv /dev/sdX
```

Do not force `provisioning_mode=unmap` just because the SSD supports TRIM.
Validate what the bridge advertises and how actual commands behave.
`fstrim` can return success with **zero bytes trimmed** while the kernel logs
rejected DISCARD commands; check both output and logs.

## Sources and ownership

- [Hardkernel/ODROID updater instructions and release history](https://wiki.odroid.com/odroid-xu4/software/jms578_fw_update)
- [BertoldVdb/jms578flash](https://github.com/BertoldVdb/jms578flash):
  image format, checksums, and an independent updater
- [JMS57x configuration notes and corrections](https://helmet.kafuka.org/bboard/thread.php?id=259)
- [NVRAM mapping and enclosure experiments](https://github.com/derexiaon/adata-hd710pro-trim-uas)
- [Ralim's JMS578 article](https://ralimtek.com/posts/2021/jms578/)
- [Winraid: JMS578 firmware update to remove UASP and enable TRIM](https://winraid.level1techs.com/t/jms578-usb-to-sata-firmware-update-remove-uasp-and-enables-trim/98621):
  source of the ADATA HM800 image
- [russinnes/jMicron-JMS578-Firmware-Linux](https://github.com/russinnes/jMicron-JMS578-Firmware-Linux):
  source of the Crystal enclosure PPE image and the other community images

Firmware and vendor utilities remain the property of their respective owners.
This collection does not grant a new license to those binaries. Preserve
upstream notices and check applicable redistribution terms before republishing.
