---
schema_version: 1
id: ota-m0-device-inventory
type: story
title: 设备基线与支持范围确认
summary: 盘点目标设备、运行时与业务约束，形成设备与支持范围基线及存量接管边界。
status: in_progress
lang: zh-CN
owners: [Team]
tags: [ota, m0, baseline, device]
updated_at: 2026-10-21
order: 1
sprint_id: sprint-2026-10-19
story_type: technical
priority: critical
points: 3
assignee: Platform Engineer
---

# 设备基线与支持范围确认

## 描述

作为 OTA 项目负责人，我希望盘点目标设备、运行时和业务约束并形成支持范围结论，以便 M1 的执行器基于确定的版本、资源和停机假设开发，而不是依赖未确认的默认值。

## 交付物

- 《设备与支持范围基线》文档：设备分类、版本清单、资源约束、试点范围、停机/RTO 目标和未决项。
- 存量部署盘点表：现有单容器/Compose 应用的资源、配置路径、project name 和接管边界。

## 验收标准

- [ ] 按设备类别记录 OS/发行版、内核、CPU 架构、服务管理器（systemd 或 Supervisor）、Go、Docker Engine 和 Compose CLI 插件版本；无法获取的项标注 owner、获取方式和截止日，不以假设值替代。
- [ ] 记录磁盘可用空间、网络/代理/私有仓库条件、重启与维护窗口、是否允许停机，以及健康探针的责任方。
- [ ] 与业务方确认首批试点应用与设备范围、停机预算、恢复时间目标（RTO）和不可用时段。
- [ ] 给出最低支持版本与旧版兼容结论：Compose CLI 插件最低版本 5.0.1（2026-10-21 用户确认），5.0.1 为最低边界验证候选、5.6.0 为补充验证候选；低于 5.0.1 的插件及旧版 Python `docker-compose` 不支持，不支持或未验证的组合在预检查拒绝。
- [ ] 盘点存量单容器/Compose 部署的 project name、镜像、卷、网络、端口和配置路径，明确是否接管及接管边界。
- [ ] 未确认项列入风险清单并指定 owner 和截止日；文档链接到 M0 证据索引。

## 说明

- 版本矩阵的实测由[运行时兼容性验证与支持矩阵](Story-Compatibility-Matrix.md)完成；本故事负责输入、范围和决策，不替代实测。
- 若目标设备暂时不可用，可先用等价 VM 推进，但必须在基线文档中标注“未在目标设备验证”。
- 设备清单和存量部署信息可能涉及内部拓扑，公开文档只记录支持决策所需的字段，不记录凭证和敏感地址。

## 交付进展与证据

- [设备与支持范围基线（草稿）](../technical/Device-Support-Baseline.md)：已记录 2026-10-21 用户确认的主要发行版 Ubuntu/Debian、arm64/amd64、systemd 或 Supervisor、新部署及存量接管、单容器与 Compose 应用栈及配置更新、100 台规划规模。每设备、每应用总停机 ≤180 秒（包含失败回滚），确认升级失败后 ≤60 秒恢复旧版本业务；具体探针、现场版本和条件继续讨论。
- [存量部署盘点表（待填）](../technical/Existing-Deployment-Inventory.md)：实际应用、资源和接管边界待采集。
- [M0 证据索引（初稿）](../technical/M0-Evidence-Index.md)：逐项列出本 Story 的证据与缺口。

2026-10-21 后续讨论：用户确认 Compose 最低版本为 5.0.1，现场具体版本暂缺，先选候选版本；确认仅接管授权资源、不自动删除业务卷或共享网络、数据库恢复单独约定及原部署工具管理权移交。已在基线中列出 Ubuntu 24.04 LTS、Debian 13、Docker Engine/CLI 29.9.2、Go 1.27.3 和对应服务管理器候选，并链接官方资料；均未在目标设备验证。

当前未完成验收；未决项 owner 与截止日、运行时版本和存量清单尚未确认，验收勾选保持未完成。
