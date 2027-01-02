# Vela

Open-source embedded Linux platform for **Qualcomm Snapdragon**, from [SOCCENTRIC](https://github.com/Soccentric). It covers the whole path from board to fleet: Yocto image, hardware abstraction layer, on-device services, test server, dashboard, Python SDK and cloud management.

**Project site:** https://soccentric-vela.github.io/ · **Target:** Qualcomm QCS6490; the default board is the RB3 Gen 2

## Start here

| If you want to | Go to |
|---|---|
| Build and flash an image | [Vela-OS: getting started](https://github.com/soccentric-vela/Vela-OS/blob/master/docs/getting-started.md) |
| Use or extend the hardware APIs | [Vela-HAL: getting started](https://github.com/soccentric-vela/Vela-HAL/blob/master/docs/getting-started.md) |
| Collect and view test results | [Vela-Server: getting started](https://github.com/soccentric-vela/Vela-Server/blob/master/docs/getting-started.md) |
| Script a board from Python | [Vela-PySDK: getting started](https://github.com/soccentric-vela/Vela-PySDK/blob/master/docs/getting-started.md) |
| Look at the board design | [Vela-Hardware-Reference-Design](https://github.com/soccentric-vela/Vela-Hardware-Reference-Design) |

## How it fits together

```mermaid
flowchart LR
  PySDK["Vela-PySDK"] -->|gRPC| Client["Vela-Client"]
  Client["Vela-Client"] -->|gRPC results| Server["Vela-Server"]
  Dashboard["Vela-Dashboard"] -->|REST| Server["Vela-Server"]
  Client["Vela-Client"] -->|built on| HAL["Vela-HAL"]
```

Only connections confirmed in the code are drawn. Server and PySDK generate their gRPC code from the HAL `protos/`, and `Vela-OS` builds the image through `meta-vela`.

## Repositories

### Image build

| Repository | What it does |
|---|---|
| [Vela-OS](https://github.com/soccentric-vela/Vela-OS) | Yocto/kas build that produces the Linux image, SDK and SWUpdate (OTA) packages |
| [meta-vela](https://github.com/soccentric-vela/meta-vela) | Yocto layer with the Vela recipes and images. It builds HAL, Client, Configuration |

### On the device

| Repository | What it does |
|---|---|
| [Vela-HAL](https://github.com/soccentric-vela/Vela-HAL) | C++ hardware abstraction and validation library; holds the Protobuf/gRPC contracts (`protos/`) |
| [Vela-Client](https://github.com/soccentric-vela/Vela-Client) | C++ daemon on the board: runs hardware tests through the HAL, streams results to the server and serves `HalService` |
| [Vela-Configuration](https://github.com/soccentric-vela/Vela-Configuration) | WebConfig: on-device configuration daemon (`webconfigd`) with a web UI |
| [Vela-Instrumentation](https://github.com/soccentric-vela/Vela-Instrumentation) | On-device management and observability: the `istate` hub and its spoke daemons |

### Server, tools and fleet

| Repository | What it does |
|---|---|
| [Vela-Server](https://github.com/soccentric-vela/Vela-Server) | C++ backend that collects results from devices and stores them in PostgreSQL |
| [Vela-Dashboard](https://github.com/soccentric-vela/Vela-Dashboard) | Next.js operator console for runs, results, logs and reports |
| [Vela-PySDK](https://github.com/soccentric-vela/Vela-PySDK) | Typed Python client (`vela-sdk`) for running hardware tests from your own machine |
| [Vela-HQ](https://github.com/soccentric-vela/Vela-HQ) | Fleet management: API, agent gateway and web app |

### Hardware

| Repository | What it is |
|---|---|
| [Vela-Hardware-Reference-Design](https://github.com/soccentric-vela/Vela-Hardware-Reference-Design) | AI video hub: TurboX C6490 carrier board and enclosure, revision A (KiCad, FreeCAD) |

### Website

| Repository | What it is |
|---|---|
| [soccentric-vela.github.io](https://github.com/soccentric-vela/soccentric-vela.github.io) | Source of the project site |

## Current status

- Vela-HQ has no device agent yet (a scripted test client stands in for it).

## Contributing and support

- **Bugs and ideas:** open an issue in the repository concerned, before starting significant work.
- **Pull requests:** fork, branch from `master`, keep each one to a single change, and say how you tested it. See the [contributing guide](https://github.com/soccentric-vela/.github/blob/master/CONTRIBUTING.md). SOCCENTRIC may ask you to sign a contributor license agreement before merging.
- **Security problems:** do not open a public issue. Follow the [security policy](https://github.com/soccentric-vela/.github/blob/master/SECURITY.md).
- **Contact:** hello@soccentric.com

## License

Free under AGPL-3.0 for personal use, education, research and prototyping; for closed-source products, contact info@soccentric.com for a production license. Software is dual licensed: [AGPL-3.0-only](https://github.com/soccentric-vela/.github/blob/master/LICENSE), or a [proprietary license](https://github.com/soccentric-vela/.github/blob/master/LICENSE-PROPRIETARY.md) for use on other terms, such as keeping your source closed. The hardware design repositories state their own license. Third-party code keeps its own license.
