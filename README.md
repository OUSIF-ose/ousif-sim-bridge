# ousif-sim-bridge

> OUSIF 仿真桥（规划中，暂无代码）：模拟设备代理与协议联调支撑。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 状态

**规划中，暂无代码。** 本仓库目前只有说明文件和许可证，没有模拟代理或桥接实现。

## 规划方向

- 提供可独立运行的模拟设备代理，用于协议联调。
- 模拟设备只用于联调，不参与真实设备的控制授权。

## 当前相关实现

- [ousif-connector-core](https://github.com/OUSIF-ose/ousif-connector-core)：连接器中台工程初稿，内置通用模拟器。
- [ousif-adapter-robot](https://github.com/OUSIF-ose/ousif-adapter-robot)：智元灵犀 X2 与 D1 Ultra 的模拟适配器。

## 参与共建

本仓库暂不接收 Issue 和 PR。需求、建议或认领开发，请到 [ousif-connector-core 的 Issues](https://github.com/OUSIF-ose/ousif-connector-core/issues) 提出，流程见[贡献指南](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md)。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

<!-- OUSIF-ENGLISH-SECTION -->
## English

> English companion for international contributors. The Chinese text above is the working source of truth; this section is maintained in sync with it.

**Status:** planned. This repository contains only this README and the license; there is no simulated agent or bridge implementation yet.

**Planned scope:** a standalone simulated device agent for protocol integration testing. Simulated devices are for integration only and never take part in control authorization for real devices.

**Related implementation today:** [ousif-connector-core](https://github.com/OUSIF-ose/ousif-connector-core) (connector engineering draft with a built-in generic simulator) and [ousif-adapter-robot](https://github.com/OUSIF-ose/ousif-adapter-robot) (simulated adapters for AgiBot Lingxi X2 and D1 Ultra).

**Contributing:** this repository does not take issues or pull requests for now. To propose or pick up work, open an issue in [ousif-connector-core](https://github.com/OUSIF-ose/ousif-connector-core/issues); see [CONTRIBUTING.md](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md).

**License:** Apache-2.0.

**Mirrors:** [GitHub OUSIF-ose](https://github.com/OUSIF-ose) (international primary) | [Gitee ousif](https://gitee.com/ousif) (China mirror).
