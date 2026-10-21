---
schema_version: 1
id: ota-m0-compat-matrix
type: story
title: 运行时兼容性验证与支持矩阵
summary: 在代表性 Linux 环境验证 Go、Docker Engine 与 Compose CLI 组合，形成可复核的版本矩阵和命令基线。
status: todo
lang: zh-CN
owners: [Team]
tags: [ota, m0, compatibility, docker, compose, go]
updated_at: 2026-10-21
order: 2
sprint_id: sprint-2026-10-19
story_type: technical
priority: critical
points: 5
assignee: Agent Engineer
---

# 运行时兼容性验证与支持矩阵

## 描述

作为 OTA Agent 开发者，我希望在代表性环境实测 Go、Docker Engine 和 Compose CLI 的命令与配置能力，以便版本矩阵、预检查规则和执行方式有可复核依据，而不是只依赖厂商文档。

## 交付物

- 兼容性验证记录：环境信息、命令、预期/实际结果、退出码和日志位置。
- 支持矩阵：最低版本、已验证版本、有条件支持版本和不支持版本。
- Go/Docker SDK 最小验证记录，或留到 M1 的理由与验证计划。

## 验收标准

- [ ] 选定至少一个代表性目标环境（目标设备或等价 VM），记录 OS/发行版、内核、架构、服务管理器（systemd 或 Supervisor）、Go、Docker Engine 和 Compose CLI 插件版本；覆盖范围与遗漏项对照设备基线记录。
- [ ] 以 Compose v5.0.1 为最低边界验证候选、v5.6.0 为补充验证候选，分别验证 `docker compose version --short`、`config`、`pull`、`up -d`、`ps` 和 `down`（不得使用 `down -v`）的命令形式、退出码和关键输出。
- [ ] 用最小 Compose 样例验证计划支持的配置子集：服务、镜像 digest、环境变量、端口、命名卷/绑定挂载、配置目录挂载、健康检查和重启策略；列出不支持或行为不同的字段。
- [ ] 验证 `os/exec.CommandContext` 的超时与取消行为，以及超时后如何核对真实状态；结论供恢复设计使用。
- [ ] 验证 Go 稳定版本与 `github.com/moby/moby/client` 可编译并完成 API 版本协商或 ping；若留到 M1，记录理由、风险、验证计划和临时替代方案。
- [ ] 支持矩阵明确最低版本、已验证版本、有条件支持版本和不支持版本；每个失败项给出阻断、降级或不支持的结论。
- [ ] 验证记录包含代码/脚本版本、设备信息、步骤、预期与实际结果、日志位置，并链接到 M0 证据索引。

## 说明

- 只验证 Agent 计划使用的命令和字段，不追求覆盖 Compose 全部功能；未纳入子集的字段应在矩阵中明确标注。
- 2026-10-21 用户确定 Compose CLI 插件最低版本为 5.0.1，低于此版本的插件及 Python `docker-compose` 不进入首版支持范围；`≥5.0.1` 不意味着全部自动兼容，逐组合记录支持结论。
- 候选 OS、Docker、Go 与服务管理器版本见[设备与支持范围基线](../technical/Device-Support-Baseline.md#候选验证环境)。这些是验证输入，不是现场实测结果；补齐最低边界版本、arm64/amd64 和 systemd/Supervisor 的代表性覆盖，遗漏组合保持未验证。
- 验证脚本和样例可以提交到 M1 代码仓库的 `testdata` 或独立验证目录，但本 Sprint 不实现 Agent 执行器。
