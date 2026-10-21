---
schema_version: 1
id: ota-wiki-overview
type: overview
title: 边缘端 OTA 项目 Wiki
summary: 边缘 Linux OTA 项目的范围、路线图、技术栈与里程碑导航。
status: draft
lang: zh-CN
owners: [Team]
tags: [ota, delivery, roadmap]
updated_at: 2026-10-21
order: 10
area: delivery
---

# 边缘端 OTA 项目 Wiki

本项目使用 Go，为边缘 Linux 主机提供 Docker 单容器、Docker Compose 应用栈及配置文件的 OTA 升级能力。

## 文档导航

- [Sprint 2026-10-19：M0 基线冻结](sprints/Sprint-2026-10-19.md)：当前迭代的目标、故事、依赖和风险。
- [路线图与技术栈](technical/roadmap.md)：范围、架构、技术选择与阶段安排。
- [里程碑与验收标准](milestones.md)：交付清单、阶段依赖和故障验证要求。
- [M0：方案与设备基线冻结](milestones/Milestone-0-Baseline.md)
- [M1：本地升级闭环](milestones/Milestone-1-Local-Upgrade.md)
- [M2：远程 MVP](milestones/Milestone-2-Remote-MVP.md)
- [M3：可靠性与试点验收](milestones/Milestone-3-Pilot.md)
- [M4：扩展能力规划](milestones/Milestone-4-Extensions.md)

## 规划状态

- 更新日期：2026-10-18。
- 当前状态：规划草案；文档中的任务尚未验收，不代表已有实现。
- 当前 Sprint：[Sprint 2026-10-19](sprints/Sprint-2026-10-19.md)（M0 基线冻结），2026-10-19 至 2026-10-23；容量 26 点，按 2 名开发者（含技术负责人职责）投入暂估。
- 第一版包含 Compose 应用栈升级；Docker Engine、Compose 插件自身和操作系统升级列为后续能力。
- 项目时间估算以 1～2 名熟悉 Go、Docker 的开发者为假设；本 Sprint 容量按 2 名开发者（含技术负责人职责）暂估。以上均需在设备基线和人员确定后重新评估，M1～M4 的目标日期尚未按实际容量重新核定。

## 文档维护约定

遵循 [Authoring Guide](guides/Authoring-Guide.md)。每页使用 YAML frontmatter 和稳定 ID；里程碑状态与目标完成情况只在对应里程碑文件的 frontmatter 维护，进度由门户推导。验收前不得将目标标记为完成。

里程碑目标日期为暂定排期，详见各文件说明。M0 已排入 Sprint 2026-10-19；M1～M4 尚未安排 Sprint，`related_sprint_ids` 保持空数组，不创建占位 Sprint 或悬空关联。Sprint 进度由 `stories/` 中的故事状态和点数推导，不手写完成率。

门户通过 `.project-portal.yaml` 读取 `.wiki` source；`pnpm validate:content` 当前通过，新增或修改文档后需重新校验。
