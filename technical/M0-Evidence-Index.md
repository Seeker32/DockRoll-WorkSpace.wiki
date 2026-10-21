---
schema_version: 1
id: ota-m0-evidence-index
type: technical
title: M0 证据索引
summary: 从设备基线讨论开始汇总 M0 证据，持续标记输入缺口与待评审项。
status: draft
lang: zh-CN
owners: [Team]
tags: [ota, m0, evidence]
updated_at: 2026-10-21
order: 32
area: ota
---

# M0 证据索引

本索引随设备基线 Story 建立，目前仅登记该 Story 的草稿与已确认输入；M0 全量验收映射及正式评审由[M0 证据评审与基线冻结](../stories/Story-Baseline-Review.md)补齐。本索引不代表评审通过。

| M0 目标 | 当前证据 | 状态与缺口 |
| --- | --- | --- |
| ota-m0-device-baseline | [设备与支持范围基线](Device-Support-Baseline.md)、[存量部署盘点表](Existing-Deployment-Inventory.md) | 已记录 2026-10-21 用户输入及计时口径；设备实测、具体版本、业务探针、存量清单及未决项 owner/期限待补齐 |
| ota-m0-release-contract | 尚未登记证据 | 待对应 Story 交付与评审 |
| ota-m0-recovery-design | 尚未登记证据 | 待对应 Story 交付与评审 |

## 设备基线 Story 验收映射

| 验收项 | 证据位置 | 当前结论 |
| --- | --- | --- |
| 设备类别及 OS/内核/架构/systemd/Supervisor/Go/Docker/Compose 版本 | [设备类别与版本清单](Device-Support-Baseline.md#设备类别与版本清单) | 已确认主要为 Ubuntu/Debian、arm64/amd64，具备 systemd 或 Supervisor；具体版本、owner、获取期限待补齐 |
| 磁盘、网络、代理、仓库、维护窗口及健康责任方 | [资源与运行条件](Device-Support-Baseline.md#资源与运行条件) | 待确认 |
| 首批应用与设备范围、停机预算及 RTO | [已确认输入 D-04 至 D-06](Device-Support-Baseline.md#状态与证据)、[计时口径](Device-Support-Baseline.md#停机与恢复计时口径) | 已确认 100 台规划规模及每设备、每应用总停机 ≤180 秒（包含失败回滚），确认升级失败后 ≤60 秒恢复旧版本；试点名单与探针待确认 |
| 最低版本、旧版兼容与拒绝策略 | [运行时支持决策](Device-Support-Baseline.md#运行时支持决策) | 已确定 Compose 最低版本 5.0.1、候选环境及拒绝策略；其他最低版本待实测冻结，兼容性实测属另一 Story |
| 存量资源和接管边界 | [存量部署盘点表](Existing-Deployment-Inventory.md) | 已确认仅管理授权资源、不自动删除业务卷或共享网络、数据恢复另行约定及原工具管理权移交原则；实际应用记录待补齐 |
| 风险 owner、期限及证据链接 | [未决项与风险](Device-Support-Baseline.md#未决项与风险) | 已列缺口并关联本索引；实际 owner 和截止日待指定 |

正式评审尚未进行；[M0 里程碑](../milestones/Milestone-0-Baseline.md)目标保持未完成。
