---
schema_version: 1
id: ota-m0-baseline-review
type: story
title: M0 证据评审与基线冻结
summary: 汇总 M0 验收证据，完成评审并仅在通过后更新里程碑目标状态。
status: todo
lang: zh-CN
owners: [Team]
tags: [ota, m0, review, acceptance]
updated_at: 2026-10-18
order: 6
sprint_id: sprint-2026-10-19
story_type: technical
priority: high
points: 2
assignee: Tech Lead
depends_on: [ota-m0-device-inventory, ota-m0-compat-matrix, ota-m0-release-schema, ota-m0-release-samples, ota-m0-recovery-security]
---

# M0 证据评审与基线冻结

## 描述

作为项目负责人，我希望按 M0 验收标准汇总和评审证据，以便三个目标只在有可复核证据时标记完成，并让遗留风险进入下一 Sprint。

## 交付物

- M0 证据索引：验收项到文档、样例、验证记录和评审记录的映射。
- 评审记录：参与人、日期、结论、遗留问题 owner 和截止日。
- M0 里程碑 frontmatter 的更新（仅在验收通过时）。

## 验收标准

- [ ] 建立证据索引，逐项映射 M0 三个目标和[里程碑验收清单](../milestones.md#m0方案与设备基线冻结)到具体文档、样例、验证记录和评审记录。
- [ ] 组织评审，记录参与人、日期、结论（通过/有条件通过/不通过）及每个遗留问题的 owner 和截止日。
- [ ] 对照验收标准检查：设备与版本矩阵、停机/RTO、发布清单与三类样例、Compose 接管/归属/增删、每步恢复、幂等互斥、签名信任、回滚授权和人工边界。
- [ ] 仅在全部验收通过后更新 M0 的 `goals[].done` 和 `status`；未通过项保持 `false`，在 Sprint Review 中说明差距和后续安排。
- [ ] 更新 M0 的 `related_sprint_ids`、`updated_at` 和排期说明；如需调整目标日期，记录原因和新日期。
- [ ] 运行门户内容校验（`pnpm validate:content`），确认无重复 ID、缺失引用或断链。

## 说明

- 评审通过不等于实现完成；M0 只冻结方案和基线，代码实现从 M1 开始。
- 证据缺失时不得用“已讨论”或“口头确认”代替；可以记录为有条件通过，但对应 `goals[].done` 保持 `false`。
- 评审记录可以放在本故事文档的“评审结论”章节，或链接到独立技术文档。
