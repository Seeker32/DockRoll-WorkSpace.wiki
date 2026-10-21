---
schema_version: 1
id: ota-milestone-2-remote-mvp
type: milestone
title: M2：远程 MVP
summary: 建立设备认证、远程任务、可信制品分发和状态上报，支持小批边缘设备远程升级。
status: planned
lang: zh-CN
owners: [Team]
tags: [ota, milestone, server, security]
updated_at: 2026-10-16
order: 120
target_date: 2026-12-11
related_sprint_ids: []
goals:
  - id: ota-m2-control-plane
    title: 发布管理服务与设备任务 API 可用
    done: false
  - id: ota-m2-trusted-delivery
    title: 设备认证与签名制品分发通过安全验收
    done: false
  - id: ota-m2-network-recovery
    title: 断网重试与状态收敛通过设备联调
    done: false
risk_summary: 边缘网络、私有仓库凭证和设备身份生命周期未验证可能阻碍远程发布。
---

# M2：远程 MVP

## 排期与依赖

依赖 [M1](Milestone-1-Local-Upgrade.md)。目标日期暂按 M1 后投入三周估算；尚未安排 Sprint。

## 交付与验收

| 目标 ID | 交付物 | 验收标准 |
| --- | --- | --- |
| ota-m2-control-plane | Go 服务、PostgreSQL 模型、管理 API/CLI | 能登记版本、指定设备分配任务、查询进度和审计；取消语义区分切换前后 |
| ota-m2-trusted-delivery | HTTPS、独立设备身份、签名验证和凭证管理 | 可撤销身份；拒绝篡改包、错误签名、越权和重放任务；仓库及敏感配置凭证不出现在日志 |
| ota-m2-network-recovery | 轮询抖动、退避重试和幂等上报 | 小批设备远程发布通过；下载中断不停止旧业务；网络恢复后任务与实际部署收敛，上报失败不触发重复升级 |

## 完成规则

在 M0 约定设备范围内联调并保存证据后更新目标；不得仅凭 API 返回成功认定设备升级完成。

## 关联文档

- [路线图与技术栈](../technical/roadmap.md)
- [详细验收清单](../milestones.md)
- [下一里程碑：可靠性与试点](Milestone-3-Pilot.md)
