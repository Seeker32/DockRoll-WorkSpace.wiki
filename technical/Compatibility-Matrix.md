---
schema_version: 1
id: ota-compatibility-matrix
type: technical
title: 运行时兼容性支持矩阵
summary: 基于 WSL-DEV-01 与 Docker Desktop Engine 的实测结果，冻结 Compose、Docker Engine、Go 和 SDK 的已验证、有条件支持、不支持版本及准入规则。
status: active
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, compatibility, docker, compose, go]
updated_at: 2026-10-24
order: 29
area: ota
---

# 运行时兼容性支持矩阵

## 状态与证据

2026-10-24 在用户指定的 WSL-DEV-01（Ubuntu 24.04.4 LTS / amd64）上，对 Compose CLI 5.0.1（最低边界）、5.6.0（补充候选）和 5.6.1（现场实际），以及 Docker Engine 29.9.2、Go 1.27.3/1.26.0 和 `github.com/moby/moby/client` 完成了当前 Sprint 范围内的实测。每个 Compose 版本/架构组合通过 41 项命令、配置和清理检查；字段探测、超时/取消和 SDK 探测分别通过。

本矩阵只覆盖 Agent 计划使用的命令与配置子集，不表示 Compose 全部功能、真实设备、Debian、原生 arm64、Supervisor 或 OTA 升级/回滚已经验证。所有结论、原始日志和复现脚本见[运行时兼容性验证记录（2026-10-24）](../evidence/Compatibility-Matrix-2026-10-24.md)。

## 验证环境

| 项目 | 实测值 |
| --- | --- |
| 环境标识 | WSL-DEV-01（WSL2 中的 Ubuntu，非目标设备） |
| OS / 内核 | Ubuntu 24.04.4 LTS（Noble）；`6.6.114.1-microsoft-standard-WSL2` |
| 架构 | amd64（x86_64）；arm64 仅做 CLI 用户态模拟，见下文 |
| 服务管理 | systemd 255.4-1ubuntu8.18，主机状态 `running`；未安装 Supervisor |
| Docker CLI / Engine | 29.9.2；API 1.56，最小 API 1.40；Docker Desktop 4.96.3 (244472) |
| Engine 组件 | containerd v2.4.2；runc 1.5.2；docker-init 0.19.0；存储驱动 `overlayfs` |
| 已安装 Compose 插件 | 5.6.1（`/usr/local/lib/docker/cli-plugins/docker-compose`） |
| Go | 本机 1.26.0；验证用候选工具链 1.27.3 |
| 平台限制 | 当前用户无 root/sudo；未安装 Supervisor，无法在本轮验证其开机拉起或 Agent 生命周期 |

