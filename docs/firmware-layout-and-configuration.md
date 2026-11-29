# Firmware layout and configuration

The notes here apply to the 50,688-byte vendor-format images examined in this
collection. They are not a universal specification for every JMicron bridge.
Many NVRAM meanings are reverse-engineered and firmware-dependent.

## Vendor-format image

| Image range | Contents |
| --- | --- |
| `0x0000–0x03FF` | Image headers, bank-state metadata, and checksums |
| `0x0400–0xC3F7` | Executable code and associated data |
| `0xC3F8–0xC3FB` | Code checksum |
| `0xC3FC–0xC3FF` | Full-image checksum |
| `0xC400–0xC5FF` | 512-byte NVRAM configuration |

These firmware families use 8051 code. For the examined Hardkernel image,
code address `0x4000` maps to image offset `0x0400`; subtract `0x3C00` from
a code address to obtain its image offset.

The checksum algorithm reverses bytes within each 32-bit input word and uses
specific CRC parameters and metadata compensation. It is **not** equivalent
to applying a default `crc32` command to the whole file.
The upstream [image implementation](https://github.com/BertoldVdb/jms578flash/tree/30a91997f7d3a96b128041dbfa046c8536095887/image)
is the reference used for independent validation.

## Physical flash and multiple banks

The vendor image is not a byte-for-byte physical flash layout. For one
examined layout, a bank's vendor-format code section is reconstructed as:

```text
physical bank + 0x0E00..0x0FFF -> image 0x0000..0x01FF
physical bank + 0x0000..0x01FF -> image 0x0200..0x03FF
physical bank + 0x1000..0xCFFF -> image 0x0400..0xC3FF
```

Two valid firmware banks were observed at physical bases `0x00000` and
`0x10000`. The logical backup interface returned the second bank while the
first retained an older image. Shared NVRAM was at physical
`0x0D000–0x0D1FF`; the corresponding local area in the second bank was erased.

Do not generalize this to every flash chip or bootloader. A first-64-KiB
capture can be incomplete or inactive. Record complete physical captures
separately from selected vendor-format backups.

`0x0207` and `0x03FC–0x03FF` can differ between release files and readbacks
without an executable-code change. Treat these as bank-state
metadata/checksum fields, not a new feature version. Do not infer the complete
boot-selection algorithm from that byte alone.

## Selected NVRAM fields

Offsets below are **vendor-image offsets**, not raw physical addresses.

| Offset | Meaning | Confidence / limitations |
| --- | --- | --- |
| `0xC400–0xC403` | USB VID and PID, little-endian | Observed; changing IDs can alter host driver/quirk matching. |
| `0xC40A` | SCSI identity selection | Firmware-dependent; public notes conflict. Verify actual INQUIRY responses. |
| `0xC40C` | USB manufacturer string descriptor | Compact ASCII storage with a USB-style length/type header. |
| `0xC430` | USB product string descriptor | Same descriptor convention; do not overwrite adjacent fields. |
| `0xC454` | USB serial descriptor | A zero descriptor length is reported to select drive-derived identity on some firmware. |
| `0xC4C8–0xC4CF` | SCSI INQUIRY vendor | Fixed-width, space-padded field. |
| `0xC4D0–0xC4DF` | SCSI INQUIRY product | Fixed-width, space-padded field. |
| `0xC4E7` | Transport/sector feature bitmap | Bit 7 BOT, bit 6 UAS, bit 5 4 KiB logical-sector emulation, per published experiments. |
| `0xC4F2` | Power-management / GPIO bitmap | Bit 3 idle power saving; bit 5 affects LED/GPIO behavior. Board-dependent. |
| `0xC4F3` | Additional firmware features | Bit 6 gates UNMAP in the examined Hardkernel code. Other bits are not fully understood. |
| `0xC4F6–0xC4F7` | Idle timeout in seconds, big-endian | `02 58` is 600 seconds; `0` is documented as no timer. |
| `0xC4FE–0xC4FF` | `JM` marker | Observed configuration signature; do not assume arbitrary edits are valid. |
| `0xC500–0xC5FF` | Additional configuration/data | Meaning not fully established; preserve it. |

The studied firmware does not checksum NVRAM in the same way as its code.
That is not permission to alter unknown bits: the wrong settings can break
enumeration, sector presentation, LEDs, power behavior, or vendor features.

### Hardkernel versus Standard 00.04.01.04 configuration

| Offset | Standard Self Power + ODD | Hardkernel 173.01.00.02 | What changes |
| --- | --- | --- | --- |
| `0xC4E7` | `C6` | `C3` | Bits 2 and 0: meanings unknown. BOT/UAS stay enabled and 4 KiB emulation stays disabled. |
| `0xC4F2` | `28` | `38` | Bit 4: meaning unknown. The documented idle-power and LED-related bits are unchanged. |
| `0xC4F3` | `C9` | `C1` | Bit 3: associated with the ODD-labelled release, but not proven to be an optical-drive switch. The UNMAP gate remains enabled. |

Do not describe those unknown differences as a known performance fix.
Firmware code can interpret identical NVRAM differently.

### UAS and Linux quirks

An enclosure can advertise UAS while Linux intentionally binds `usb-storage`.
For a matching bridge, a boot argument such as
`usb-storage.quirks=152d:0578:u` disables UAS on that host.

Do not remove a working reliability quirk merely to enable TRIM. BOT can carry
UNMAP with suitable firmware. Conversely, enabling a configuration bit does
not add an absent firmware implementation or bypass its drive checks.

## Further reading

- [JMS57x layout notes and corrections](https://helmet.kafuka.org/bboard/thread.php?id=259)
- [NVRAM map and experiments](https://github.com/derexiaon/adata-hd710pro-trim-uas#nvram-map)
- [Exact ATA8/TRIM gate and experimental patch](experimental-ata8-trim.md)
