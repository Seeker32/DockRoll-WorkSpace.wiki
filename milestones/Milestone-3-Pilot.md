---
schema_version: 1
id: ota-milestone-3-pilot
type: milestone
title: M3：可靠性与试点验收
summary: 通过断电及部分升级故障验证，完成灰度发布、缓存治理和真实设备试点验收。
status: planned
lang: zh-CN
owners: [Team]
tags: [ota, milestone, reliability, pilot]
updated_at: 2026-10-16
order: 130
target_date: 2027-01-08
related_sprint_ids: []
goals:
  - id: ota-m3-fault-matrix
    title: 故障矩阵与断电恢复验证通过
    done: false
  - id: ota-m3-rollout-controls
    title: 灰度发布和安全缓存管理通过验收
    done: false
  - id: ota-m3-device-pilot
    title: 真实设备试点达到约定指标并交付运维手册
    done: false
risk_summary: 断电持久化行为、磁盘条件和数据库迁移兼容性可能使实验室结果无法直接覆盖现场。
---

# M3：可靠性与试点验收

## 排期与依赖

依赖 [M2](Milestone-2-Remote-MVP.md)。目标日期暂按 M2 后投入四周估算，未考虑节假日；实际观察周期及试点范围在 M0 确定。尚未安排 Sprint。

## 交付与验收

| 目标 ID | 交付物 | 验收标准 |
| --- | --- | --- |
| ota-m3-fault-matrix | 故障报告与恢复日志 | 完成故障矩阵，特别覆盖 Compose 部分成功、服务增删、配置生效、激活到提交间重启和真实断电；恢复结果有业务探针证据 |
| ota-m3-rollout-controls | 分组灰度、批次并发、失败暂停、空间预留与缓存回收 | 按阈值暂停后续批次；回收不删除当前、上一成功及在途任务所需制品，不删除业务卷 |
| ota-m3-device-pilot | 试点报告、部署及人工恢复手册 | 在约定周期内记录成功率、回滚成功率、耗时、停机和资源占用，满足 M0 约定指标；阻碍发布的问题关闭 |

## 故障范围

以[故障验收矩阵](../milestones.md)为准，包含下载/认证失败、非法制品、磁盘不足、只读文件系统、错误配置、缺少外部资源、容器异常、重复并发任务、上报失败及回滚失败。

断电需在 VM 或目标设备上验证。回滚失败必须停止循环切换、保留诊断并提供可执行人工恢复步骤。

## 完成规则

保存设备与版本信息、复现步骤、预期和实际结果及日志链接。所有目标验收后才更新为完成，不手写完成百分比。

## 关联文档

- [路线图与技术栈](../technical/roadmap.md)
- [下一里程碑：扩展能力规划](Milestone-4-Extensions.md)