Compose 版本通过 `DOCKER_CONFIG` 指向独立插件目录切换；5.6.1 下载二进制的 SHA-256 与已安装 Docker Desktop 插件完全一致（`47737f…`），见[工具与哈希](../evidence/Compatibility-Matrix-2026-10-24.md#工具与哈希)。arm64 验证是把 arm64 Compose 发布二进制放入 `--platform linux/arm64` 的模拟容器，让它连接 amd64 Engine；测试容器的镜像仍为 amd64，因此只能证明 arm64 CLI 二进制的启动与命令行为，不能证明原生 arm64 内核/Engine。

## 支持矩阵

### 版本边界

| 对象 | 边界 | 状态 | 结论与证据 |
| --- | --- | --- | --- |
| Compose CLI 插件 | 最低 **5.0.1** | 已验证（amd64） | 6 条命令与配置子集全部通过，作为最低边界准入；[5.0.1/amd64 结果](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.0.1-amd64/summary.json) |
| Compose CLI 插件 | 5.6.0（补充候选） | 已验证（amd64） | 通过同一套检查；[5.6.0/amd64 结果](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.6.0-amd64/summary.json) |
| Compose CLI 插件 | 5.6.1（现场实际） | 已验证（amd64） | 通过同一套检查；与已安装插件二进制一致；[5.6.1/amd64 结果](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.6.1-amd64/summary.json) |
| Compose CLI 插件 | `<5.0.1`（含 5.0.0） | 不支持 | 预检查必须拒绝；5.0.0 二进制只做了版本判定，未执行升级命令；[5.0.0 结果](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.0.0-amd64/summary.json) |
| Python `docker-compose` | 旧命令 | 不支持 | 首版不调用、不回退；本机 PATH 中的 `docker-compose` 实际是 5.6.1 插件符号链接，Python `compose` 模块不存在 |
| Docker Engine | 29.9.2 | 已验证 | 与 5.0.1/5.6.0/5.6.1 的命令、配置和 SDK 组合通过 |
| Docker Engine | 其他版本 | 未验证 | 未取得证据前拒绝准入，不按 API 版本推断全部兼容 |
| Go 构建工具链 | 1.27.3（候选） | 已验证 | 编译 SDK 探测程序并完成 API 协商；见[SDK 结果](../evidence/Compatibility-Matrix-2026-10-24.md#gosdk-验证) |
| Go 构建工具链 | 1.26.0（本机实际） | 已验证 | 同一源码和 SDK 版本可编译并协商成功；与候选 1.27.3 的差异显式记录 |
| `github.com/moby/moby/client` | v0.6.2 | 已验证 | 客户端最大 API 1.56、最小 API 1.40；ping 与协商结果均为 1.56 |

### 环境覆盖

| 组合 | 状态 | 结论 |
| --- | --- | --- |
| Ubuntu 24.04 amd64 + Engine 29.9.2 + Compose 5.0.1/5.6.0/5.6.1 | 已验证 | 本 Sprint 的命令与配置子集通过；WSL2 不等同真实目标设备 |
| Ubuntu/Debian 原生 arm64 | 未验证（阻断准入） | 仅验证了 arm64 CLI 二进制的模拟执行；原生内核、Engine、容器和现场设备均未验证 |
| Debian 13（trixie） | 未验证（阻断准入） | 未创建环境 |
| systemd 255.4 | 已记录 | 主机 systemd 正常运行；Agent 开机启动、退出拉起和重启状态核对属于 M1/Q-09，未在本轮验证 |
| Supervisor 4.2.5 | 未验证（阻断准入） | 当前环境无 Supervisor，且无 root 权限安装；不能把“未发现”当作已支持 |
| 真实试点设备 | 未验证 | 真实设备、现场应用和 arm64 验证在真实试点前补齐 |

### 有条件支持与不在首版子集

| 对象 | 观察 | 结论 |
| --- | --- | --- |
| Compose `profiles` | 默认只启动 `base`；显式 `--profile debug` 才包含 `extra`；默认 `up -d` 只创建 1 个容器 | 有条件支持：OTA 发布清单必须显式声明并传递 profile，不能假设默认激活 |
| `deploy.resources.limits` | 3 个版本在 `up -d` 后均写入 `NanoCpus=500000000`、`Memory=67108864`；加不加 `--compatibility` 相同 | 运行时行为已确认，但不属于首版子集；若纳管须新增 schema 与验证，不能默认依赖或忽略 |
| `x-` 扩展字段 | 主样例的 `x-ota-owner` 在 `config` 输出中保留 | 容忍但不解释；不作为执行语义 |
| `version` 顶层字段 | 样例包含 `version: "3.9"`，但同一文件还有未知字段，未单独隔离其行为 | 视为过时字段；不属于首版子集，发布清单不输出该字段 |
| `build`、`extends`、`develop`、`secrets`、`configs`、`deploy.replicas`、`container_name`、`scale`、`platform`、`pull_policy`、external 网络、Swarm | 未做运行验证 | 不在首版子集；仅凭 Compose 接受配置不能视为 OTA 支持 |

## 命令基线

每个版本在独立 project name 下执行，命令均以退出码和原始输出记录。`ps` 分别验证了人类可读输出、`--format json` 和 `-q`；`down` 未使用 `-v`。

| 命令 | 5.0.1 | 5.6.0 | 5.6.1 | 关键输出 |
| --- | --- | --- | --- | --- |
| `docker compose version --short` | 0 | 0 | 0 | 分别输出 `5.0.1`、`5.6.0`、`5.6.1` |
| `docker compose config --quiet` | 0 | 0 | 0 | 配置可解析 |
| `docker compose config` | 0 | 0 | 0 | 解析出 digest、`APP_VERSION=1`、`127.0.0.1:<port>`、健康检查和 `restart: unless-stopped` |
| `docker compose config --format json` | 0 | 0 | 0 | JSON 中 `services.web.image` 等于固定 digest |
| `docker compose pull` | 0 | 0 | 0 | 按 digest 拉取，未改用可变 tag |
| `docker compose up -d` | 0 | 0 | 0 | `web` 健康后启动 `worker`（`depends_on: service_healthy`） |
| `docker compose ps` / `ps --format json` / `ps -q` | 0 | 0 | 0 | `web` 为 `running`/`healthy`，`worker` 为 `running` |
| `docker compose exec -T …`（辅助探针） | 0 | 0 | 0 | 环境变量、配置目录、卷内容符合预期 |
| `docker compose down` | 0 | 0 | 0 | 删除本次容器和默认网络；命名卷保留；未使用 `-v` |

每个组合共 41 项检查，结果全部通过；原始命令日志见[5.0.1/amd64 运行目录](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.0.1-amd64/)（其他组合同级目录）。arm64 模拟组合也通过 41 项检查，但结论受原生环境缺失限制。

## 配置子集

| 子集 | 验证方式与结果 | 结论 |
| --- | --- | --- |
| 服务与依赖 | 两个服务；`worker` 在 `web` 健康后启动 | 支持 |
| 镜像 digest | Compose 文件、`config` 输出和运行容器引用均为 `busybox@sha256:bdf57e…` | 支持；禁止用 tag 替代固定引用 |
| 环境变量 | `APP_VERSION=1` 注入成功；`env_file` 的 `WORKER_TOKEN=env-file-token` 可见 | 支持 |
| 端口 | `127.0.0.1:18101->8080/tcp`；宿主机 HTTP 读取成功 | 支持；样例只绑定回环地址 |
| 命名卷 | `/data` 写入 `app-version`，`worker` 写入共享 `worker.log`；`down` 后卷仍存在 | 支持；`down` 后必须保留，禁止 `down -v` |
| 绑定挂载 | 宿主机修改 `www/version` 后 HTTP 立即读到 `version-2` | 支持 |
| 配置目录挂载 | `./config:/config:ro`；宿主机把 `cfg-1` 改为 `cfg-2` 后容器内读到新值 | 支持；样例只验证读取可见性，不推断应用 reload 机制 |
| 健康检查 | Compose `healthcheck` 生效，`ps` 与 `inspect` 均为 `healthy` | 支持；业务健康判据仍由应用方提供 |
| 重启策略 | `unless-stopped` 和 `on-failure:2` 被正确写入 `HostConfig.RestartPolicy` | 支持（配置层）；不表示已经验证完整重启恢复流程 |
| 未知/不支持字段 | 5.0.1、5.6.0、5.6.1 的 `config` 均以退出码 1 拒绝未知字段；错误文本不同 | 预检查必须按自有 schema 拒绝；不得依赖 Compose 错误文本 |

## 超时、取消与恢复核对

用 Go `os/exec.CommandContext` 对 `docker compose up -d --wait` 设置 3 秒超时，分别测试默认 kill 和自定义 `cmd.Cancel` 发送 SIGINT。两次都观察到了真实状态残留：

| Compose | 取消方式 | 进程结果 | 超时后真实状态 | 清理 |
| --- | --- | --- | --- | --- |
| 5.0.1 | 默认 kill | 退出码 -1，`signal: killed` | 容器已创建并在运行，健康为 `starting` | `docker compose down` 退出 0，项目容器清空 |
| 5.0.1 | SIGINT | 退出码 130，`exit status 130` | 容器仍在运行 | 同上 |
| 5.6.1 | 默认 kill | 退出码 -1，`signal: killed` | 容器仍在运行 | 同上 |
| 5.6.1 | SIGINT | 退出码 130，`exit status 130` | 容器仍在运行 | 同上 |

结论：

- `exec.CommandContext` 的超时/取消只终止 CLI 进程，不会回滚已经提交到 daemon 的创建、启动或卷/网络变更；不能把“命令被取消”当成“没有发生变更”。
- 超时后必须先核对真实状态，再决定继续、重试或回滚。核对顺序至少包括 `docker compose ps --all`、`docker ps -a --filter label=com.docker.compose.project=<project>`、网络/卷的同类 project 标签，以及与预期服务集合的差异。
- 本样例的容器在超时后仍可被 `down` 正常清理；但真实业务卷不得使用 `down -v`，恢复设计必须把“停止/删除容器”和“保留数据卷”分开处理。
- 该结论供恢复设计使用；具体状态机、幂等与人工处置边界由[状态机、恢复与安全设计](../stories/Story-Recovery-Security-Design.md)承接。

## 失败项与准入结论

| 项 | 观察 | 结论 |
| --- | --- | --- |
| Compose `<5.0.1` | 5.0.0 版本号低于下限 | 阻断：预检查拒绝，不执行命令 |
| Python `docker-compose` / 非插件命令 | 首版不回退旧命令；本机 PATH 中为插件符号链接 | 不支持：预检查拒绝并提示迁移 |
| 未知或拼写错误的字段 | 三个版本 `config` 均退出 1，但消息文本不同（5.0.1 为 “additional properties … not allowed”，5.6.x 为 “… false schema”） | 阻断：使用自有字段白名单校验，不能依赖 Compose 文本 |
| 预发布/无法识别版本 | 未纳入本轮执行 | 阻断：按语义版本解析失败即拒绝 |
| 原生 arm64、Debian、Supervisor、真实设备 | 无实测数据 | 阻断准入；补齐证据前不得宣称支持 |
| 未列入本矩阵的 Engine/Compose 组合 | 无实测数据 | 阻断准入；不得用相邻版本结果推断 |
| `down -v` | 本轮明确未执行；`down` 后命名卷保留 | OTA 禁止使用；业务数据卷必须保留 |
| `deploy` 限额、profiles 等扩展字段 | 行为已观察，但不在首版执行子集 | 降级：不纳入首版保证；若要使用，先扩展 schema、预检查和验收用例 |

## 覆盖与遗漏对照设备基线

| 基线输入 | 本轮结果 | 状态 |
| --- | --- | --- |
| Ubuntu 24.04 LTS（候选） | 24.04.4 WSL2 amd64 实测命令与配置子集 | 已验证（等价环境，非目标设备） |
| Debian 13（候选） | 未创建环境 | 未验证 |
| arm64（候选） | 仅 arm64 CLI 在模拟容器中执行 | 未验证（阻断） |
| amd64（候选） | 本机原生 Engine 实测 | 已验证 |
| systemd（候选 255.4） | 主机运行中；未验证 Agent 生命周期 | 已记录/未完成 |
| Supervisor 4.2.5（候选） | 未安装、无 root | 未验证（阻断） |
| Go 1.27.3（候选） | 编译 SDK 探测并协商成功 | 已验证 |
| Go 1.26.0（本机实际） | 编译 SDK 探测并协商成功 | 已补充验证 |
| Docker Engine 29.9.2（候选） | 与 5.0.1/5.6.0/5.6.1 组合通过 | 已验证 |
| Compose 5.0.1（最低）/5.6.0（补充） | 均通过 41 项检查；另测 5.6.1 | 已验证（amd64） |
| 真实试点设备/存量应用 | 未在本轮范围 | 未验证 |

真实设备、原生 arm64、Debian、Supervisor 和 OTA 升级/回滚仍按[设备与支持范围基线](Device-Support-Baseline.md#未决项与风险)的阶段期限跟进；未验证组合不因本矩阵而自动准入。

## 复现与证据

- 完整记录：[运行时兼容性验证记录（2026-10-24）](../evidence/Compatibility-Matrix-2026-10-24.md)。
- 汇总结果：[summary.txt](../../verification/compat-2026-10-24/logs/20261024T113000/summary.txt)。
- 环境快照：[00-environment.txt](../../verification/compat-2026-10-24/logs/20261024T113000/00-environment.txt)。
- 工具与脚本哈希：[01-tooling.txt](../../verification/compat-2026-10-24/logs/20261024T113000/01-tooling.txt)。
- 复现脚本：[download-tooling.sh](../../verification/compat-2026-10-24/scripts/download-tooling.sh)、[run-all.sh](../../verification/compat-2026-10-24/scripts/run-all.sh)、[run_matrix.py](../../verification/compat-2026-10-24/scripts/run_matrix.py)、[run_fields.py](../../verification/compat-2026-10-24/scripts/run_fields.py)。
- 样例：[compose.yaml](../../verification/compat-2026-10-24/samples/compose.yaml)、[compose-timeout.yaml](../../verification/compat-2026-10-24/samples/compose-timeout.yaml)。

复现时需可访问 Docker socket、Docker Hub（BusyBox 固定 digest）和 GitHub Releases；arm64 部分依赖 Docker Desktop 的 arm64 模拟能力。脚本只在独立 project name 下操作，不接触已有业务容器或卷，不使用 `down -v`。

## 关联文档

- [运行时兼容性验证记录（2026-10-24）](../evidence/Compatibility-Matrix-2026-10-24.md)
- [运行时兼容性验证与支持矩阵 Story](../stories/Story-Compatibility-Matrix.md)
- [设备与支持范围基线](Device-Support-Baseline.md)
- [M0 证据索引](../evidence/M0-Evidence-Index.md)
- [状态机、恢复与安全设计](../stories/Story-Recovery-Security-Design.md)
