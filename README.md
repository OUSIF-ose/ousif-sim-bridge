# ousif-sim-bridge

> OUSIF 仿真桥：模拟设备代理与协议联调支撑。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/ousif
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 仿真 / 联调支撑 |
| 责任 SIG | Adapter SIG |
| 许可 | Apache-2.0 |
| 成熟度 | 模拟代理已实现；真实设备仍需验证 |

## 与站点模拟能力的对应

站点设备详情可「启动模拟代理」，状态将在心跳超时后更新；联调空间只允许模拟设备。运行总览分别统计真实与模拟设备：

- 模拟设备用于协议联调，不参与真实控制授权
- 真实设备需补充接口、固件、能力及安全验证证据后方可参与受控调度
- 模拟设备可填写形如 `DEMO-UAV-001` 的厂家 SN，编码为测试编码，尚未取得正式赋码

## 接入通道

站点提供 HTTP JSON、MQTT 5.0 / TLS 与 Modbus TCP 只读桥三种可运行桥接脚本；WebSocket 设备通道为 `wss://<host>/ousif/device-channel?id=<device_id>`，令牌通过请求头传递，不放入 URL。所有通道复用持久化的幂等与命令状态机。

## 边界

设备代理需实现自己的本地联锁与过期、租约校验。本仓库不提供厂商控制代码，也不代表任何厂商型号的原生兼容认证。

## 参与共建

CLA/DCO 双轨；工具包与共建任务见 https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip 和 https://152.136.39.242/ousif/#adapters 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

<!-- OUSIF-ENGLISH-SECTION -->
## English

> English companion for international contributors. The Chinese text above is the working source of truth; this section is maintained in sync with it.

**Scope:** OUSIF simulation bridge: simulated device agents and protocol integration support.

**Current state:** simulated agents are implemented; real devices still require verification. The site can start a simulated agent and updates its state on heartbeat timeout; the integration space accepts simulated devices only, and runtime overview counts real and simulated devices separately.
**Channels:** HTTP JSON, MQTT 5.0/TLS and read-only Modbus TCP bridges are runnable. The WebSocket device channel is `wss://<host>/ousif/device-channel?id=<device_id>`; tokens are passed in headers, not URLs. All channels share persisted idempotency and the command state machine.
**Boundaries:** device agents must implement their own local interlocks, expiry and lease validation. This repository provides no vendor control code and implies no native compatibility certification. Simulated device codes such as `DEMO-UAV-001` are test codes without formal assignment.

**Contributing:** Issues and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md) and [ousif-docs/COMMUNITY.md](https://github.com/OUSIF-ose/ousif-docs/blob/main/COMMUNITY.md). Please label evidence as *implemented*, *simulated*, *pending integration* or *planned*; never present plans or simulations as certified results.

**License:** Apache-2.0.

**Mirrors:** [GitHub OUSIF-ose](https://github.com/OUSIF-ose) (international primary) | [Gitee ousif](https://gitee.com/ousif) (China mirror).
