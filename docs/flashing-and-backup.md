# Backup, flashing, and recovery

**There is no universal safe firmware for every JMS578-labelled adapter.**
Read the [inventory](../README.md#firmware-inventory), identify the hardware,
and have a recovery plan before writing anything.

The commands below are examples for a maintenance environment.
`/dev/sdX` is a placeholder for the **whole device**, not a partition. Replace
it only after checking the attached drive's model and serial number.

## 1. Prepare and identify

Boot from another device. Back up the data elsewhere, stop services using the
target, disable any target-backed swap, and unmount every target partition.
Deactivate target-backed storage mappings as appropriate for the system.
Do not proceed if the target still supplies the running root filesystem.

Use read-only checks:

```sh
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,MOUNTPOINTS
findmnt /
swapon --show
lsusb
lsusb -t
sudo smartctl -i -d sat /dev/sdX
```

Record the bridge identity separately from the drive identity. USB descriptors
can be generic or configurable. An SSD's firmware version reported by
`smartctl` is not the USB bridge firmware version.

The bridge commonly needs an attached SATA drive to enumerate. For first
testing an unfamiliar firmware, use an expendable drive with no valuable data.
Keep stable power throughout the operation.

## 2. Choose a compatible tool

### Linux ARM

Inspect the bundled binary's architecture before executing it:

```sh
file ./JMS578FwUpdate
chmod u+x ./JMS578FwUpdate
./JMS578FwUpdate -v
sudo ./JMS578FwUpdate -d /dev/sdX -v
```

The first version command identifies the updater; the second identifies the
bridge. The bundled tool is a statically linked 32-bit ARM hard-float
executable. Native x86-64 Linux cannot run it directly. ARM64 systems need
32-bit execution support; do not assume every ARM64 distribution provides it.

An execution-format error is not a reason to try a different firmware.
Use a supported host/tool instead. The repository does not qualify QEMU or
Wine for device-programming passthrough.

### Windows

Run `FwUpdateTool_v1_19_16_24.exe` as administrator, with only the intended
enclosure connected where practical. Match the selected disk to its model,
capacity, and device information before each operation.

The documented workflow uses the **RD Version** checkbox to reveal the
backup/update controls. Labels can vary between utility releases.

No `FwUpdateTool.ini` is kept next to `FwUpdateTool_v1_19_16_24.exe` at the
repository root. The `561Series` (`1058:0A10`) INI shipped in the community
bundles is archived separately at
[`updater-config/FwUpdateTool-561Series-1058-0A10.ini`](../updater-config/FwUpdateTool-561Series-1058-0A10.ini)
so the Windows updater does not inadvertently load it; see
[Archived updater configuration](community-firmware.md#archived-updater-configuration).

## 3. Back up twice before changing anything

Store backups on another filesystem and keep an additional offline copy.
Use unique filenames: vendor tools can overwrite existing files.

### Windows: explicit backup-only mode

1. Enable **RD Version**.
2. Select **Backup Old Firmware Only**.
3. Choose a backup filename and run the backup.
4. Repeat with a second filename.
5. Compare both files and record their hashes.
6. Check that they are plausible images, not all zeroes or all `FF`.

The full vendor format used by many images in this repository is 50,688 bytes.
Do not truncate an unfamiliar backup to that size: other bridge generations,
firmware variants, and physical flash dumps can use different layouts.

### Linux: bundled updater backup behavior

For the bundled current `JMS578FwUpdate` binary:

```sh
sudo ./JMS578FwUpdate -d /dev/sdX -b /path/on/other/disk/bridge-backup-1.bin
sudo ./JMS578FwUpdate -d /dev/sdX -b /path/on/other/disk/bridge-backup-2.bin
```

**Important implementation quirk:** the bundled tool backs up before entering
its update-file phase. With `-b` but no `-f`, it can successfully write the
backup and then report an error opening the unspecified firmware file.
This behavior was checked in the bundled binary's control flow; it is not
an endorsement of assuming that any error means success.

Check the actual files, their size, and their contents:

```sh
cmp /path/on/other/disk/bridge-backup-1.bin /path/on/other/disk/bridge-backup-2.bin
wc -c /path/on/other/disk/bridge-backup-1.bin
sha256sum /path/on/other/disk/bridge-backup-1.bin /path/on/other/disk/bridge-backup-2.bin
```

Do not rely solely on the updater's exit status or a success message.
If the files are missing, differ unexpectedly, or do not validate, stop.
**Never add `-f` merely to suppress a backup-only error:** that requests an
actual firmware update.

The older `JMS578FwUpdate.v1.00` is not assumed to have identical behavior.
If backup-only behavior is uncertain, use the Windows backup-only option
or review a suitable independent tool.

### Active image versus raw flash

Some bridges retain multiple firmware banks. A physical read of only the
first 64 KiB can capture an **inactive** image, even when that image has valid
checksums and a recognizable version.

The bundled updater's logical backup path uses SCSI READ BUFFER for the
selected firmware and appends shared NVRAM. A physical SPI backup is a
different artifact. When using a raw dumper, establish the chip capacity,
bank layout, and active bank; do not assume the first image is active.

Keep the complete original captures. A raw SPI dump is not interchangeable
with the vendor-format `.bin` passed to the updater.

## 4. Choose and verify the image

From the repository root:

```sh
sha256sum --check SHA256SUMS
```

Read the specific image's notes. Review NVRAM settings, including USB identity,
power management, BOT/UAS, and sector emulation. Changing logical sector
presentation can make an existing partition table appear invalid.

The [experimental ATA8/TRIM image](experimental-ata8-trim.md) has not been
hardware-tested. Do not select it merely because the regular image lacks TRIM.

## 5. Flash only during an offline maintenance window

### Linux ARM example

This command **writes bridge firmware**:

```sh
sudo ./JMS578FwUpdate \
  -d /dev/sdX \
  -f ./JMS578-Hardkenel-Release-v173.01.00.02-20190306.bin \
  -b /path/on/other/disk/bridge-before-update.bin
```

Use a verified, appropriate image and a fresh backup filename.
The backup performed by the update command does not replace the two verified
backups taken earlier.

Useful options documented by Hardkernel:

| Option | Meaning / caution |
| --- | --- |
| `-d` | Target whole-device path. Verify it again immediately before updating. |
| `-v` | Updater version, or bridge version when used with `-d`. |
| `-b` | Backup filename. See the backup-only caveat above. |
| `-f` | Firmware file to program. This is a write operation. |
| `-nNV` | Update without the image's NVRAM. Do not assume it preserves settings exactly as intended; review the tool/version behavior. It takes precedence over `-t`. |
| `-t` | Configure idle timeout in minutes as part of an update. `0` is documented as disabling the timer. It is not a standalone runtime setting. |

Avoid changing NVRAM, timeout, and hot-plug options during the same experiment
unless those changes are specifically intended and understood.

### Windows example

1. Select the correct enclosure and verify its identity again.
2. Leave backup-only mode and load the verified `.bin`.
3. Decide whether **Include JMS577 NVRAM** is appropriate for that image and
   board. This checkbox changes what is programmed; it is not cosmetic.
4. Do not select **Erase All Flash Only** as a routine update step.
5. Run the update and wait for programming and verification to finish.

Do not disconnect, reset, or interrupt power during programming. Read the
tool's final result; a failed verification means the device must not return
to production use.

## 6. Cold power-cycle and verify

After a successful update, follow the tool's power-cycle instructions.
With filesystems unmounted, disconnect all power to the bridge, wait, then
reconnect. Self-powered enclosures may remain powered after USB is unplugged.
A host reboot alone may not remove bridge power.

Re-identify the device: Linux `/dev/sdX` names can change on reconnection.

```sh
lsblk -o NAME,MODEL,SERIAL,SIZE,FSTYPE,MOUNTPOINTS
lsusb -t
sudo ./JMS578FwUpdate -d /dev/sdX -v
sudo smartctl -i -d sat /dev/sdX
sudo sg_vpd -p bl /dev/sdX
sudo sg_vpd -p lbpv /dev/sdX
lsblk -D /dev/sdX
sudo journalctl -k --since "5 minutes ago"
```

Verify model, capacity, logical sector size, firmware, transport, and logs
before mounting valuable data. A version string alone does not prove that
the selected code or configuration matches the intended image.

For TRIM, check UNMAP capabilities and limits before enabling Linux discard.
Use a disposable filesystem for first validation. Filesystem-managed `fstrim`
only targets free space, but it is still a real storage operation.
Check nonzero trimmed output and kernel logs: exit status zero alone is
insufficient. Zero readback is not a universal requirement because not all
SSDs guarantee zeros after TRIM.

Only after successful validation should periodic trimming be enabled.

## Rollback and recovery

If the bridge still enumerates, use the same offline procedure with **that
enclosure's own verified backup**, followed by a cold power-cycle and complete
verification. Do not substitute an unrelated enclosure's image.

If it no longer enumerates, software rollback may be unavailable. Recovery can
require a board-specific boot-ROM procedure or an external SPI programmer.
Do not follow generic pin-shorting instructions without the correct chip
datasheet and board information. Incorrect wiring can damage hardware.

A firmware file, the enclosure's NVRAM, and a full physical SPI dump are
different recovery resources. Have the appropriate backups before updating.

## Other tools

[BertoldVdb/jms578flash](https://github.com/BertoldVdb/jms578flash) is an
independent open-source option, useful for understanding the image format.
Review its current source and instructions before use:

- **`-dumprom -unsafe` erases flash. It is not a safe backup command.**
- Fast extraction involving a supplied boot ROM can reboot into helper code.
- Flashing can inject SPI helper hooks unless disabled; this changes the code
  and means a whole-image hash may differ from the supplied release.
- A nominally read-only extraction can still manipulate bridge registers.
  Use it offline, not on a live root disk.

This guide does not claim all tool/platform/bridge combinations are tested.
