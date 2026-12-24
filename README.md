# KM4ABV Logger

### Free Amateur Radio Logging, Radio Control and Net Operations Software

Developed by Alexander Appel (KM4ABV) in Phoenix, Arizona, KM4ABV Logger is an independently developed Windows desktop application designed to bring amateur radio station management, contact logging, digital-mode operations and net control together in one centralized platform.

## Download

| Information | Details |
|---|---|
| Current Version | 1.0.0.001 |
| Release Date | December 24, 2026 |
| Cumulative Numbered Build | 163 |
| Operating System | Windows 64-bit |
| Distribution | Closed-Source Freeware |
| Cost | FREE |
| Subscription | None |

### [DOWNLOAD KM4ABV LOGGER](https://drive.google.com/file/d/1HqGfuM28JqJtfre4S6YrTE-HgRK6DnD5/view?usp=drivesdk)

KM4ABV Logger is provided free of charge to the amateur radio community. Donations are entirely optional and help support continued development.

---

## Features

### Amateur Radio Logbook

- HF, VHF and UHF contact logging
- Automatic callsign lookup through QRZ
- QRZ logbook synchronization
- Automatic uploading of eligible contacts
- ADIF import and export
- Previous contact history
- Station profiles and operator information
- Geographic distance and bearing calculations
- Interactive QSO mapping
- Multiple logbooks
- Manual and bulk contact entry
- Local logbook storage

### CAT Radio Control

Radio control profiles are available for the following transceivers:

| Manufacturer | Models |
|---|---|
| Icom | IC-7300, IC-7610, IC-705, IC-9700 |
| Xiegu | G90, X5105, X6100, X6200 |
| Elecraft | K2, K3, K3S, K4, KX2, KX3 |

Radio control features include:

- Frequency and operating mode control
- Interactive VFO tuning knob
- Adjustable mouse-wheel tuning
- Signal and power meters
- Internal and external tuner controls
- Frequency presets
- Frequency scanning
- Compatible radio voice memories
- Push-to-talk control

Available functionality varies by radio model. Not every listed transceiver has undergone physical hardware testing.

### FT8 and FT4 Station Hunter

KM4ABV Logger integrates with a separately installed copy of WSJT-X to provide a centralized digital-mode operating experience.

Features include:

- Automatic WSJT-X startup and configuration
- Shared CAT radio control
- Live decoded station activity
- Signal strength indicators
- Conversation phase monitoring
- Automatic station hunting
- Callsign and special-event station hunting
- DX and country-specific hunting
- DXCC entity selection
- Previously worked station filtering
- QRZ confirmation-based hunting objectives
- Automatic completed-QSO logging
- Per-phase contact retry limits
- Station retry cooldowns
- Background operation
- Automatic connection recovery
- Detailed diagnostic logging

WSJT-X is responsible for digital-mode encoding and decoding and must be installed separately.

### DX Cluster and Bandmap

- Live DX spotting
- Configurable DX Cluster connections
- Band-specific frequency activity
- Bandmap display
- Callsign identification

### Awards Tracking

Track your progress toward supported QRZ operating awards.

- Award progress dashboard
- Confirmed contact totals
- Remaining award requirements
- Detailed outstanding requirement lists
- Completed requirement lists
- Previously received award history
- DXCC and geographic achievement tracking

### Frequency Presets and Net Schedules

- Custom frequency presets
- Preset scanning
- Scan skip controls
- Established amateur radio net schedules
- Time-based net discovery
- UTC scheduling

### Net Control Operations (NCO)

A dedicated workspace designed for amateur radio net control operators.

- General logging
- Directed net management
- Configurable event modes
- Station check-in and check-out
- Priority station identification
- Station profiles and history
- Net duration and statistics
- Weather and message traffic notes
- Interactive station mapping
- Independent event logbooks
- Net history and reporting
- QRZ callsign enrichment

### Field Day and Multi-Station Operations

- Local-network event logging
- Multiple operator support
- Offline logging terminals
- Authenticated remote station connections
- Record synchronization
- Duplicate record safeguards
- Independent Field Day records
- Optional MQTT communications
- Unofficial network contests

These features are designed to support distributed amateur radio operations without requiring a public internet connection for local-network logging.

### Node Link

