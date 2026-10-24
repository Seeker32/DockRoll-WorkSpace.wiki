---
schema_version: 1
id: ota-compat-matrix-20261024
type: evidence
title: 运行时兼容性验证记录（2026-10-24）
summary: 记录 Compose 5.0.1/5.6.0/5.6.1、Docker Engine 29.9.2、Go 与 Moby SDK 在 WSL-DEV-01 上的命令、配置子集、超时取消及工具哈希。
status: active
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, evidence, compatibility, docker, compose, go]
updated_at: 2026-10-24
order: 35
area: ota
---

# 运行时兼容性验证记录（2026-10-24）

## 范围与执行方式

- 执行时间：2026-10-24 11:21:25 至 11:24:37（Asia/Shanghai），运行标识 `20261024T113000`。
- 执行方：本对话中的 Codex；环境与结论的实际负责人为 Seeker32。用户已指定 WSL-DEV-01 为临时验证环境。
- 环境：WSL2 中的 Ubuntu 24.04.4 LTS（amd64），systemd 255.4；Docker Desktop Engine/CLI 29.9.2；已安装 Compose 5.6.1。
- 验证对象：Compose CLI 5.0.1（最低边界）、5.6.0（补充候选）、5.6.1（现场实际），amd64 与 arm64 两种 CLI 二进制；Docker Engine 29.9.2；Go 1.27.3/1.26.0；`github.com/moby/moby/client` v0.6.2。
- 执行方式：通过 `DOCKER_CONFIG` 指向独立 `cli-plugins/docker-compose` 切换版本，不修改已安装插件；每个组合使用独立 project name 和回环端口，只操作测试容器、网络和卷。
- `arm64` 不是原生 arm64 主机：把 linux/arm64 Compose 发布二进制放进 `--platform linux/arm64` 的模拟容器，连接 amd64 Engine；测试容器仍为 amd64。该结果只证明 arm64 CLI 二进制的启动和命令行为。
- 全程未使用 `docker compose down -v`；`down` 后先核对命名卷仍存在，再用显式记录的 `docker volume rm` 清理测试卷。
- 原始日志逐个记录命令、关键环境变量、退出码、耗时和 stdout/stderr；汇总见 [summary.txt](../../verification/compat-2026-10-24/logs/20261024T113000/summary.txt)。

