# ousif-sim-bridge

> OUSIF Simulation Bridge - connects simulated UAVs, UGVs, robots and USVs to the OUSIF connector hub for hardware-in-the-loop and scenario testing.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## About OUSIF

OUSIF (Open Unmanned Systems Interconnection Framework) is an open interconnection standard and connector hub for UAVs, UGVs, robots, USVs and urban infrastructure. Triple-helix model: standards organization + open-source community + commercial ecosystem.

- International main site (GitHub): https://github.com/OUSIF-ose
- China mirror (Gitee): https://gitee.com/calvinusys

> Repositories are hosted under the `OUSIF-ose` organization. Gitee mirrors remain under `calvinusys` pending a Gitee organization.

## Role in the project group

| Item | Value |
|---|---|
| Layer | Simulation integration |
| Language | Go / Python |
| Owner SIG | Simulation SIG |
| License | Apache-2.0 |

## Contents

- Simulator-side adapters and state synchronization
- Scenario replay and sensor-stream injection
- Conformance hooks shared with `ousif-conformance-suite`

## Contributing

Contributions follow the CLA/DCO dual-track agreement. Adapter changes must keep the OUSIF message format unchanged and pass the shared conformance suite.

## License

Apache License 2.0. See [LICENSE](LICENSE).