An independent client compatible with the AllStarLink network.

- Account authentication
- Searchable node directory
- Cached node information
- Direct node connections
- IAX2 voice communications
- Push-to-talk functionality
- Microphone and receive audio adjustments
- TX and RX audio indicators
- Pop-out interface
- Background operation

Node Link is intentionally designed to minimize bandwidth consumption and avoid recurring network-wide statistics polling.

### SIP Telephone Gateway

An optional telephone interface for compatible SIP-based VoIP phones.

- Local-network SIP connectivity
- Configurable gateway settings
- Node dialing
- DTMF keypad support
- Telephone-based voice operation
- Computer-side receive audio monitoring
- Telephone connection indicators
- Background gateway operation

The SIP gateway is intended for properly configured local networks and should not be exposed directly to the public internet.

---

## Installation

1. Download the latest KM4ABV Logger Windows installer.
2. Run the installer.
3. Launch KM4ABV Logger.
4. Configure your station information.
5. Configure QRZ, radio control and optional integrations as needed.

Additional software, hardware drivers or authorized service accounts may be required for certain integrations.

Existing logbooks should be backed up before installing updates.

## Development History

KM4ABV Logger has undergone extensive development, refinement and regression testing.

As of version 1.0.0.001:

- 163 distinct numbered builds
- 9 archived unnumbered development builds
- 172 identifiable historical builds

Future releases will continue to document their cumulative build numbers.

---

## Third-Party Software and Services

KM4ABV Logger is independently developed and is not affiliated with, sponsored by or endorsed by any of the following organizations or their respective developers.

### QRZ

QRZ integration provides callsign information, logbook synchronization and operating-award tracking.

Appropriate QRZ account credentials and service access may be required.

Website: https://www.qrz.com/

### WSJT-X

KM4ABV Logger communicates with a separately installed copy of WSJT-X using its documented interoperability interfaces.

WSJT-X is developed by the WSJT Development Group and distributed under the GNU General Public License, version 3 or later.

WSJT-X is not bundled with KM4ABV Logger.

Website: https://wsjt.sourceforge.io/wsjtx.html

### AllStarLink

Node Link is an independently developed, compatible client that communicates with the AllStarLink network.

AllStarLink and AllStar are trademarks of AllStarLink, Inc.

The application is designed to minimize network resource consumption through cached directory information, restricted refresh intervals and the absence of recurring network-wide statistics polling.

Website: https://allstarlink.org/

### Radio Manufacturers

Manufacturer names and model numbers are used solely to identify compatible amateur radio equipment.

KM4ABV Logger is not affiliated with, sponsored by or endorsed by any radio manufacturer.

Additional third-party credits and applicable licensing information are available within the application's About section.

---

## Software Distribution

KM4ABV Logger is distributed as closed-source freeware.

The application is available free of charge. No subscription, paid feature tier or product activation is required.

This GitHub repository serves as the official public download, documentation and issue-reporting location. The application's source code is maintained privately.

Applicable third-party licensing requirements remain in effect.

## Reporting Bugs

Please use the GitHub Issues section to report software problems or suggest improvements.

When reporting an issue, please include:

- KM4ABV Logger version
- Windows version
- Radio or hardware model, if applicable
- Description of the issue
- Steps to reproduce the issue
- Relevant screenshots or diagnostic logs

Please remove passwords, API keys and other private credentials before submitting diagnostic information.

## Disclaimer

KM4ABV Logger is independently developed amateur radio software.

Although automated regression and installer verification tests are performed, not every hardware configuration or external service has been independently tested.

Operators are responsible for ensuring their equipment and operating practices comply with applicable amateur radio regulations.

## Installer Verification

SHA-256 checksum for version 1.0.0.001:

`11c8e69d7859605e2ac6d595040897839e275af428dc827e467735d3e3ab6306`

---

## About the Developer

**Alexander Appel — KM4ABV**

- Phoenix, Arizona, USA
- General Class Amateur Radio Operator
- Grid Square: DM33XL

 developed by an amateur radio operator, for amateur radio operators.

Website: https://www.km4abv.com/

QRZ: https://www.qrz.com/db/KM4ABV

### 73 DE KM4ABV

*Clear frequencies, strong signals, and good DX.*