本次运行的 wiki HEAD 为 `99fa192ec4a2a717c89d181575f8c9799cd6ed56`，脚本和样例以 SHA-256 固定；该提交之后的工作区增量为本证据目录及相关文档。脚本、样例和工具哈希见[工具与哈希](#工具与哈希)。

## 环境

| 字段 | 实际值 | 来源 |
| --- | --- | --- |
| OS | Ubuntu 24.04.4 LTS（Noble Numbat） | [00-environment.txt](../../verification/compat-2026-10-24/logs/20261024T113000/00-environment.txt) |
| 内核 | `6.6.114.1-microsoft-standard-WSL2` | 同上 |
| 架构 | `x86_64`（amd64） | 同上 |
| 服务管理 | systemd 255.4-1ubuntu8.18，主机 `running`；`systemctl is-active docker` 为 `inactive`（daemon 由 Docker Desktop 提供） | 同上 |
| Supervisor | 未发现 `supervisord`，发行版无 supervisor 包；当前用户无 root/sudo | 同上 |
| Go | 本机 `go1.26.0`；下载验证工具链 `go1.27.3` | [01-tooling.txt](../../verification/compat-2026-10-24/logs/20261024T113000/01-tooling.txt) |
| Docker | CLI/Engine 29.9.2，Docker Desktop 4.96.3 (244472)，API 1.56，最小 API 1.40 | 00-environment.txt |
| Engine 组件 | containerd v2.4.2；runc 1.5.2；docker-init 0.19.0 | 00-environment.txt |
| 存储 | 驱动 `overlayfs`，数据目录 `/var/lib/docker` | 00-environment.txt |
| Compose | 已安装 5.6.1；PATH 中 `docker-compose` 是同一插件的符号链接；Python `compose` 模块不存在 | 00-environment.txt |
| 资源 | 16 个逻辑 CPU；MemTotal 约 15.18 GiB；工作区可用约 874 GiB（运行时快照） | 00-environment.txt |

## 工具与哈希

所有 Compose 二进制来自 GitHub Releases 的正式发布资产，Go 来自 go.dev；下载脚本见 [download-tooling.sh](../../verification/compat-2026-10-24/scripts/download-tooling.sh)。

| 工具 | 版本/文件 | SHA-256 |
| --- | --- | --- |
| Compose amd64 | 5.0.0（负向边界） | `5091bac5729ce968c602d157c2f0b959b7b367d4efb70aa864eb9ae78eebe13e` |
| Compose amd64 | 5.0.1（最低边界） | `cdc1df64412ed009312afbc044b3625144d06c07736e2f7a77fb0460531b9327` |
| Compose amd64 | 5.6.0（补充候选） | `40343e21ca777173e69cff5dbafeb37c6f81f3b0d57d9e597f036e95eb63e76a` |
| Compose amd64 | 5.6.1（现场实际） | `47737f4236e6d3ccea7291995203f8f018058783b4c3a9469119811a0b5db8c0` |
| Compose arm64 | 5.0.1 | `e3b36491a75f92c35ebfbbe6e4741bd2429664edf3971427983d67c0b21e7d1d` |
| Compose arm64 | 5.6.0 | `733ec76717ceb59052a9609b9dadfb523b2df8eab57a54212872d10a58078ea2` |
| Compose arm64 | 5.6.1 | `42cfa75f51ad0ccf290bad37899e0038a8c10a0069e85233ecc1d53e3ff1347d` |
| Go 工具链 | 1.27.3 linux/amd64 压缩包 | `65efbc80fdc1fa2cd2631cad5b481777a68e8725f34e89f50fc6ac714e379b40` |
| 已安装插件 | Docker Desktop Compose 5.6.1 | `47737f4236e6d3ccea7291995203f8f018058783b4c3a9469119811a0b5db8c0`（与下载的 5.6.1 amd64 相同） |

脚本与样例的 SHA-256（运行时的完整清单见 [01-tooling.txt](../../verification/compat-2026-10-24/logs/20261024T113000/01-tooling.txt)）：

| 文件 | SHA-256 |
| --- | --- |
| `scripts/run-all.sh` | `a0608dc1fb58495b0a2bff99da2b6235fb3c8b716296bf1dd25efb692a416598` |
| `scripts/run_matrix.py` | `b76aab6a2c8a3447e6ce611b37b6c1bf78bb738133ed4469faefb6537ca16119` |
| `scripts/run_fields.py` | `d9e692132397abddf6ecff321fc04f1a7cb10a5ef62f4a0aa8c60508dac8af6c` |
| `scripts/summarize.py` | `0b73ef1e5959a3e261462031fef48efae974fb9ce97f58061318eeefe648e0e2` |
| `scripts/probe-timeout/main.go` | `59bd4b8dc0d3f9cf337a8787e65023e305d047207c1836584c4030446b41bc8f` |
| `scripts/sdk-probe/main.go` | `7cb78d62edd7a7223f689fb3ba28d236ea8e2fb1ce46dd1af5778d1cd77ff4e8` |
| `scripts/sdk-probe/go.sum` | `712a2f690e367f1aa552582792b4c0a5a4debb4e475764fb4dffaa59cc64a8e7` |
| `samples/compose.yaml` | `b04d01474e1e717ee23a77eb0f172b4be4e38f4797372c4a3fac9f4fdccae15a` |
| `samples/compose-timeout.yaml` | `7ffb2787ba4602a366b10d7d772bc59d1e1de26ad1ab04f07da69dabcd244833` |

`bin/`、`.tmp/` 中的二进制和缓存不属于提交内容；复现脚本会重新下载并校验。

## Compose 命令与配置矩阵

| Compose | 架构 | 执行方式 | 检查 | 结果 | 证据 |
| --- | --- | --- | --- | --- | --- |
| 5.0.1 | amd64 | 本机插件（DOCKER_CONFIG 覆盖） | 41 | 41/41 通过 | [summary.json](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.0.1-amd64/summary.json) |
| 5.6.0 | amd64 | 本机插件（DOCKER_CONFIG 覆盖） | 41 | 41/41 通过 | [summary.json](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.6.0-amd64/summary.json) |
| 5.6.1 | amd64 | 本机插件（DOCKER_CONFIG 覆盖） | 41 | 41/41 通过 | [summary.json](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.6.1-amd64/summary.json) |
| 5.0.1 | arm64 | arm64 CLI 在模拟容器中 | 41 | 41/41 通过（仅 CLI 行为） | [summary.json](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.0.1-arm64/summary.json) |
| 5.6.0 | arm64 | arm64 CLI 在模拟容器中 | 41 | 41/41 通过（仅 CLI 行为） | [summary.json](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.6.0-arm64/summary.json) |
| 5.6.1 | arm64 | arm64 CLI 在模拟容器中 | 41 | 41/41 通过（仅 CLI 行为） | [summary.json](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.6.1-arm64/summary.json) |

每个 `summary.json` 包含 41 项检查的 expected/actual、每个子进程的 command/exit code/duration 和对应日志文件名。原始命令日志在各自组合目录下，例如 [5.0.1/amd64 运行目录](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.0.1-amd64/)。

### 关键命令的预期与实际

以下结果在 6 个组合中一致，仅 `version --short` 输出不同；完整逐组合证据见上表。

| 步骤 | 预期 | 实际 | 退出码 |
| --- | --- | --- | --- |
| `docker compose version --short` | 等于被测版本 | `5.0.1` / `5.6.0` / `5.6.1` | 0 |
| `docker compose config --quiet` | 可解析 | 无错误输出 | 0 |
| `docker compose config` | digest、端口、环境变量、健康检查、重启策略均解析 | 见 [config 日志](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/5.0.1-amd64/03-config.log)；`published: "18101"`、`host_ip: 127.0.0.1`、固定 digest | 0 |
| `docker compose config --format json` | JSON 输出且镜像为固定 digest | `services.web.image` 与固定引用一致 | 0 |
| `docker compose pull` | 按 digest 拉取 | 成功；未改用 tag | 0 |
| `docker compose up -d` | 启动 `web` 和 `worker`，`worker` 等 `web` 健康 | `web` 先 healthy，`worker` 随后 running | 0 |
| `docker compose ps` / `ps --format json` / `ps -q` | `web` running+healthy，`worker` running | `State=running`、`Health=healthy` | 0 |
| `docker compose down` | 删除容器和默认网络，保留命名卷 | 容器/网络为空；卷仍在；未使用 `-v` | 0 |

### 配置子集结果

| 配置项 | 预期 | 实际 | 结论 |
| --- | --- | --- | --- |
| 服务与依赖 | 两个服务启动；`worker` 在 `web` 健康后启动 | `ota-…-web-1` healthy 后 `ota-…-worker-1` running | 支持 |
| 镜像 digest | config、容器引用均为固定 digest | `busybox@sha256:bdf57e…` | 支持 |
| 环境变量 | `APP_VERSION=1` | `printenv APP_VERSION` 返回 `1` | 支持 |
| env_file | `WORKER_TOKEN` 来自文件 | `printenv WORKER_TOKEN` 返回 `env-file-token` | 支持 |
| 端口 | 宿主机回环端口可访问容器 8080 | `127.0.0.1:18101->8080/tcp`；HTTP 返回 `version-1` | 支持 |
| 命名卷 | `/data` 可写，跨服务共享，`down` 后保留 | `cat /data/app-version` 为 `1`；`worker.log` 含 `worker-ok`；卷在 `down` 后仍存在 | 支持 |
| 绑定挂载 | 宿主机文件变化对容器可见 | 修改 `www/version` 后 HTTP 返回 `version-2` | 支持 |
| 配置目录挂载 | `./config:/config:ro` 可读，宿主机更新可见 | 初始 `cfg-1`，宿主机改为 `cfg-2` 后容器内读到 `cfg-2` | 支持（仅读取可见性） |
| 健康检查 | 容器健康状态为 healthy | `ps` 与 `inspect .State.Health` 均为 `healthy` | 支持 |
| 重启策略 | `unless-stopped` 与 `on-failure:2` 写入容器配置 | `HostConfig.RestartPolicy` 分别为 `unless-stopped` 和 `on-failure:2` | 支持（配置层） |
| 未知字段 | 拒绝或明确告警 | `config` 退出码 1，stderr 指出 `unknown_ota_field` | 预检查必须拒绝；见下节 |

## 字段与版本行为探测

### `deploy.resources.limits`

| Compose | 默认 `up -d`（NanoCpus / Memory） | `--compatibility up -d`（NanoCpus / Memory） |
| --- | --- | --- |
| 5.0.1 | `500000000` / `67108864` | `500000000` / `67108864` |
| 5.6.0 | `500000000` / `67108864` | `500000000` / `67108864` |
| 5.6.1 | `500000000` / `67108864` | `500000000` / `67108864` |

结论：在实测版本中 `deploy.resources.limits` 默认就会被应用，`--compatibility` 未改变结果。该字段不属于首版执行子集；若后续纳管，需要加入发布清单 schema 和验收用例，不能默认依赖或默认忽略。证据：[deploy 检查](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.0.1-amd64/05-deploy-inspect.log)、[compat 检查](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.0.1-amd64/09-deploy-compat-inspect.log)。

### `profiles`

- `config --services` 默认只输出 `base`。
- `--profile debug config --services` 输出 `base` 和 `extra`。
- 默认 `up -d` 只创建 1 个容器；`extra` 未被启动。

结论：支持，但 profile 默认不激活，OTA 必须显式声明并传递；否则会出现“配置中存在但运行中缺失”的服务。证据：[profile services](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.0.1-amd64/11-profile-services.log)、[profile ps](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.0.1-amd64/14-profile-ps.log)。

### 未知/过时字段

`compose-obsolete.yaml` 同时包含 `version: "3.9"` 和一个未知服务字段 `unknown_ota_field`。三个版本都对 `config --quiet` 和 `config` 返回退出码 1：

| Compose | 退出码 | stderr 关键文本 |
| --- | --- | --- |
| 5.0.1 | 1 | `services.sample additional properties 'unknown_ota_field' not allowed` |
| 5.6.0 | 1 | `services.sample.unknown_ota_field false schema` |
| 5.6.1 | 1 | `services.sample.unknown_ota_field false schema` |

由于同一样例还含过时的顶层 `version`，本轮没有单独隔离该字段的告警/接受行为；发布清单不应依赖顶层 `version`。未知字段的结论是明确的：三个版本都拒绝，但错误文本随版本变化，OTA 必须用自己的字段白名单校验，不能依赖 Compose 文本。证据：[5.0.1 config](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.0.1-amd64/16-obsolete-config.log)、[5.6.1 config](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.6.1-amd64/16-obsolete-config.log)。

### 最低版本负向边界

Compose 5.0.0 二进制可执行并输出 `5.0.0`，按语义版本判定低于 5.0.1；本轮只做版本判定，没有执行 `pull/up/down`。结论：预检查拒绝，不进入支持矩阵。证据：[5.0.0 summary](../../verification/compat-2026-10-24/logs/20261024T113000/fields/5.0.0-amd64/summary.json)。

## `os/exec.CommandContext` 超时与取消

用 [probe-timeout/main.go](../../verification/compat-2026-10-24/scripts/probe-timeout/main.go) 对 `docker compose up -d --wait --wait-timeout 60` 设置 3 秒超时。样例健康检查故意失败，因此 CLI 在 `Waiting` 阶段被取消；超时后立即用 `compose ps --all`、`docker ps -a --filter label=com.docker.compose.project=…` 查询真实状态，再执行 `compose down` 清理。

| Compose | 取消方式 | 超时 | 进程退出 | 超时后容器 | 清理 |
| --- | --- | --- | --- | --- | --- |
| 5.0.1 | 默认 kill（`exec.CommandContext` 默认） | 是（`context deadline exceeded`，3004 ms） | -1；`signal: killed` | `ota-timeout-501-kill-…-slow-1` 运行中，health `starting` | `down` 退出 0，容器清空 |
| 5.0.1 | 自定义 `cmd.Cancel` 发送 SIGINT | 是（3005 ms） | 130；`exit status 130` | `ota-timeout-501-interrupt-…-slow-1` 运行中 | `down` 退出 0，容器清空 |
| 5.6.1 | 默认 kill | 是（3004 ms） | -1；`signal: killed` | `ota-timeout-561-kill-…-slow-1` 运行中 | `down` 退出 0，容器清空 |
| 5.6.1 | SIGINT | 是（3004 ms） | 130；`exit status 130` | `ota-timeout-561-interrupt-…-slow-1` 运行中 | `down` 退出 0，容器清空 |

原始结果：[5.0.1 kill](../../verification/compat-2026-10-24/logs/20261024T113000/timeout/5.0.1-kill.json)、[5.0.1 interrupt](../../verification/compat-2026-10-24/logs/20261024T113000/timeout/5.0.1-interrupt.json)、[5.6.1 kill](../../verification/compat-2026-10-24/logs/20261024T113000/timeout/5.6.1-kill.json)、[5.6.1 interrupt](../../verification/compat-2026-10-24/logs/20261024T113000/timeout/5.6.1-interrupt.json)。

结论（供恢复设计）：

1. 超时/取消只结束 CLI 进程，已经提交到 daemon 的容器、网络、卷变更不会自动回滚；默认 kill 和 SIGINT 都留下运行中的容器。
2. 不能把 `exec.CommandContext` 返回错误视为“没有变更”。下一步必须查询真实状态，至少执行 `docker compose ps --all` 和按 `com.docker.compose.project` 标签的 `docker ps -a`，再比对预期服务集合。
3. 在状态核对完成前不应盲目重试；恢复/回滚应先停止并删除本次测试容器，保留业务数据卷，禁止 `down -v`。
4. 本样例的 `down` 能清理超时残留；真实业务还需结合服务健康、配置切换和数据兼容判断，不能仅凭容器被删除认为业务已恢复。

## Go SDK 验证

| 工具链 | 模块 | 客户端最大/最小 API | 协商后 API | Server | Server API | 结果 |
| --- | --- | --- | --- | --- | --- | --- |
| go1.27.3 | `github.com/moby/moby/client@v0.6.2` | 1.56 / 1.40 | 1.56 | 29.9.2 | 1.56（最小 1.40） | 通过 |
| go1.26.0 | `github.com/moby/moby/client@v0.6.2` | 1.56 / 1.40 | 1.56 | 29.9.2 | 1.56（最小 1.40） | 通过 |

- 两个工具链均编译成功并执行 `Ping(NegotiateAPIVersion)`、`ServerVersion` 和只读 `ContainerList`；协商后的客户端 API 与服务器 API 均为 1.56。
- `ContainerList` 返回 4 个已有停止容器；探测未创建、启动、停止或删除任何容器。
- 构建信息（依赖模块和版本）见 [go1.27.3 buildinfo](../../verification/compat-2026-10-24/logs/20261024T113000/sdk/buildinfo-go1.27.3.txt) 与 [go1.26.0 buildinfo](../../verification/compat-2026-10-24/logs/20261024T113000/sdk/buildinfo-go1.26.0.txt)；运行输出见 [go1.27.3](../../verification/compat-2026-10-24/logs/20261024T113000/sdk/go1.27.3.txt) 与 [go1.26.0](../../verification/compat-2026-10-24/logs/20261024T113000/sdk/go1.26.0.txt)。
- 复现时使用 `GOSUMDB=off` 和独立 `GOMODCACHE`（运行环境模块缓存只读），依赖的校验和已固定在提交的 `go.sum` 中。SDK 探测源码见 [main.go](../../verification/compat-2026-10-24/scripts/sdk-probe/main.go)。

## 覆盖与遗漏

| 项目 | 本轮覆盖 | 状态 |
| --- | --- | --- |
| Compose 5.0.1 / 5.6.0 / 5.6.1 amd64 | 41 项命令/配置/清理检查，全部通过 | 已验证 |
| Compose 5.0.1 / 5.6.0 / 5.6.1 arm64 | 41 项检查，arm64 CLI 模拟执行 | 部分验证；原生 arm64 未验证 |
| 配置子集 | 服务、digest、环境变量、端口、命名卷/绑定挂载、配置目录、健康检查、重启策略 | 已验证（amd64） |
| 超时/取消 | kill 与 SIGINT；超时后状态核对和清理 | 已验证（5.0.1/5.6.1） |
| Go + Moby SDK | 1.27.3/1.26.0 编译、ping、协商、只读列表 | 已验证 |
| Debian 13 | 未创建环境 | 未验证 |
| 原生 arm64 | 未在 arm64 内核/Engine 上运行 | 未验证 |
| Supervisor | 未安装、无 root | 未验证 |
| systemd Agent 生命周期 | 仅记录主机状态 | 未验证（M1/Q-09） |
| 真实设备、应用升级、回滚、停机/RTO | 未执行 | 未验证 |

未覆盖组合不自动准入；真实设备、arm64、Debian 和 Supervisor 的证据在真实试点或对应阶段门禁前补齐。

## 复现

```bash
# 1. 下载 Compose 发布二进制和 Go 1.27.3（写入仓库外的 .tmp/）
bash verification/compat-2026-10-24/scripts/download-tooling.sh

# 2. 执行完整验证（可指定 RUN_ID）
bash verification/compat-2026-10-24/scripts/run-all.sh 20261024T113000
```

- 需要可访问 Docker socket、Docker Hub 公开镜像（固定 BusyBox digest）和 GitHub Releases/go.dev；不需要 sudo。
- `run-all.sh` 依次执行 6 个 Compose 组合、字段探测、4 个超时场景、2 个 Go 工具链的 SDK 构建/运行，最后生成 `summary.txt`；结束码非 0 表示有检查失败。
- 端口使用 18101–18103（amd64）和 18111–18113（arm64），字段探测使用 18120/18121；每个 project name 唯一。
- arm64 依赖 Docker Desktop 的 arm64 模拟能力；若模拟不可用，arm64 部分失败，不影响 amd64 结论，但必须在报告中保留失败状态。
- 工具和构建产物放在 `.tmp/`，不提交；日志中的绝对路径用于追溯当时工作区，换机器后路径会不同。

## 证据索引

| 内容 | 路径 |
| --- | --- |
| 完整汇总 | [summary.txt](../../verification/compat-2026-10-24/logs/20261024T113000/summary.txt) |
| 环境快照 | [00-environment.txt](../../verification/compat-2026-10-24/logs/20261024T113000/00-environment.txt) |
| 工具、脚本和样例哈希 | [01-tooling.txt](../../verification/compat-2026-10-24/logs/20261024T113000/01-tooling.txt) |
| Compose 矩阵 | [matrix](../../verification/compat-2026-10-24/logs/20261024T113000/matrix/)（6 个组合目录，各含 `summary.json` 和原始日志） |
| 字段探测 | [fields](../../verification/compat-2026-10-24/logs/20261024T113000/fields/)（5.0.0、5.0.1、5.6.0、5.6.1） |
| 超时/取消 | [timeout](../../verification/compat-2026-10-24/logs/20261024T113000/timeout/)（4 个 JSON） |
| SDK | [sdk](../../verification/compat-2026-10-24/logs/20261024T113000/sdk/)（两个工具链的输出和 build info） |
| 脚本 | [scripts](../../verification/compat-2026-10-24/scripts/) |
| 样例 | [samples](../../verification/compat-2026-10-24/samples/) |

## 结论与关联

本轮在 WSL-DEV-01 上完成了 Compose 5.0.1 最低边界、5.6.0 补充候选和 5.6.1 实际版本的命令/配置子集验证，并完成 Go + Moby SDK 与超时/取消探测；所有记录检查通过。原生 arm64、Debian、Supervisor、真实设备及 OTA 升级/回滚仍为未验证，不作为已支持结论。

- [运行时兼容性支持矩阵](../technical/Compatibility-Matrix.md)
- [运行时兼容性验证与支持矩阵 Story](../stories/Story-Compatibility-Matrix.md)
- [设备与支持范围基线](../technical/Device-Support-Baseline.md)
- [M0 证据索引](M0-Evidence-Index.md)
