---
schema_version: 1
id: ota-m0-device-inventory
type: story
title: 设备基线与支持范围确认
summary: 完成本机 WSL 阶段的环境与容器盘点、支持策略和运行条件确认，并明确后续验证与接管门禁。
status: done
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, baseline, device]
updated_at: 2026-10-23
order: 1
sprint_id: sprint-2026-10-19
story_type: technical
priority: critical
points: 3
assignee: Seeker32
---

# 设备基线与支持范围确认

## 描述

作为 OTA 项目负责人，我希望盘点目标设备、运行时和业务约束并形成支持范围结论，以便 M1 的执行器基于确定的版本、资源和停机假设开发，而不是依赖未确认的默认值。

## 本轮验收范围

2026-10-23 用户明确当前没有试点设备，先用本机 WSL Ubuntu 24.04 测试，应用名单可通过扫描全部容器形成候选。当前验收以 WSL-DEV-01 和连接的 Docker Desktop Engine 为盘点对象；arm64、Debian、Supervisor、真实设备和实际业务接管保留为后续验证范围。

用户确认实际负责人全部为 Seeker32，并接受本机运行方案及阶段期限：兼容性事项在兼容性评审前完成，应用事项在实际接管前完成，真实设备事项在真实试点前完成。此范围与期限确认是本轮结项依据，不代表 M0 总体验收通过或未验证组合已受支持。

## 交付物

- 《设备与支持范围基线》文档：设备分类、版本清单、资源约束、试点范围、停机/RTO 目标和未决项。
- 存量部署盘点表：现有单容器/Compose 应用的资源、配置路径、project name 和接管边界。

## 验收标准

