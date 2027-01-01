# Vela

Open-source embedded Linux platform for **Qualcomm QCS6490 (RB3 Gen 2)**, from [SOCCENTRIC](https://github.com/Soccentric).

Vela-OS builds the device image from meta-vela. On the device, Vela-Client uses Vela-HAL to check the hardware and reports to Vela-Server, which Vela-Dashboard displays. Vela-Configuration and Vela-Instrumentation manage the device, and Vela-HQ manages a fleet.

Start with [Vela-OS](https://github.com/soccentric-vela/Vela-OS), which builds and flashes the image. Its README lists the known gaps.

Project site: https://soccentric-vela.github.io/

## Repositories

| Repository | Purpose |
|---|---|
| [Vela-OS](https://github.com/soccentric-vela/Vela-OS) | Builds the Linux image, SDKs and update packages (Yocto, kas) |
| [meta-vela](https://github.com/soccentric-vela/meta-vela) | Yocto layer with the image recipes and board configuration |
| [Vela-HAL](https://github.com/soccentric-vela/Vela-HAL) | Hardware abstraction library and gRPC definitions (C++) |
| [Vela-Client](https://github.com/soccentric-vela/Vela-Client) | On-device client that runs hardware checks (C++) |
| [Vela-Server](https://github.com/soccentric-vela/Vela-Server) | Collects and manages test data (C++, PostgreSQL) |
| [Vela-Dashboard](https://github.com/soccentric-vela/Vela-Dashboard) | Web console for the server |
| [Vela-PySDK](https://github.com/soccentric-vela/Vela-PySDK) | Python SDK for the client |
| [Vela-Configuration](https://github.com/soccentric-vela/Vela-Configuration) | WebConfig, the on-device configuration service |
| [Vela-Instrumentation](https://github.com/soccentric-vela/Vela-Instrumentation) | On-device management and observability services |
| [Vela-HQ](https://github.com/soccentric-vela/Vela-HQ) | Fleet management |
| [Vela-Hardware-Reference-Design](https://github.com/soccentric-vela/Vela-Hardware-Reference-Design) | Reference board and enclosure |

## Licensing

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

Contributions are welcome: see the [contributing guide](https://github.com/soccentric-vela/.github/blob/master/CONTRIBUTING.md). Report security problems as described in the [security policy](https://github.com/soccentric-vela/.github/blob/master/SECURITY.md), not in a public issue.
