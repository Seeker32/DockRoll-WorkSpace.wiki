---
schema_version: 1
id: ota-milestone-0-baseline
type: milestone
title: M0：方案与设备基线冻结
summary: 固定目标设备、发布协议、Compose 支持范围和故障恢复设计，为本地升级闭环提供可验证输入。
status: planned
lang: zh-CN
owners: [Team]
tags: [ota, milestone, architecture, baseline]
updated_at: 2026-10-21
order: 100
target_date: 2026-10-23
related_sprint_ids: [sprint-2026-10-19]
goals:
  - id: ota-m0-device-baseline
    title: 设备与运行时兼容基线通过验证
    done: false
  - id: ota-m0-release-contract
    title: 发布协议与 Compose 支持范围完成评审
    done: false
  - id: ota-m0-recovery-design
    title: 状态机、安全及恢复方案完成评审
    done: false
risk_summary: 已确认停机与恢复口径、Compose 最低版本及接管原则；现场版本、设备与应用清单、资源条件和团队容量仍待确认，可能影响验证及排期。
---

# M0：方案与设备基线冻结

## 排期与依赖

无前置里程碑。已排入 [Sprint 2026-10-19](../sprints/Sprint-2026-10-19.md)（2026-10-19 至 2026-10-23），按 2 名开发者（含技术负责人职责）、26 点容量暂估。目标日期暂维持 2026-10-23；设备、人员和外部输入尚待 kickoff 确认，确认后重新核定容量和日期。

## 交付与验收

| 目标 ID | 交付物 | 验收标准 |
| --- | --- | --- |
| ota-m0-device-baseline | OS/架构、Go、Docker、Compose 版本矩阵与验证记录 | Compose 最低版本为 v5.0.1，以 v5.0.1 验证最低边界、v5.6.0 补充验证 `docker compose` 命令、配置及目标 Docker Engine 组合；明确旧版兼容范围、试点范围、磁盘条件、停机及恢复目标 |
| ota-m0-release-contract | 发布清单 schema，单容器、Compose、配置样例包 | 样例可校验；明确镜像 digest、配置哈希、密钥引用、资源归属、存量接管和服务增删规则 |
| ota-m0-recovery-design | 状态机、持久化、安全与恢复设计 | 说明每步中断后的核对和恢复动作，定义幂等、互斥、签名信任、回退授权及人工处置边界 |

## 完成规则

每个目标通过上述验收并附证据后，才将相应 `goals[].done` 改为 `true`；全部通过后设置 `status: completed` 并填写实际 `completed_date`。

## 关联文档

- [当前 Sprint：M0 基线冻结](../sprints/Sprint-2026-10-19.md)
- [路线图与技术栈](../technical/roadmap.md)
- [详细验收清单](../milestones.md#m0方案与设备基线冻结)
- [设备与支持范围基线（候选环境及已确认决策）](../technical/Device-Support-Baseline.md)
- [M0 证据索引](../technical/M0-Evidence-Index.md)
- [下一里程碑：本地升级闭环](Milestone-1-Local-Upgrade.md)
