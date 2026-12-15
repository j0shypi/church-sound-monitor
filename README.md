# Church Sound Monitor

A local, real-time sound level monitor and worship review tool for church production teams, powered by Room EQ Wizard (REW).

![Church Sound Monitor — example readings](Live-Monitor.png)

## Download

Open **Releases** on this repository and select **v0.7.4 — Public pilot**. Download `Church-Sound-Monitor-Starter-Kit.zip` and extract it on your Mac. Open `START-HERE.pdf` for the complete step-by-step guide. The starter kit contains the dashboard and optional Companion module source code.

## Requirements

- A Mac with system Ruby and WEBrick.
- [REW 5.40 with SPL logger API support](https://www.roomeqwizard.com/beta.html).
- A calibrated REW-compatible measurement microphone, such as a UMIK-1.

No specific soundboard, AbleSet, Ableton, Companion or Stream Deck is required.

## Features

- Live SPL, color-coded level meter, one-minute average and live graph.
- Manual recording, saved-log checks and automatic service observations.
- Sunday review, editable song regions, notes and historical comparisons.
- Custom church name, service times, dark and light themes.
- Optional Companion controls and AbleSet integration.

## Status and support

Public pilot: test during rehearsal before using in a service. Fresh physical Mac deployment and the optional npm SDK installation have not been independently verified. Reference colors are operational guidance, not hearing-safety limits. The dashboard is local-only.

Use GitHub Issues for feedback or bugs. Please do not post private recordings, credentials or unredacted logs.

## License

MIT — see [LICENSE](LICENSE). REW, Companion and AbleSet are separate products distributed by their respective vendors. This is an independent community project.
