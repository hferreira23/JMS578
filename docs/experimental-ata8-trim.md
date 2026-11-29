# Experimental ATA8/TRIM compatibility patch

> **Status: image-format and checksum validated; not flashed or hardware-tested.**
> This is a candidate for offline testing, not a proven fix or production release.
> It may expose additional drive/translation incompatibilities.

Image:
[`JMS578-HK173.01.00.02-EXPERIMENTAL-ATA8-TRIM.bin`](../experimental/JMS578-HK173.01.00.02-EXPERIMENTAL-ATA8-TRIM.bin)

Size: **50,688 bytes**, vendor flash format including unchanged NVRAM.

SHA-256:

```text
0b6abf253ae12c2112b070243056c7a883d01f76a7f29552ecdc5f562d216cac
```

Base:
`JMS578-Hardkenel-Release-v173.01.00.02-20190306.bin`.

Base SHA-256:

```text
e815f7176807add17ae0b6b04fd44f9a1de5fc93e956ac61a74ab6a71d71e4b8
```

## Why this patch exists

The examined Hardkernel code enables UNMAP only when:

```c
unmap_enabled =
    (configuration_C4F3 & 0x40) &&
    (identify_word80 & 0xFE00) &&
    (identify_word169 & 0x0001);
```

The word-80 check requires an advertised ACS-2-or-newer major-version bit.
A Kingston `SH103S3240G` with drive firmware `502ABBF0` was observed with:

| IDENTIFY field | Value | Interpretation |
| --- | --- | --- |
| Word 80, major-version mask | `01FC` | Highest advertised major-version bit is ATA8-ACS; the bridge's `FE00` mask gives zero. |
| Word 81, minor revision | `0110` | ACS-2 revision 3, despite the narrower major-version mask. |
| Word 169, native TRIM | `0001` | The drive explicitly advertises native ATA TRIM. |
| Word 69, zero-after-TRIM bit | Clear | Trimmed data is not guaranteed to read as zeros. This is a separate capability. |

Thus native TRIM support alone does not satisfy the bridge's version gate.
The unmodified bridge reported UNMAP unsupported and rejected a
filesystem-managed test with SCSI sense key `05`, ASC/ASCQ `20/00`
(`ILLEGAL REQUEST / INVALID COMMAND OPERATION CODE`).
That test did not validate this patched firmware.

The absence of guaranteed zero-after-TRIM is **not** the blocker: the code
checks that separately after enabling UNMAP.

## Trace and exact code change

These are 8051 code addresses. For this image, image offset equals code address
minus `0x3C00`.

- `5C31–5C38`: load NVRAM feature byte `C4F3` into runtime address `4420`.
- `BB48–BB94`: check configuration, IDENTIFY major version, and native TRIM;
  store the UNMAP-enable flag at `4647`.
- `BB76–BB87`: separately derive zero-after-TRIM reporting from word 69.
- `97BE`, `9863`, and `9CDF`: use the UNMAP flag for VPD B2, VPD B0, and
  READ CAPACITY(16) capability reporting.
- `930C–931E`: reject SCSI UNMAP if the configuration or runtime flag is off;
  otherwise dispatch to the existing implementation at `C923`.

The candidate changes exactly one executable byte:

| Vendor-image offset | Code address | Before | After |
| --- | --- | --- | --- |
| `0x7F54` | `0xBB54` | `FE` | `FF` |

```asm
; Original, at code address BB53
54 FE    ANL A,#0xFE
60 14    JZ 0xBB6B

; Patched: same instruction lengths and branch destination
54 FF    ANL A,#0xFF
60 14    JZ 0xBB6B
```

The effective version mask becomes `FF00` instead of `FE00`. The example
Kingston value now gives `01FC & FF00 = 0100`, so it can reach the existing
native-TRIM check.

This admits qualifying **ATA8 devices generally**, not only the named model.
It does not unconditionally force TRIM, invent zero-return support, change
NVRAM, or replace the UNMAP-to-ATA implementation.

## Checksums and unchanged settings

The one executable-byte edit requires 16 checksum-byte updates:

