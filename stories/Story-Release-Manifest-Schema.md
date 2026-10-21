---
schema_version: 1
id: ota-m0-release-schema
type: story
title: 发布清单 schema v1 与校验
summary: 定义带版本的发布清单 schema、字段规则和机器可执行校验，使不合规发布在激活前被拒绝。
status: todo
lang: zh-CN
owners: [Team]
tags: [ota, m0, release, schema]
updated_at: 2026-10-18
order: 3
sprint_id: sprint-2026-10-19
story_type: technical
priority: critical
points: 5
assignee: Agent Engineer
---

# 发布清单 schema v1 与校验

## 描述

作为发布工程师，我希望有一个带版本、可机器校验的发布清单 schema，以便设备端在激活前拒绝不合规发布，并让管理服务、构建流水线和 Agent 共享同一契约。

## 交付物

- `manifest.json` schema v1 和字段规则文档。
- JSON Schema 校验器/命令，以及合法与非法样例。
- schema 兼容与演进规则。

## 验收标准

- [ ] schema v1 至少包含：schema_version、release_id、app_id、release_type（single_container/compose/config）、兼容性条件（OS/架构、最低 Agent/Docker/Compose）、镜像 digest、配置/文件哈希与大小、启动规格、配置生效策略、健康检查与观察窗口、回滚策略和签名信息。
- [ ] 明确必填/可选字段、类型、枚举、默认值、未知字段处理策略，以及 schema 版本演进和向后兼容规则。
- [ ] 规定镜像必须按 digest 固定、配置文件按哈希和大小校验、密钥只允许受控引用且禁止内联；给出违规示例。
- [ ] 规定 app_id 与 Compose project name 的映射、资源归属字段或约束，以及存量接管和服务增删需要的清单信息。
- [ ] 提供 JSON Schema 和一条机器可执行校验命令，合法/非法样例均能返回包含字段路径和原因的错误。
- [ ] 非法样例至少覆盖：缺失必填字段、镜像未按 digest 固定、哈希或大小不符、未知字段、内联密钥；均被拒绝。
- [ ] schema 与规则完成评审，评审记录和样例链接到 M0 证据索引。

## 说明

- schema 只描述发布目标和执行契约，不包含业务数据迁移或数据库变更承诺。
- 字段名使用稳定的英文标识；错误信息需包含字段路径和原因，便于日志定位。
- 与[三类参考发布包](Story-Release-Packages.md)共用同一套合法/非法样例，避免 schema 与样例脱节。