- [x] 记录当前本机环境的 OS/发行版、内核、CPU 架构、systemd、Go、Docker Engine/CLI、Compose 和组件版本；arm64、Debian、Supervisor 及真实设备仍标记未验证，已在[风险清单](../technical/Device-Support-Baseline.md#未决项与风险)落实 Seeker32、获取方式及阶段期限，不以候选值替代实际值。
- [x] 记录 WSL 工作区与 Docker 存储视图容量、当前公网/代理条件、镜像来源、重启与维护规则及健康探针责任方。已确认本机先使用 Docker Hub 公有和本地镜像、沿用当前网络，私有仓库和额外代理按需后续接入；允许容器重建/重启，不自动重启主机；激活前下载校验、保护当前及上一成功版本，空间不足拒绝激活且不自动删除业务卷；Seeker32 负责健康探针提供与执行。见[资源与运行条件](../technical/Device-Support-Baseline.md#资源与运行条件)。
- [x] 与业务方确认当前验证范围、后续试点安排、停机预算、恢复时间目标（RTO）和维护时段口径：2026-10-23 用户明确当前没有试点设备，先用本机 WSL 测试、应用名单后续考虑；4 台先行/扩大至 100 台保留为后续真实试点计划。本机阶段总停机 ≤180 秒、确认失败后 ≤60 秒恢复，暂不固定维护时间、未指定禁用时段。实际试点名单及放量门禁在真实试点前补齐，见[试点范围](../technical/Device-Support-Baseline.md#首批试点范围)。
- [x] 给出最低支持版本与旧版兼容结论：Compose CLI 插件最低版本 5.0.1（2026-10-21 用户确认），5.0.1 为最低边界验证候选、5.6.0 为补充验证候选；低于 5.0.1 的插件及旧版 Python `docker-compose` 不支持，不支持或未验证的组合在预检查拒绝。证据见[运行时支持决策](../technical/Device-Support-Baseline.md#运行时支持决策)，此项为支持策略决策，实际兼容性另由兼容性 Story 验证。
- [x] 盘点当前本机 Docker Engine 中全部容器（包含停止容器）的 project name、镜像、卷、网络、端口和配置路径，明确本轮仅发现、未接管的边界。已发现 1 个 backend Compose 栈候选、共 4 个已停止容器，未发现独立单容器候选；证据见[本机只读盘点](../evidence/Local-Container-Inventory-2026-10-23.md)。实际应用名单仍由用户后续选择，真实设备部署清单在设备可用后补齐。
- [x] 未确认项已列入风险清单，实际负责人均为 Seeker32，获取方式与用户认可的阶段期限明确，并链接到 [M0 证据索引](../evidence/M0-Evidence-Index.md)。期限采用兼容性评审前、实际接管前、真实试点前；不虚构设备到位日期，也不把遗留风险标为实测通过。

## 说明

- 版本矩阵的实测由[运行时兼容性验证与支持矩阵](Story-Compatibility-Matrix.md)完成；本故事负责输入、范围和决策，不替代实测。
- 若目标设备暂时不可用，可先用等价 VM 推进，但必须在基线文档中标注“未在目标设备验证”。
- 设备清单和存量部署信息可能涉及内部拓扑，公开文档只记录支持决策所需的字段，不记录凭证和敏感地址。

## 交付物与证据

- [设备与支持范围基线](../technical/Device-Support-Baseline.md)：本机阶段已生效的范围、运行策略、候选/实测版本及风险门禁。
- [存量部署盘点表](../technical/Existing-Deployment-Inventory.md)：当前 daemon 的全部容器盘点及仅发现、未接管边界。
- [WSL 环境与基础验证](../evidence/WSL-Ubuntu-24.04-Baseline-2026-10-23.md)：系统/资源/运行时、基础测试命令与结果摘录；原始附件缺失已注明并纳入后续兼容性评审前门禁。
- [本机全部容器只读盘点](../evidence/Local-Container-Inventory-2026-10-23.md)：backend 栈四个停止容器的归属、镜像、卷、网络、端口和脱敏配置路径。
- [M0 证据索引](../evidence/M0-Evidence-Index.md)：逐项映射本 Story 的验收证据。

## 本机证据摘要

| 项目 | 实际记录 |
| --- | --- |
| 系统 | Ubuntu 24.04.4 LTS / amd64；内核 6.6.114.1-microsoft-standard-WSL2 |
| 服务管理与 Go | systemd 255.4-1ubuntu8.18，主机状态 running；Go 1.26.0 |
| Docker | Desktop daemon 与 WSL CLI 均为 29.9.2，Compose 5.6.1，containerd v2.4.2，runc 1.5.2 |
| 资源 | 16 个逻辑 CPU，约 15.18 GiB 内存；工作区可用约 875.18 GiB，Docker overlay 存储视图可用约 945.11 GiB，分别记录不相加 |
| 基础验证 | 单容器运行、Compose config/pull/up/ps/down、样例健康检查及配置目录挂载可见性通过；测试容器和网络已清理 |
| 存量盘点 | backend、database、rabbitmq、emqx 均已停止，同属 backend Compose project，作为 1 个应用栈候选；当前未授权接管 |

实际 Go 1.26.0 与候选 1.27.3、实际 Compose 5.6.1 与候选 5.0.1/5.6.0 的差异已显式记录。基础测试不替代最低边界、完整配置子集、SDK、超时/取消、OTA 升级/回滚或停机/RTO 验证。

## 后续阶段门禁

所有事项均由 Seeker32 负责，获取方式与细项见[风险清单](../technical/Device-Support-Baseline.md#未决项与风险)。

| 已确认期限 | 必须补齐的事项 |
| --- | --- |
| 兼容性评审前 | 最低边界及候选版本组合、Go/SDK 和 systemd/Supervisor 等支持方式的验证证据；未验证项不得自动准入 |
| 实际接管前 | 应用名单和授权资源、可用源文件与发布镜像、业务探针/超时、数据兼容/恢复及原部署工具管理权移交；须早于该业务首次 OTA 发布 |
| 真实试点前 | 实际设备与应用标识、arm64/现场版本及资源/网络记录、观察周期、并发和放量门禁 |

## 基线确认与结项记录

- 确认日期：2026-10-23。
- 确认人及实际负责人：Seeker32；文档整理与本机验证执行：本对话中的 Codex。
- 确认方式：用户在本对话中确认当前本机阶段范围、运行方案和上述阶段期限。
- 结论：本 Story 按已确认的本机 WSL 基线范围完成，状态为 `done`，六项验收均有对应证据或经确认的后续门禁。
- 完成边界：真实设备、实际业务接管、完整兼容性及 OTA 实现由后续工作完成；[兼容性 Story](Story-Compatibility-Matrix.md)保持进行中，M0 里程碑目标保持未完成。
