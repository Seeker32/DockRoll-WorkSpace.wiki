---
schema_version: 1
id: ota-m0-release-samples
type: story
title: 三类参考发布包与 Compose 规则
summary: 交付可校验的单容器、Compose 和配置发布样例，明确 Compose 支持子集、资源归属与存量接管规则。
status: todo
lang: zh-CN
owners: [Team]
tags: [ota, m0, release, compose, samples]
updated_at: 2026-10-18
order: 4
sprint_id: sprint-2026-10-19
story_type: technical
priority: high
points: 5
assignee: Platform Engineer
depends_on: [ota-m0-release-schema]
---

# 三类参考发布包与 Compose 规则

## 描述

作为平台工程师，我希望有三类可校验的参考发布包和明确的 Compose 规则，以便 M1 的执行器直接按样例实现，并在接管存量应用时避免误删共享资源或留下错误服务集合。

## 交付物

- 单容器、Compose、配置三类参考发布包，均包含 `manifest.json` 和对应制品。
- Compose 支持子集与资源归属规则文档。
- 全部样例的校验输出记录。

## 验收标准

- [ ] 单容器样例包含 manifest、镜像 digest、启动参数、网络、挂载、健康检查和资源限制，并通过 schema 校验。
- [ ] Compose 样例包含 2～3 个服务、配置目录挂载、持久化卷和健康检查；固定 app_id 与 project name 映射，所有镜像按 digest 固定，并通过校验。
- [ ] 配置样例包含文件哈希/大小、目标路径、权限与属主、reload 或容器重建策略，并通过校验。
- [ ] 明确 Compose 支持子集：允许的字段、禁止 `build`/远程 `include` 等输入、`version` 字段不作为 Compose v5 的标志；profiles 和多文件合并列为不支持或后续评估。
- [ ] 定义资源归属规则（labels、project name、命名前缀），说明存量 Compose 应用的接管步骤、回滚边界和共享资源保护。
- [ ] 说明新增/删除服务时的期望行为：回滚后恢复正确服务集合，不遗留占用端口的受管服务。
- [ ] 提供一条命令校验全部样例，记录通过结果，并至少保留一个失败样例的拒绝输出。

## 说明

- 样例不包含真实密钥；使用占位引用并在文档中说明替换方式。
- 配置生效策略需覆盖“目录挂载 + reload”和“单文件挂载/重建”两类行为，具体选择由样例演示。
- 不在本故事实现 `compose up` 执行器；M1 按样例实现。
