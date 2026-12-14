<div align="center">

# Argus

**Understand your vehicle through its diagnostic data.**

[![Status: Foundation preview](https://img.shields.io/badge/Status-Foundation%20Preview-315B80?style=for-the-badge)](#project-status)
[![Target: ESP32-S3](https://img.shields.io/badge/Target-ESP32--S3-9A392B?style=for-the-badge)](#how-it-works)
[![Interface: OBD-II](https://img.shields.io/badge/Interface-OBD--II-276C58?style=for-the-badge)](#how-it-works)
[![License: MIT](https://img.shields.io/badge/License-MIT-62558F?style=for-the-badge)](LICENSE)

[Start Here](#start-here) · [How It Works](#how-it-works) · [Project Status](#project-status) · [License](#license)

</div>

Argus is an automotive diagnostics and vehicle health monitoring project. It aims to turn fault codes, live measurements and session history into evidence an owner can use to troubleshoot and plan maintenance.

| Read diagnostics | Keep the evidence | Track vehicle health |
| --- | --- | --- |
| Discover supported engine measurements and retrieve fault codes with the portable unit. | Review diagnostic sessions in a local browser and export reports for later comparison. | Use journey history and vehicle-specific baselines to spot persistent changes in a future generation. |

## Start Here

> [!TIP]
> **Quick Start.** Clone the repository and open this overview. The public source is at the foundation stage. An installable application and runnable simulator are pending.

```sh
git clone https://github.com/DPDimitrakov22/argus.git
cd argus
```

| Task | Where to start |
| --- | --- |
| Browse the source | Read the repository files in the clone or on GitHub. |
| Check release availability | Open [GitHub Releases](https://github.com/DPDimitrakov22/argus/releases). |
| Configure a device | Firmware and device configuration instructions will accompany a runnable release. |

## How It Works

```mermaid
flowchart LR
    A["ECU simulator"] --> C["Diagnostic engine"]
    B["Vehicle via OBD-II adapter"] --> C
    C --> D["Session evidence"]
    D --> E["Local browser and report export"]
    D --> F["Vehicle health history"]
```

The diagram shows the planned data flow. The portable unit targets on-demand diagnostics over local Wi-Fi. A later permanently installed unit will add journey recording and parked sleep after hardware validation.

> [!IMPORTANT]
> Vehicle integration starts with approved read-only diagnostics. Physical communication and compatibility with the initial Mercedes-Benz W203 target are pending validation.

## Project Status

| Phase | Status |
| --- | --- |
| Foundation | Repository overview and license available. |
| Simulator | A preliminary experiment decoded simulated RPM, coolant temperature and one stored fault code. A reproducible build is pending. |
| Portable diagnostics | Adapter selection, session recording and the local browser interface are planned. |
| Vehicle health monitoring | Journey history, anomaly detection and low-power hardware are planned. |

> [!NOTE]
> Simulated results describe a fixture. Vehicle support depends on the adapter, protocol and capabilities discovered from the actual ECU.

<details>
<summary>Public repository layout</summary>

- `README.md` — project overview and release status
- `LICENSE` — MIT license
- `.gitignore` — local file exclusions
- `.gitattributes` — Git text normalization

</details>

## License

Argus is available under the [MIT License](LICENSE).
