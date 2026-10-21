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
| ota-m0-device-baseline | [设备与支持范围基线](../technical/Device-Support-Baseline.md)、[存量部署盘点表](../technical/Existing-Deployment-Inventory.md) | 已记录 2026-10-21 用户输入及计时口径；设备实测、具体版本、业务探针、存量清单及未决项 owner/期限待补齐 |
| ota-m0-release-contract | 尚未登记证据 | 待对应 Story 交付与评审 |
| ota-m0-recovery-design | 尚未登记证据 | 待对应 Story 交付与评审 |

## 设备基线 Story 验收映射

| 验收项 | 证据位置 | 当前结论 |
| --- | --- | --- |
| 设备类别及 OS/内核/架构/systemd/Supervisor/Go/Docker/Compose 版本 | [设备类别与版本清单](../technical/Device-Support-Baseline.md#设备类别与版本清单) | 已确认主要为 Ubuntu/Debian、arm64/amd64，具备 systemd 或 Supervisor；具体版本、owner、获取期限待补齐 |
| 磁盘、网络、代理、仓库、维护窗口及健康责任方 | [资源与运行条件](../technical/Device-Support-Baseline.md#资源与运行条件)、[健康检查责任](../technical/Device-Support-Baseline.md#健康检查责任与待补输入) | 已确认公网、考虑镜像仓库、首版在线升级及后续离线、暂不固定维护时间、允许重启容器；应用方提供探针、OTA 执行的分工已确认，磁盘、代理、仓库/认证细节、实际人员及具体探针待补齐 |
| 首批应用与设备范围、停机预算及 RTO | [已确认输入 D-04 至 D-06](../technical/Device-Support-Baseline.md#状态与证据)、[计时口径](../technical/Device-Support-Baseline.md#停机与恢复计时口径)、[首批试点范围](../technical/Device-Support-Baseline.md#首批试点范围) | 已确认 4 台代表设备先行、通过后分批扩大到 100 台；每设备、每应用总停机 ≤180 秒（包含失败回滚），确认升级失败后 ≤60 秒恢复旧版本；实际试点名单、观察周期、放量门禁与探针待确认 |
| 最低版本、旧版兼容与拒绝策略 | [运行时支持决策](../technical/Device-Support-Baseline.md#运行时支持决策) | 已确定 Compose 最低版本 5.0.1、候选环境及拒绝策略；其他最低版本待实测冻结，兼容性实测属另一 Story |
| 存量资源和接管边界 | [存量部署盘点表](../technical/Existing-Deployment-Inventory.md) | 已确认仅管理授权资源、不自动删除业务卷或共享网络、数据恢复另行约定及原工具管理权移交原则；实际应用记录待补齐 |
| 风险 owner、期限及证据链接 | [未决项与风险](../technical/Device-Support-Baseline.md#未决项与风险) | 已列缺口并关联本索引；用户表示当前尚无负责人及期限，保留未验收状态 |

## 当前交付结论

2026-10-21 本轮讨论已记录范围与支持策略、候选环境、停机及恢复目标、4 台先行的试点计划、接管原则和健康检查角色分工。离线升级安排到后续阶段。

Story 保持 `in_progress`：现场版本/资源、实际试点和存量应用清单、具体健康探针，以及未决项实际 owner/截止日尚未取得。后续补齐步骤见[当前交付与后续验收](../technical/Device-Support-Baseline.md#当前交付与后续验收)。

正式评审尚未进行；[M0 里程碑](../milestones/Milestone-0-Baseline.md)目标保持未完成。
