---
schema_version: 1
id: ota-m0-compat-matrix
type: story
title: 运行时兼容性验证与支持矩阵
summary: 在代表性 Linux 环境验证 Go、Docker Engine 与 Compose CLI 组合，形成可复核的版本矩阵和命令基线。
status: done
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, compatibility, docker, compose, go]
updated_at: 2026-10-24
order: 2
sprint_id: sprint-2026-10-19
story_type: technical
priority: critical
points: 5
assignee: Seeker32
---

# 运行时兼容性验证与支持矩阵

## 描述

作为 OTA Agent 开发者，我希望在代表性环境实测 Go、Docker Engine 和 Compose CLI 的命令与配置能力，以便版本矩阵、预检查规则和执行方式有可复核依据，而不是只依赖厂商文档。

## 交付物

- 兼容性验证记录：环境信息、命令、预期/实际结果、退出码和日志位置。
- 支持矩阵：最低版本、已验证版本、有条件支持版本和不支持版本。
- Go/Docker SDK 最小验证记录，或留到 M1 的理由与验证计划。

## 验收标准

- [x] 选定 WSL-DEV-01（Ubuntu 24.04.4 LTS、WSL2 内核 `6.6.114.1-microsoft-standard-WSL2`、amd64、systemd 255.4、Go 1.26.0、Docker Engine/CLI 29.9.2、Compose 5.6.1）作为代表性等价环境，并分别实测 Compose 5.0.1/5.6.0/5.6.1 二进制。与设备基线对照：amd64 已覆盖；原生 arm64、Debian 13、Supervisor 和真实设备未覆盖，保持未验证并阻断准入。环境与遗漏项见[验证记录](../evidence/Compatibility-Matrix-2026-10-24.md#环境)和[支持矩阵](../technical/Compatibility-Matrix.md#覆盖与遗漏对照设备基线)。
- [x] Compose 5.0.1（最低边界）、5.6.0（补充候选）和 5.6.1（现场实际）均完成 `version --short`、`config`、`pull`、`up -d`、`ps`（含 `--format json`、`-q`）和 `down` 的命令形式、退出码与关键输出检查，每个组合 41/41 通过；`down` 未使用 `-v`，命名卷在 `down` 后保留。arm64 发布二进制另做了模拟 CLI 验证，但不作为原生 arm64 结论。证据：[矩阵汇总](../../verification/compat-2026-10-24/logs/20261024T113000/summary.txt)、[支持矩阵](../technical/Compatibility-Matrix.md#命令基线)。
- [x] 用最小样例验证服务、镜像 digest、环境变量/env_file、端口、命名卷与绑定挂载、配置目录只读挂载、健康检查和重启策略；宿主机更新对绑定挂载和配置目录可见，命名卷跨服务共享。`deploy` 限额、profiles 和未知字段的行为另有记录；不支持/未纳入首版的字段列在[配置子集](../technical/Compatibility-Matrix.md#配置子集)与[字段支持](../technical/Compatibility-Matrix.md#有条件支持与不在首版子集)。
- [x] 验证 `os/exec.CommandContext` 3 秒超时：默认 kill 返回 `signal: killed`，自定义 SIGINT 返回退出码 130；两种情况 CLI 退出后容器仍在运行，必须通过 `docker compose ps --all` 和按 project 标签的 `docker ps -a` 核对真实状态，再执行 `down`（不使用 `-v`）。结论供恢复设计使用，见[超时、取消与恢复核对](../technical/Compatibility-Matrix.md#超时取消与恢复核对)。
- [x] Go 1.27.3（候选）和本机 Go 1.26.0 均可编译并运行 `github.com/moby/moby/client` v0.6.2 探测：`Ping` 协商成功，客户端与 Engine 的 API 均为 1.56（Engine 最小 API 1.40），只读 `ContainerList` 正常；未留到 M1。证据：[SDK 验证](../evidence/Compatibility-Matrix-2026-10-24.md#gosdk-验证)。
- [x] [支持矩阵](../technical/Compatibility-Matrix.md#支持矩阵)明确最低版本 5.0.1、已验证版本 5.0.1/5.6.0/5.6.1（amd64）、有条件支持项（profiles、deploy 限额、arm64 仅模拟）和不支持项（`<5.0.1`、Python `docker-compose`、未知字段、原生 arm64/Debian/Supervisor 未验证组合）；失败项均给出阻断、降级或不支持的结论。
- [x] [验证记录](../evidence/Compatibility-Matrix-2026-10-24.md)包含运行时间、wiki HEAD `99fa192`、脚本/样例/二进制 SHA-256、环境、每个组合的 41 项检查、步骤、预期与实际、退出码和原始日志位置，并已链接到 [M0 证据索引](../evidence/M0-Evidence-Index.md)。

## 说明

- 只验证 Agent 计划使用的命令和字段，不追求覆盖 Compose 全部功能；未纳入子集的字段应在矩阵中明确标注。
- 2026-10-21 用户确定 Compose CLI 插件最低版本为 5.0.1，低于此版本的插件及 Python `docker-compose` 不进入首版支持范围；`≥5.0.1` 不意味着全部自动兼容，逐组合记录支持结论。
- 候选 OS、Docker、Go 与服务管理器版本见[设备与支持范围基线](../technical/Device-Support-Baseline.md#候选验证环境)。这些是验证输入，不是现场实测结果；补齐最低边界版本、arm64/amd64 和 systemd/Supervisor 的代表性覆盖，遗漏组合保持未验证。
- 验证脚本和样例可以提交到 M1 代码仓库的 `testdata` 或独立验证目录，但本 Sprint 不实现 Agent 执行器。

## 临时环境基础验证进展

2026-10-23 用户指定 WSL Ubuntu 24.04，并启用 Docker Desktop 集成。已记录[环境与基础测试证据](../evidence/WSL-Ubuntu-24.04-Baseline-2026-10-23.md)：客户端 Ubuntu 24.04.4/amd64、Go 1.26.0、systemd 255.4；daemon 为 Docker Desktop Engine 29.9.2，Compose CLI 为 5.6.1。

已完成独立单容器运行及 Compose `config`、`pull`、`up -d`、`ps`、`down` 的基础调用、健康检查和目录挂载配置可见性测试，测试容器和网络清理通过；[命令与结果摘录](../evidence/WSL-Ubuntu-24.04-Baseline-2026-10-23.md#独立项目基础验证)仍在。设备基线结项校验时，原执行脚本及结果/配置附件曾不在工作区；2026-10-24 已重建样例、重跑并保存完整原始日志，见[兼容性验证记录](../evidence/Compatibility-Matrix-2026-10-24.md)。上述摘录只保留为历史基础证据。

上述 2026-10-23 内容是当前实际版本 5.6.1 的补充基础证据，不替代本轮完整结论。2026-10-24 已完成 5.0.1 最低边界、5.6.0 原候选、完整配置子集、命令超时/取消和 SDK/API 协商验证；原生 arm64、Debian、Supervisor、真实设备及 OTA 升级/回滚仍未验证，见下方结项记录。

## 交付物与证据

| 交付物 | 位置 |
| --- | --- |
| 支持矩阵（最低/已验证/有条件/不支持及失败结论） | [运行时兼容性支持矩阵](../technical/Compatibility-Matrix.md) |
| 验证记录（环境、命令、预期实际、退出码、日志索引） | [运行时兼容性验证记录（2026-10-24）](../evidence/Compatibility-Matrix-2026-10-24.md) |
| 原始日志、脚本与样例 | [compat-2026-10-24](../../verification/compat-2026-10-24/)（汇总见 [summary.txt](../../verification/compat-2026-10-24/logs/20261024T113000/summary.txt)） |
| M0 证据映射 | [M0 证据索引](../evidence/M0-Evidence-Index.md) |

## 本轮验证结果（2026-10-24）

| 项目 | 结果 |
| --- | --- |
| Compose 命令/配置矩阵 | 5.0.1、5.6.0、5.6.1 × amd64/arm64，6 个组合各 41/41 项检查通过；arm64 仅为 arm64 CLI 在模拟容器中执行，不能证明原生 arm64 |
| 配置子集 | 多服务与健康依赖、固定 digest、环境变量/env_file、回环端口、命名卷、绑定挂载、只读配置目录、健康检查和重启策略均通过；`down` 未使用 `-v`，命名卷保留 |
| 字段与版本差异 | `deploy` 限额在实测版本默认生效；profiles 默认不激活；未知字段使 `config` 退出 1；Compose 5.0.0 低于最低边界，预检查拒绝 |
| 超时/取消 | 默认 kill 与 SIGINT 均只结束 CLI，容器仍在运行；必须用 `compose ps --all` 和 project 标签核对真实状态后再决定重试/回滚 |
| Go/SDK | Go 1.27.3 与本机 1.26.0 均可编译并运行 `github.com/moby/moby/client` v0.6.2；ping/协商 API 均为 1.56 |
| 未覆盖 | 原生 arm64、Debian 13、Supervisor、真实设备、OTA 升级/回滚和停机/RTO；未验证组合不自动准入 |

## 结项记录

- 完成日期：2026-10-24；实际负责人：Seeker32；执行与记录：本对话中的 Codex。
- 结论：本 Story 按用户确认的本机 WSL 等价环境范围完成，所有验收项均有对应证据或明确的未验证边界；状态置为 `done`。
- 完成边界：本 Story 冻结的是运行时命令、配置子集和 SDK 证据，不实现 Agent 执行器，不替代真实设备、原生 arm64、Debian、Supervisor、应用升级/回滚或 M0 全量评审；[M0 证据索引](../evidence/M0-Evidence-Index.md)中的里程碑目标仍由证据评审 Story 判定。
