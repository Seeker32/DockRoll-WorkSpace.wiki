---
schema_version: 1
id: ota-milestone-4-extensions
type: milestone
title: M4：扩展能力规划
summary: 基于试点结果评估离线、多架构、自升级及主机维护需求，为后续交付建立独立验收范围。
status: planned
lang: zh-CN
owners: [Team]
tags: [ota, milestone, planning, extensions]
updated_at: 2026-10-16
order: 140
target_date: 2027-01-22
related_sprint_ids: []
goals:
  - id: ota-m4-priorities
    title: 基于试点结果确定扩展能力优先级
    done: false
  - id: ota-m4-feasibility
    title: 完成优先能力的兼容性与恢复风险评估
    done: false
  - id: ota-m4-delivery-scope
    title: 为选定扩展能力建立独立交付和验收计划
    done: false
risk_summary: 各扩展能力工作量差异较大，本里程碑仅验收规划，不代表扩展功能全部实现。
---

# M4：扩展能力规划

## 排期与依赖

依赖 [M3](Milestone-3-Pilot.md)。2027-01-22 为暂定方案评审日期，按试点结束后两周规划估算，须随试点进展调整。尚未安排 Sprint。

## 候选范围

- 多架构和更多 Linux 发行版。
- 离线包导入、签名校验和镜像装载。
- Agent 自升级及独立恢复机制。
- Compose profiles、多文件合并等复杂场景。
- Docker Engine、Compose 插件自身升级及维护窗口。
- 操作系统升级及启动恢复方案。
- 满足业务数据兼容和流量切换条件的零停机发布。

## 交付与验收

| 目标 ID | 交付物 | 验收标准 |
| --- | --- | --- |
| ota-m4-priorities | 扩展需求排序及决策记录 | 每项有需求来源、收益、约束和是否进入后续计划的结论 |
| ota-m4-feasibility | 优先能力技术与恢复评估 | 明确依赖、支持范围、安全边界及失败恢复，不沿用未经验证的应用升级承诺 |
| ota-m4-delivery-scope | 后续独立里程碑及验收计划 | 选定能力拆为明确交付，目标日期按实际容量估算；后续若创建 Sprint/Story，关联现有稳定 ID |

## 完成规则

按评审通过的规划证据更新目标；不以该里程碑完成表示候选功能已经实现。

## 关联文档

- [路线图与技术栈](../technical/roadmap.md)
- [扩展能力检查清单](../milestones.md)
