# Windows: select BOT instead of UAS without flashing

Some JMS578 enclosures stall on Windows under sustained load when the bridge is
bound to UAS (`uaspstor.sys`). This guide documents a **host-side** workaround
that makes Windows use Bulk-Only Transport (BOT, `usbstor.sys`) for one exact
device without changing the bridge firmware or NVRAM. Try it before flashing an
image only to disable UAS.

Source, utility, and full evidence:
[suherblyat/JMS578-UASP-Windows-Fix](https://github.com/suherblyat/JMS578-UASP-Windows-Fix)
(MIT). Nothing from that project is vendored into this repository.

## Symptoms it targets

- Copies freeze at 0 B/s for tens of seconds or longer; the drive may
  disconnect or refuse safe removal.
- The System event log shows `uaspstor` Event 129 (*Reset to device ... was
  issued*), often every 16 s during a hang, together with `disk` Event 153 and
  `Ntfs` Event 50/140 (*Delayed Write Failed*).
- The device's hardware ID starts with `USB\VID_152D&PID_0578`.

Files written during such a stall can keep their size and timestamps but
contain only zero bytes. After past stalls, verify recently copied files
against their source.

## Mechanism

Windows' USB hub driver (`usbhub3.sys`) chooses between the bridge's BOT
alternate setting (class 08/06/50) and its UAS alternate setting (08/06/62).
It skips UAS when Kernel Shim Engine (KSE) device flag bit 21 (`0x200000`) is
set for the device. The kernel reads per-device KSE flags from the registry
before its shipped database (`drvmain.sdb`):

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Compatibility\Device\USB:USB!VID_152D&PID_0578&REV_<rev>
    USB   REG_QWORD   existing value OR 0x200000
```

`<rev>` is the four-digit hexadecimal `REV_xxxx` from the device's hardware ID
(Device Manager > the drive's USB device > Details > Hardware Ids). The flag is
read at enumeration, so the drive must be reconnected. Windows then binds the
inbox, Microsoft-signed `usbstor.sys`, and the link stays at SuperSpeed.
Removing the bit (or the key, if it held nothing else) restores UAS.

Microsoft's own `drvmain.sdb` applies the same `0x200000` value to other USB 3
storage devices (for example `059B:0071` and `059F:1046 REV_3468`). The bit
itself is undocumented. Its meaning was inferred from static analysis of
`usbhub3.sys` and `ntoskrnl.exe` 10.0.26100.10248 with public symbols, and it
may change in future Windows builds.

Device Manager cannot make this switch: `usbstor.inf` is excluded from manual
selection and matches only the `Prot_50` compatible ID, which a UAS-enumerated
device does not expose.

## Compared with firmware or NVRAM changes

| | Host-side KSE flag | Firmware / NVRAM UAS bit |
| --- | --- | --- |
| Scope | One Windows installation, one VID/PID/REV | The enclosure, on every host |
| Bridge flash written | No | Yes |
| Undo | Remove the bit and reconnect | Requires a verified backup and a working updater |
| Other operating systems | Not affected | Affected |
| Per-computer setup | Needed on each Windows PC | Not needed |

Firmware changes remain the only route for enclosures used mainly on Linux or
macOS, or for features such as TRIM. On Linux, the usb-storage `quirks` option
already selects BOT from the host side.

## Tested and untested

| Item | Status |
| --- | --- |
| JMS578 `152D:0578`, `REV_1405` (Intenso Memory Center 8 TB, WD80EAAZ) | Tested |
| Windows 11 build 26300.10251 (`usbhub3.sys` 10.0.26100.10248), Intel xHCI | Tested |
| Other JMS578 revisions | Untested. The same mechanism is expected to apply. |
| Windows 10 and earlier Windows 11 builds | Untested |
| Other UAS bridges with a BOT alternate setting | Untested; the mechanism is generic to `usbhub3` |

Reported results on the tested device: 0 `uaspstor` 129, `disk` 153, or `Ntfs`
50 events after the change (previously about 2,900 resets per day under load);
about 233 MB/s sequential read and write; 206,144 files from a 618 GB real-data
copy verified identical by SHA-256 after a physical reconnect.

## Limitations

- BOT carries one command at a time. A single hard disk shows no measurable
  loss; random I/O on an SSD may be slower.
- It does not fix a failing disk, cable, underpowered port, or hub.
- It does not repair data damaged by stalls that happened before the change.
- It applies only to the Windows installation where it is set.
