# Lazarian v3.0.0 — Delegate Windows Work in Natural Language

**Release date: 30 December 2026.** Lazarian v3.0.0 develops the multi-AI desktop platform through smart local ActionBatch macros, visual verification and a richer owner-controlled mobile remote.

## Highlights

- **ActionBatch v3.0:** up to 35 steps; `click_element`, `wait_until_idle` and `ensure_focus` for authorized tasks. `verify_change` reports before/after visual difference, changed percentage and bounding region; timing includes local execution, capture and individual steps.
- **PWA v15:** hardware DDC/CI monitor power controls («Вимкнути / Увімкнути монітори»), an auto-off guard and optional «Авто-темні монітори при роботі ШІ» setting that disarms on physical input; offline Wake-on-LAN where supported.
- **Owner-controlled privileges and slots:** passkey-protected privilege selection, slot rename, reorder ↑ / ↓ and visibility 👁 / ✕.
- **Security and telemetry:** ControlStatus includes monitor power state; REPORT_OPERATOR and RENEW_AUTO_LEASE verify caller process identity and reject mismatches (OPERATOR_IDENTITY_MISMATCH).
- **OCR:** optional WinRT OCR alongside portable Tesseract.

## Private release artifact and checksum

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| `LazarianSetup-3.0.0.exe` | 149.48 MB | `624bf5a723f08ec59d534d681e1b2d2ae7a6f0fc3eb00214ff4ce7689848cb03` |

The installer and checksum file are distributed privately, not attached to this repository. This hash is published for verification of a separately obtained, authorized artifact. It is the maintainer-supplied release fingerprint; this documentation does not confer trust or permission to install.

## Verification summary

| Private release check | Recorded result |
| --- | --- |
| `dotnet build` | 0 warnings, 0 errors |
| Desktop self-test | PASS (UK/EN, 100%, 125%, 150% DPI) |
| `verify_release.py` | 6/6 PASS (release structure, portability and OCR checks) |
| `pytest` | 41/41 PASS |

The results are taken from the maintainer's release record. Source and binary artifacts remain private. See [historical live QA v2.1.0](QA_MATRIX_v2.1.0.md) for detailed scenarios and limitations.

[README](../README.md) · [Changelog](../CHANGELOG.md) · [Security](../SECURITY.md)
