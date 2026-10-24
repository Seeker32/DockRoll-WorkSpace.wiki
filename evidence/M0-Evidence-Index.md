---
schema_version: 1
id: ota-m0-evidence-index
type: technical
title: M0 证据索引
summary: 从设备基线讨论开始汇总 M0 证据，持续标记输入缺口与待评审项。
status: draft
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, evidence]
updated_at: 2026-10-24
order: 32
area: ota
---

# M0 证据索引

本索引汇总设备基线与运行时兼容性 Story 的交付、确认记录及运行时证据。2026-10-23 设备基线 Story 已按用户确认的本机 WSL 阶段范围完成；2026-10-24 兼容性 Story 完成命令、配置子集、超时取消和 SDK 验证。M0 全量验收映射及正式评审由[M0 证据评审与基线冻结](../stories/Story-Baseline-Review.md)承接。本索引仍为草稿，不代表 M0 通过评审。

| M0 目标 | 当前证据 | 状态与后续工作 |
| --- | --- | --- |
| ota-m0-device-baseline | [设备与支持范围基线](../technical/Device-Support-Baseline.md)、[存量盘点](../technical/Existing-Deployment-Inventory.md)、[WSL 环境及基础验证](WSL-Ubuntu-24.04-Baseline-2026-10-23.md)、[本机容器扫描](Local-Container-Inventory-2026-10-23.md)、[运行时兼容性支持矩阵](../technical/Compatibility-Matrix.md)、[兼容性验证记录](Compatibility-Matrix-2026-10-24.md) | 设备基线与兼容性 Story 均已完成；M0 本目标仍由证据评审 Story 汇总判定，当前保持未完成 |
| ota-m0-release-contract | 尚未登记证据 | 待对应 Story 交付与评审 |
| ota-m0-recovery-design | 尚未登记证据 | 待对应 Story 交付与评审 |

## 设备基线 Story 验收映射

本轮验收对象是用户指定的 WSL-DEV-01 与当前 Docker Desktop Engine；真实设备和业务应用接管按已接受的阶段门禁跟进，不作为当前本机测试前置条件。

