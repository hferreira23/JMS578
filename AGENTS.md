# Working on the JMS578 firmware collection

Start with [README.md](README.md) for the firmware inventory, updater platforms,
and compatibility warnings. This repository archives USB-to-SATA bridge firmware,
vendor utilities, and analysis. Routine work is offline and requires no build
or attached hardware.

## Required documentation updates for every change

Every repository change and pull request must include corresponding updates
to all three documentation areas in the same change set:

- `AGENTS.md`: update the guidance, repository map, or validation steps that
  future agents need for the change.
- `README.md`: update the user-facing overview, inventory, links, or caveats.
- `docs/`: update the relevant guide or add one if no existing guide fits.

This requirement also applies to documentation-only changes. Before committing,
opening or updating a PR, or handing off local work, review the complete diff
against the base, including new files. Confirm that all three areas reflect the
change and verify their links. If any update is missing, complete it before
handoff. When reviewing a PR, flag missing updates as a merge blocker.

## Find the right reference

- [Firmware layout](docs/firmware-layout-and-configuration.md): image offsets,
  physical flash banks, checksums, and reverse-engineered NVRAM fields.
- [Community firmware](docs/community-firmware.md): provenance, byte comparisons,
  and conflicting reports about power management and flashing options.
- [Backup and recovery](docs/flashing-and-backup.md): device identification,
  backup verification, and precautions before any hardware work.
- [Experimental ATA8/TRIM patch](docs/experimental-ata8-trim.md): exact base
  hash, offline reproduction recipe, and validation evidence in `experimental/`.
  The patch reports the same version as its base and has not been hardware-tested.
- [Windows BOT without flashing](docs/windows-bot-without-flashing.md): host-side
  KSE registry flag that makes Windows use BOT instead of UAS for one exact
  VID/PID/REV. It links to an external project and adds no binaries, scripts,
  or `SHA256SUMS` entries. Keep its tested/untested table separate from
  firmware claims, and suggest it before flashing when the only goal is to
  disable UAS on Windows.

## Keep hardware safe

Do not run bundled updaters, access raw devices, erase flash, or issue discard
commands as part of repository validation. Hardware work requires an explicit
request, a confirmed target, verified backups, and a recovery plan. Never write
a bridge image to the attached drive with `dd`.

## Maintain the collection

- Preserve original artifacts byte for byte. Quote paths and respect case,
  spaces, and historical spellings such as `Hardkenel`. Keep derived images
  separate from originals and document the base hash and exact changes.
- Keep archived INIs in `updater-config/` under descriptive names. Leave
  `FwUpdateTool.ini` out of the root beside the Windows updater. The scoped
  `.gitattributes` rule preserves original line endings.
- When adding or moving an artifact, update the README inventory, relevant
  guides, and `SHA256SUMS` together. Record the source and distinguish poster
  claims, local byte inspection, and observed hardware behavior.
- Compare headers, code, and NVRAM separately. For the documented 50,688-byte
  format, code and associated data occupy `0x0400–0xC3F7` and NVRAM starts at
  `0xC400`. Check the format first: some images omit NVRAM. Matching versions,
  USB IDs, or code bytes alone cannot establish compatibility.

## Validate from the repository root

```sh
git status --short
sha256sum --check SHA256SUMS
git diff --check
```

Investigate mismatches before changing a digest. Check the source bytes, path,
and Git line-ending conversion. A passing manifest verifies listed files only;
check that new firmware, utilities, and updater configurations are listed and
that Markdown links still resolve. Report offline checks separately from any
hardware results.
