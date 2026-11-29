# Auto Repeater preparation branch

> [!WARNING]
> **Before transmitting (TX):** check the radio rules for your country, state/province and local area. Make sure the frequency, power, mode and antenna setup are permitted, and obtain any required licence or authorization. You are responsible for lawful operation; this experimental firmware does not guarantee regulatory compliance.

The repeater-only candidate builds and passes software validation on the 1 MiB HackRF One target. A first live hardware confirmation has now been done (see below); the full real-RF test plan in [PR-DRAFT.md](PR-DRAFT.md) is not yet complete, and no upstream issue, message or pull request has been sent. Craig has now asked for this to be prepared for an upstream PR.

- Validated source: `d24764597b3496fafde86f21a911e9c2dc2cbfb6`.
- Firmware identifier: `rpt_d247645`.
- Upstream baseline: `5bc230848cb17c666f34d07b70062bed682da1a2`.
- [Passing build and validation logs](https://github.com/Nhscan/mayhem-firmware-repeater-fork/actions/runs/45519543490).
- [Download unflashed test candidate](https://github.com/Nhscan/mayhem-firmware-repeater-fork/actions/runs/45519543490/artifacts/14980265350) (GitHub sign-in may be required).
- Repo split (2026-11-29): this fork was renamed from the combined repeater+mesh fork to isolate the repeater work for public/PR purposes; the mesh app and combined history were moved to a private repo. A rebuild of the isolated source at `76b601a4460f8bd98aa6e2183bee9b4991cccc19` reconfirmed the same passing build/validation results — [logs](https://github.com/Nhscan/mayhem-firmware-repeater-fork/actions/runs/46321936637).

## First live hardware confirmation (2026-11-29)

<img src="images/auto-repeater-hackrf-one-live.png" alt="Auto Repeater app running on a HackRF One, showing AUTO ON - LISTENING with RX 906.8750 MHz / TX 906.1250 MHz" width="280">

Captured live via [Mayhem Hub](https://hackrf.app)'s WebUSB Live Screen against a real HackRF One. Shows the external Auto Repeater UI with RX/HOP START and TX frequencies configured (906.8750 / 906.1250 MHz), trigger threshold, Raw IQ mode, and `AUTO ON - LISTENING` after pressing Start. This confirms the app boots, renders and enters listening state on real hardware. It was taken on the pre-split combined-fork firmware (`6084abb4`), which carries the identical Auto Repeater source now isolated in this repository — it does not yet confirm the rebuilt isolated candidate (`76b601a4`) specifically, and it does not yet demonstrate a full automatic RX-trigger → delay → TX → return-to-RX cycle against a real RF peer. See the [PR-DRAFT test plan](PR-DRAFT.md#real-emitterreceiver-test-plan) for what's still outstanding.

The candidate artifact includes `build/firmware/portapack-mayhem_OCI.ppfw.tar`, the matching 1 MiB `portapack-mayhem-firmware.bin`, a source-commit text file and the guide. The USTAR updater archive contains APPS, the repeater-specific BASEBAND files and the firmware image. It is a repeater-only test build; PortaMeshRF is excluded.

| Validation | Result |
| --- | --- |
| Portable regression programs | All six passed |
| Remaining flash | 1,280 bytes (0.1%) |
| External UI plus largest radio image | 15,572 + 23,220 = 38,792 / 40,960 bytes |
| Normal capture known heap headroom | 6,140 bytes |
| Repeater capture known heap headroom | 5,504 bytes |
| Recorded audio known heap headroom | 45,948 bytes |
| Update archive | USTAR, matching files, correct order, 1 MiB firmware checksum passed |

The flash margin is small: future upstream changes may require further size work. The heap figures account for known allocations and allocator slack; they do not establish fragmentation behavior or RF timing on hardware.

## What is external

The UI and its radio-file loader are in the external app. Only optional repeater capture recognition (`PRCP.bin`) and recorded-audio TX (`PRAT.bin`) load from SD. Their exact size and build-generated integrity hash are checked before startup, and loading is bounded below the external UI's memory address. Normal Capture, Replay and Audio RX stay built into SPI and retain the existing global loader.

The repeater engine and file workers still use main firmware. This is not a drop-in app for arbitrary stock firmware. Install/test only a complete matching candidate when ready.

## Review and testing handoff

- [Controls and file formats](USER-GUIDE-DRAFT.md)
- [Integration and validation details](PREPARATION.md)
- [Maintainer discussion draft](MAINTAINER-PROPOSAL.md)
- [PR description and hardware test plan](PR-DRAFT.md)

Next: finish the real-RF test plan on the rebuilt isolated candidate, review the code, and review licensing/documentation commitments. Craig has asked for this to be prepared for an upstream PR; the PR itself should still reflect the actual state of testing above rather than overstate it.
