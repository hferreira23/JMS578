# Contribution checklist

Use this checklist for every repository change and pull request, including
documentation-only edits. Keep all three updates in the same change set.

- [ ] Update [AGENTS.md](../AGENTS.md) with the guidance future agents need
      to maintain or validate the change.
- [ ] Update [README.md](../README.md) so readers can find the change and
      understand its impact.
- [ ] Update the affected guide in `docs/` or create one. Explain the details,
      evidence, and limitations relevant to the change.

For example, when moving a firmware image, update the path conventions in
`AGENTS.md`, the inventory in `README.md`, and any guide that refers to the
image. Update its `SHA256SUMS` path and verify that the digest still matches.

## Before handoff or review

1. Compare the full change set with its base. Include untracked files when
   checking local work. For a PR, review all commits together.
2. Check that the three documentation updates agree and that relative links
   and heading anchors resolve.
3. Run the [offline validation checks](../AGENTS.md#validate-from-the-repository-root)
   and report the results. Flag any missing documentation update as a merge
   blocker.