| 验收项 | 证据位置 | 本 Story 结论 |
| --- | --- | --- |
| 环境与版本记录 | [版本清单及实际环境](../technical/Device-Support-Baseline.md#设备类别与版本清单)、[WSL 证据](WSL-Ubuntu-24.04-Baseline-2026-10-23.md) | 完成：本机 OS/内核/amd64/systemd/Go、Engine/CLI、Compose 和组件版本已采集；其他目标保持未验证，Seeker32、获取方式与阶段期限明确 |
| 资源、网络、仓库及运行条件 | [资源与运行条件](../technical/Device-Support-Baseline.md#资源与运行条件)、[存储与代理快照](WSL-Ubuntu-24.04-Baseline-2026-10-23.md#存储与代理补充快照) | 完成：容量/代理已采集，已确认本机公有/本地镜像及当前网络、容器重建/重启、不自动重启主机、激活前下载校验和空间不足拒绝策略；健康提供/执行均由 Seeker32 负责 |
| 当前范围、后续试点、停机/RTO | [试点范围](../technical/Device-Support-Baseline.md#首批试点范围)、[计时口径](../technical/Device-Support-Baseline.md#停机与恢复计时口径) | 完成：当前先用本机，真实 4 台先行/扩大至 100 台为后续计划；停机 ≤180 秒包含回滚，确认失败后 ≤60 秒恢复；暂不固定维护时间、未指定禁用时段 |
| 版本支持与拒绝策略 | [运行时支持决策](../technical/Device-Support-Baseline.md#运行时支持决策)、[运行时兼容性支持矩阵](../technical/Compatibility-Matrix.md) | 完成：Compose 最低 5.0.1，低版本/Python 旧命令与未验证组合拒绝；候选版本与实测值分开记录，兼容性已由对应 Story 验证 |
| 当前存量部署与接管边界 | [盘点表](../technical/Existing-Deployment-Inventory.md)、[本机扫描证据](Local-Container-Inventory-2026-10-23.md) | 完成：当前 daemon 的 4 个停止容器同属 backend project，元数据已记录；当前仅发现、未接管，实际选择与授权为后续接管门禁 |
| 风险负责人、期限及索引 | [风险清单](../technical/Device-Support-Baseline.md#未决项与风险)、[本 Story 结项记录](../stories/Story-Device-Baseline.md#基线确认与结项记录) | 完成：全部 owner 为 Seeker32；用户接受兼容性评审前、实际接管前、真实试点前的阶段期限，后续事项继续保留未验证状态 |

## 兼容性 Story 验收映射

本轮验证对象是 WSL-DEV-01、Docker Desktop Engine 29.9.2 和按发布资产下载的 Compose 5.0.1/5.6.0/5.6.1；arm64 仅覆盖模拟 CLI，原生 arm64、Debian、Supervisor 和真实设备保持未验证。

| 验收项 | 证据位置 | 本 Story 结论 |
| --- | --- | --- |
| 代表性环境与设备基线对照 | [验证记录环境](Compatibility-Matrix-2026-10-24.md#环境)、[支持矩阵覆盖对照](../technical/Compatibility-Matrix.md#覆盖与遗漏对照设备基线) | 完成：OS/内核/架构/systemd/Go/Engine/Compose 与遗漏项已记录；原生 arm64、Debian、Supervisor、真实设备显式未验证 |
| 5.0.1/5.6.0/5.6.1 六条命令 | [矩阵汇总](compat-2026-10-24/logs/20261024T113000/summary.txt)、[命令基线](../technical/Compatibility-Matrix.md#命令基线) | 完成：6 个版本/架构组合各 41/41 通过；`down` 未用 `-v`，命名卷保留 |
| 支持的配置子集与不支持字段 | [配置子集](../technical/Compatibility-Matrix.md#配置子集)、[字段与版本行为](Compatibility-Matrix-2026-10-24.md#字段与版本行为探测) | 完成：服务、digest、环境变量、端口、卷/挂载、配置目录、健康检查和重启策略通过；profiles/`deploy` 限额有条件，未知字段被拒绝 |
| `os/exec.CommandContext` 超时与取消 | [超时、取消与恢复核对](../technical/Compatibility-Matrix.md#超时取消与恢复核对) | 完成：kill 与 SIGINT 均留下运行中容器；给出用 `compose ps --all` 和 project 标签核对真实状态的步骤 |
| Go 与 Moby SDK | [Go SDK 验证](Compatibility-Matrix-2026-10-24.md#gosdk-验证) | 完成：Go 1.27.3/1.26.0 编译并协商 API 1.56；未延后到 M1 |
| 支持矩阵分类与失败结论 | [支持矩阵](../technical/Compatibility-Matrix.md#支持矩阵)、[失败项与准入结论](../technical/Compatibility-Matrix.md#失败项与准入结论) | 完成：最低 5.0.1、已验证 amd64 三版本、有条件 profiles/deploy/arm64 模拟、不支持项和阻断项均明确 |
| 代码/脚本版本、步骤、预期实际与日志 | [验证记录](Compatibility-Matrix-2026-10-24.md)、[工具与哈希](Compatibility-Matrix-2026-10-24.md#工具与哈希) | 完成：记录 wiki HEAD、脚本/样例/二进制 SHA-256、环境、41 项检查、退出码和日志路径，并回链本索引 |

## 本机验证证据摘要

- Ubuntu 24.04.4 / amd64 / WSL2，systemd 255.4 正常运行，Go 1.26.0；Engine/CLI 29.9.2，Compose 5.6.1。
- 独立样例的单容器运行、Compose 启停、健康及配置目录挂载基础测试通过，测试容器和网络清理通过；[命令与结果摘录](WSL-Ubuntu-24.04-Baseline-2026-10-23.md#独立项目基础验证)已记录。2026-10-24 已重建脚本/样例并保存[完整原始日志](Compatibility-Matrix-2026-10-24.md)。
- Compose 5.0.1/5.6.0/5.6.1 × amd64/arm64 的 6 个组合各 41/41 项检查通过；arm64 仅为模拟 CLI，原生 arm64 未验证。
- 配置子集、profiles/deploy 字段行为、未知字段拒绝、3 秒超时 kill/SIGINT 和 Go SDK API 协商均已取得记录。
- 已扫描本机全部容器并记录 1 个 backend Compose 栈候选、4 个停止容器的镜像/资源/挂载/网络/端口信息。
- 真实设备、原生 arm64、Debian、Supervisor、升级/回滚及停机/RTO 均不能据本机验证认定通过。

## 当前交付结论

2026-10-23 Seeker32 已确认本机阶段基线、运行策略及阶段期限，[设备基线 Story](../stories/Story-Device-Baseline.md)状态为 `done`；2026-10-24 [兼容性 Story](../stories/Story-Compatibility-Matrix.md)完成并标记 `done`，[支持矩阵](../technical/Compatibility-Matrix.md)和[验证记录](Compatibility-Matrix-2026-10-24.md)为 `active`。后续事项均有 owner、获取方式和阶段门禁，详见[风险清单](../technical/Device-Support-Baseline.md#未决项与风险)。

[M0 里程碑](../milestones/Milestone-0-Baseline.md)各目标保持未完成，M0 全量证据评审尚未完成；未验证组合不因本索引更新而自动准入。