| Image offset | Field | Patched value |
| --- | --- | --- |
| `0208–020B` | Full-image CRC copy | `598FBFA6` |
| `03FC–03FF` | Metadata CRC | `83EFE714` |
| `C3F8–C3FB` | Code CRC | `459B5545` |
| `C3FC–C3FF` | Full-image CRC | `598FBFA6` |

No other bytes differ from the pristine base.

The complete NVRAM is unchanged. Its SHA-256 is:

```text
105be2b30142085f8ec95d2cb0c9a3398550074dd5e96933e54cfeb60b95c763
```

This retains the base USB identity, BOT/UAS advertisement, sector-emulation
settings, LEDs, TRIM configuration, and configured 600-second idle timeout.
No enclosure-specific settings have been merged into the image.

The firmware still reports **173.1.0.2**. Use the filename, image hash,
and code comparison to identify the patch; a version query cannot distinguish it.

## Reproduce this exact image offline

This fixed-base recipe reproduces the supplied image without external
dependencies or device access. The checksum constants below apply **only**
to the exact pristine base hash; they are not a general checksum-repair method.
It refuses an existing output file.

Run from the repository root:

```sh
python3 - <<'PY'
from hashlib import sha256
from pathlib import Path

source = Path("JMS578-Hardkenel-Release-v173.01.00.02-20190306.bin")
image = bytearray(source.read_bytes())
expected_base = "e815f7176807add17ae0b6b04fd44f9a1de5fc93e956ac61a74ab6a71d71e4b8"
if len(image) != 50688 or sha256(image).hexdigest() != expected_base:
    raise SystemExit("Wrong base image; nothing written")
changes = {
    0x7F54: bytes.fromhex("FF"),
    0x0208: bytes.fromhex("598FBFA6"),
    0x03FC: bytes.fromhex("83EFE714"),
    0xC3F8: bytes.fromhex("459B5545"),
    0xC3FC: bytes.fromhex("598FBFA6"),
}
for offset, replacement in changes.items():
    image[offset:offset + len(replacement)] = replacement
expected_output = "0b6abf253ae12c2112b070243056c7a883d01f76a7f29552ecdc5f562d216cac"
if sha256(image).hexdigest() != expected_output:
    raise SystemExit("Output verification failed; nothing written")
with Path("rebuilt-EXPERIMENTAL-ATA8-TRIM.bin").open("xb") as output:
    output.write(image)
print("Rebuilt image matches the published SHA-256")
PY
```

Changing arbitrary code or using another base requires regenerating checksums
with the actual image algorithm, not copying these constants.

## Validation evidence

The [build report](../experimental/build-report.json),
[upstream validation](../experimental/upstream-validation.json), and
[static semantics checks](../experimental/semantics-validation.json) record:

- Exact source hash, size, and expected patch-site bytes checked.
- All five Python checksum checks pass.
- An edit without checksum repair is rejected.
- Independent validation by the unmodified upstream Go
  [`jms578flash/image` package](https://github.com/BertoldVdb/jms578flash/tree/30a91997f7d3a96b128041dbfa046c8536095887/image)
  passes, and its checksum regeneration matches the supplied image byte-for-byte.
- Exactly one executable byte changes; NVRAM is identical.
- Static enumeration of all 65,536 major-version words confirms the change
  adds only the high-byte `01` version class. Configuration/native-TRIM gates
  remain necessary. This is not full firmware emulation.

The [disassembly excerpt](../experimental/patch-disassembly.txt) shows the
before/after instructions. No private firmware dumps, device serial numbers,
or host diagnostics are included.

## Before any hardware test

Use the [offline backup/flashing procedure](flashing-and-backup.md), an
expendable drive, stable power, and a recovery plan. Do not first-test this on a
bridge supplying a live root filesystem or valuable data.

After a cold power-cycle, verify the selected image, UNMAP advertisement,
reported limits, unchanged logical sector size, and kernel logs. Start with
small filesystem-managed trim operations and allocated integrity guards.
Check actual command acceptance and data integrity, not just `fstrim`'s exit
status. Do not require zero readback from a drive that does not promise it.

Do not enable full-filesystem or scheduled trimming until validation succeeds.
Removing the gate may reveal a second compatibility issue: this image does
**not** establish that the underlying translation is safe for the Kingston.
