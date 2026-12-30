# Changelog

Notable changes to Lazarian. This record follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Historical entries describe private releases.

## [3.0.0] - 2026-12-30

### Added
- Smart local ActionBatch macros: click_element, wait_until_idle and ensure_focus; up to 35 authorized steps; execution and capture timing.
- Optional visual verification with changed, changed_pct and changed_bbox_norm.
- Monitor-power telemetry in ControlStatus.
- PWA v15: offline Wake-on-LAN, owner-controlled auto-dark monitoring, device power lifecycle.
- Caller-process identity checks for REPORT_OPERATOR and RENEW_AUTO_LEASE; mismatches rejected.
- Optional WinRT OCR alongside portable OCR.

### Verification
- Recorded release checks: dotnet build 0W/0E; pytest 41/41 PASS; release verification 6/6 PASS.

## [2.1.0] - 2026-12-30

### Added
- Fourth managed operator slot, for Claude, with a separate interactive indicator.
- PWA v14 dynamic slot names, visibility (👁 / ✕), order (↑ / ↓), DDC/CI monitor control, auto-off guard and passkey-controlled privilege selection.
- Private standalone Windows installer with guided first-run setup wizard.
- Automated UI and release gates including UK/EN layout, DPI, visual rendering and QR-code round-trip tests.

### Changed
- Balanced security hardening: trusted administration and STOP-required changes, enrollment invalidation when leaving STOP, safe restart default and internally controlled owner-pause timer.
- Desktop UI improvements to reduce flicker and rendering artifacts.

### Fixed
- QR-code format accuracy and first-run trusted-client registration.
- Enrollment lifecycle, tunnel mode parsing and approval handling.
- Operator selection and mobile layout/cache behavior.

## [2.0.0] - 2026-12-28

### Added
- Session 0 LazarianGuard Windows service with restricted runtime state.
- WebAuthn passkey PWA, emergency STOP and owner-authorized power controls.
- Interactive-session overlay and owner-priority physical input detection.
- Separate managed operator channels, including observation and control roles.
- Native 2K vision, UI tree, ActionBatch, multi-stroke drawing, screen clips, OCR and Unicode input.

## [1.0.0] - 2026-12-20

### Added
- Initial single-operator desktop automation prototype with basic screen capture and mouse/keyboard control.

[Current release](docs/GITHUB_RELEASE_v3.0.0.md) · [Project story](docs/LAZARIAN_STORY.md)
