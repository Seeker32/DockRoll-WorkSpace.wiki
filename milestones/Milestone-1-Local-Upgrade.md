---
schema_version: 1
id: ota-milestone-1-local-upgrade
type: milestone
title: M1：本地升级闭环
summary: 在本地完成 Docker、Compose、配置及联合升级，验证健康观察、版本回滚和重启恢复。
status: planned
lang: zh-CN
owners: [Team]
tags: [ota, milestone, agent, docker, compose]
updated_at: 2026-10-16
order: 110
target_date: 2026-11-20
related_sprint_ids: []
goals:
  - id: ota-m1-agent-engine
    title: Agent 与持久化升级引擎完成本地运行
    done: false
  - id: ota-m1-executors
    title: 单容器、Compose 和配置执行器通过升级验收
    done: false
  - id: ota-m1-recovery
    title: 失败回滚、重复任务和重启恢复通过验证
    done: false
risk_summary: Compose 多服务更新不具备原子性，配置挂载及资源归属处理不当会造成部分升级或回滚遗漏。
---

# M1：本地升级闭环

## 排期与依赖

依赖 [M0](Milestone-0-Baseline.md)。目标日期暂按 M0 后投入四周估算，并非交付承诺；尚未安排 Sprint。

## 交付与验收

| 目标 ID | 交付物 | 验收标准 |
| --- | --- | --- |
| ota-m1-agent-engine | Go Agent、CLI、systemd 安装说明、SQLite 状态存储 | 可本地提交发布；持久化步骤意图和结果；主机级互斥生效；制品校验完成后才允许切换 |
| ota-m1-executors | Docker、Compose、配置执行器及样例 | 单容器与独立配置均升级成功；2～3 服务的 Compose 应用完成镜像、配置及联合升级，验证数据卷可访问和配置真实生效 |
| ota-m1-recovery | 回滚机制、恢复记录与故障报告 | 启动失败或业务探针失败时恢复旧镜像、配置及启动规格；重复任务不创建另一套应用；杀死 Agent 或重启后可收敛；回滚失败进入人工处理状态 |

## 实施边界

固定 Compose project name 和显式路径；预拉取全部镜像后执行更新；配置变化按策略 reload 或重建。禁止删除业务数据卷。回滚需核对新增/删除服务以及项目资源归属。

数据迁移和外部副作用由业务单独设计。实际断电测试在 M3 验收；M1 不将正常退出或进程被杀等同于断电验证。

## 完成规则

按目标保存验证证据，通过后更新 `goals`；全部验收后填写实际完成日期，门户从目标状态计算进度。

## 关联文档

- [路线图与技术栈](../technical/roadmap.md)
- [详细验收清单](../milestones.md)
- [下一里程碑：远程 MVP](Milestone-2-Remote-MVP.md)
