# M-TEC Heat Pump Integration for Home Assistant

[![CI](https://github.com/fabianwimberger/homeassistant-mtec-http/actions/workflows/ci.yml/badge.svg)](https://github.com/fabianwimberger/homeassistant-mtec-http/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/fabianwimberger/homeassistant-mtec-http/branch/main/graph/badge.svg)](https://codecov.io/gh/fabianwimberger/homeassistant-mtec-http)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A custom [Home Assistant](https://www.home-assistant.io/) integration that reads and controls M-TEC heat pumps over their built-in HTTP API, without an MQTT broker.

**[Entities](docs/entities.md)** · [Testing](docs/TESTING.md) · [Releases](https://github.com/fabianwimberger/homeassistant-mtec-http/releases)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/demo-dark.gif">
  <img src="docs/images/demo-light.gif" width="100%" alt="Home Assistant adds the M-TEC Heat Pump integration with the address 192.0.2.20, opens the new device and sets the thermostat of heating circuit 0 to the Night preset, which lowers the target from 21.5 to 18 °C">
</picture>

<sub>Recorded with a simulated heat pump.</sub>

## Background

M-TEC heat pumps expose a local HTTP API, but Home Assistant has no native integration for it. Existing options rely on MQTT bridges or extra hardware. This integration talks to the pump directly, finds which signals the unit supports and creates entities for them.

## Features

- **Sensors and controls** — sensors, binary sensors, numbers, selects and climate entities: up to 50, plus 15 per heating circuit
- **Auto-discovery** — only signals your unit supports become entities, for up to 8 heating circuits
- **Climate control** — a thermostat per heating circuit with HVAC modes and presets
- **Energy dashboard** — total heating and electrical energy sensors with the `total_increasing` state class
- **Polling** — every 5–300 seconds, 15 by default
- **Diagnostics** — download the configuration, probed signals and current values from the integration page
- **Two languages** — English and German translations

## Quick Start

Requirements:

- Home Assistant 2026.11.0 or newer
- an M-TEC heat pump that Home Assistant can reach on your network

### 1. Install

**HACS**

1. Open HACS in Home Assistant.
2. Click the three dots in the top right and select **Custom repositories**.
3. Add `https://github.com/fabianwimberger/homeassistant-mtec-http` as an **Integration**.
4. Search for "M-TEC Heat Pump" and install it.
5. Restart Home Assistant.

<details>
<summary>Manual install</summary>

```bash
cd /path/to/homeassistant/config
git clone https://github.com/fabianwimberger/homeassistant-mtec-http.git
mkdir -p custom_components
mv homeassistant-mtec-http/custom_components/mtec custom_components/
rm -rf homeassistant-mtec-http
```

Restart Home Assistant.

</details>

### 2. Set Up

1. Go to **Settings > Devices & Services > Add Integration**.
2. Search for "M-TEC Heat Pump".
3. Enter the IP address or hostname of your heat pump. The form is prefilled with `192.168.1.100`.
4. Set the scan interval.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/setup-dark.webp">
  <img src="docs/images/setup-light.webp" width="100%" alt="Set-up dialog with the fields Host, filled with 192.0.2.20, and Scan interval, 15 seconds">
</picture>

The integration reads the outdoor temperature to check the connection, then creates the entities.

```mermaid
sequenceDiagram
  actor You
  participant HA as Home Assistant
  participant HP as Heat pump
  You->>HA: Host and scan interval
  HA->>HP: Read outdoor temperature
  HP-->>HA: Value
  HA->>HP: Probe each signal on its own
  HP-->>HA: Value, or HTTP 500 if missing
  HA->>HP: Read firmware and serial number
  HA-->>You: Device and entities
```

## How It Works

```mermaid
flowchart LR
  HP([Heat pump]):::ext <-->|HTTP| API[API client<br/>convert units]
  API --> C[Coordinator<br/>every 15 s]
  C --> E([Entities]):::out
  classDef default fill:#868d8614,stroke:#868d86
  classDef ext stroke:#868d86,stroke-dasharray:4 3
  classDef out fill:#3f8fd666,stroke:#3f8fd6
```

- All reads and writes are HTTP POSTs to `http://<host>/var/readWriteVars`. The integration sends no credentials.
- The API answers HTTP 500 if any requested signal does not exist, so each signal is probed on its own at startup. After that, one request per interval reads all of them.
- A heating circuit whose return temperature reads 0 is treated as not fitted and hidden.
- All entities belong to one device, "M-TEC Heat Pump", which shows the firmware version and serial number.
- Heating circuits 0–7 are supported. For the heat pump, buffer tank and hot water tank, only the first one is read.

## Entities

Climate entities have the modes Off, Auto and Heat and the presets Day, Night, Vacation and Party. All entities are listed in [docs/entities.md](docs/entities.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/device-dark.webp">
  <img src="docs/images/device-light.webp" width="100%" alt="Device page of the M-TEC Heat Pump with firmware, serial number and controls for two heating circuits and hot water">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/thermostat-dark.webp">
  <img src="docs/images/thermostat-light.webp" width="100%" alt="Thermostat of heating circuit 0: 21.4 °C now, target 21.5 °C, mode Auto, preset None">
</picture>

To show energy use, add **Total heating energy** and **Total electrical energy** under **Settings > Dashboards > Energy**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/energy-dark.webp">
  <img src="docs/images/energy-light.webp" width="60%" alt="Energy dashboard chart with daily heating energy and electrical energy of the heat pump over eight days">
</picture>

## Configuration

| Setting | Default | Range | Change it later with |
|---|---|---|---|
| Host | `192.168.1.100` (prefilled) | IP address or hostname | **Reconfigure** on the integration card |
| Scan interval | 15 s | 5–300 s | **Configure** on the integration card |

> [!NOTE]
> Entity IDs are tied to the host. After a host change, Home Assistant creates new entities and their history starts again.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Setup says it cannot connect | The heat pump's web interface is reachable from Home Assistant and the address is right |
| Entities are missing | [Download diagnostics](docs/entities.md#diagnostics) to see which signals were found, then reload the integration |
| Entities are unavailable | The pump is reachable; the Home Assistant log shows the fetch error |

Independent project, not affiliated with M-TEC or mtec-systems. "M-TEC" and the M-TEC logo are trademarks of their owners. Use at your own risk.

## License

[MIT](LICENSE).

### Third-Party Licenses

| Component | License |
|---|---|
| [Home Assistant](https://github.com/home-assistant/core) | Apache-2.0 |
| [aiohttp](https://github.com/aio-libs/aiohttp) | Apache-2.0 |
| [voluptuous](https://github.com/alecthomas/voluptuous) | BSD-3-Clause |
