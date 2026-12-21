# mac-dual-network-router CI validation

Temporary validation repo: runs the T0 checks for a macOS dual-network
routing tool on a GitHub Actions macOS runner (single NIC).

- Phase 1: mihomo proxy mode — rule matching, process attribution, fail-closed.
- Phase 2: mihomo TUN mode via sudo — utun creation, route takeover,
  process/domain rules, stop-and-restore.

Lane A is the runner's real default interface; lane B is a deliberately
nonexistent interface so B-bound traffic must fail instead of leaking to A.
No secrets, no personal data.

<!-- trigger run -->
<!-- retrigger v2 2026-12-21 21:42 -->
