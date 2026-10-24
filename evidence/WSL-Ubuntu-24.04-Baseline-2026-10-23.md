---
schema_version: 1
id: ota-wsl-ubuntu-2404-baseline-20261023
type: technical
title: WSL Ubuntu 24.04 临时验证环境盘点
summary: 记录当前 WSL 的实际系统和资源，以及 Docker Desktop 集成后的运行时版本与基础验证结果。
status: active
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, evidence, wsl, baseline]
updated_at: 2026-10-24
order: 33
area: ota
---

# WSL Ubuntu 24.04 临时验证环境盘点

## 范围与采集方式

2026-10-23 用户指定当前 WSL Ubuntu 24.04 为临时测试环境，标识为 `WSL-DEV-01`。本记录包含两个阶段：先只读采集系统、版本和资源信息；随后用户选择并自行启用 Docker Desktop WSL 集成，由 Codex 复核运行时并执行独立项目的基础验证。未实施 OTA 执行器、业务应用升级或回滚。

## 当前结论

用户启用集成后，已确认 WSL CLI 可连接 Docker Desktop daemon。Engine/CLI 为 **29.9.2**，Compose 为 **5.6.1**；单容器运行、Compose 配置解析/拉取/启停、容器健康、目录挂载配置读写可见性均通过，测试容器和网络已清理。实际 Compose 5.6.1 达到 5.0.1 下限，但本次基础验证不代表 5.0.1、5.6.0 或完整 OTA 兼容性通过。以下保留启用前的采集记录，并在后文追加启用后的证据。

- 系统与资源快照时间：2026-10-23 22:29:05（Asia/Shanghai），即 `2026-10-23T14:29:05.676040+00:00`。
- 采集前 Wiki 提交：`99fa192ec4a2a717c89d181575f8c9799cd6ed56`；本次记录为该提交后的工作区增量。
- 采集执行方：本对话中的 Codex。Docker Desktop 集成由用户启用并已验证；后续实际负责人统一为 Seeker32，期限按兼容性评审前、实际接管前及真实试点前分别记录。
- 命令通过 Python `subprocess.run` 执行，记录退出码和输出，单命令超时设为 15 秒；以下字段为本轮实际观察，不是候选值。
- 默认执行沙箱中的 systemd 总线访问被拒绝，因此随后在沙箱外只读复核主机 PID 1 和服务状态。主机结果与沙箱观察分开记录。

## 系统与资源快照

| 字段 | 命令/方式 | 实际结果 | 退出码 |
| --- | --- | --- | --- |
| OS | `cat /etc/os-release` | Ubuntu 24.04.4 LTS（Noble Numbat），`VERSION_ID=24.04` | 0 |
| 内核 | `uname -r` | `6.6.114.1-microsoft-standard-WSL2` | 0 |
| 架构 | `uname -m` | `x86_64`，对应项目架构标识 `amd64` | 0 |
| 可见逻辑 CPU | `getconf _NPROCESSORS_ONLN` | 16 | 0 |
| 内存总量 | `/proc/meminfo` 中 `MemTotal` | `15917136 kB`，约 15.18 GiB | 0 |
| 采集时可用内存 | `/proc/meminfo` 中 `MemAvailable` | `12798524 kB`，约 12.21 GiB | 0 |
| 工作区文件系统 | `df -B1 --output=size,used,avail,pcent,target /home/seeker32/projects/ota` | 总量 `1081101176832` B，已用 `86439866368` B，可用 `939668955136` B（约 875.13 GiB），使用率 9% | 0 |
| 根目录文件系统 | `df -B1 --output=size,used,avail,pcent,target /` | 总量、已用、可用与工作区采集值相同，不将两处可用量相加 | 0 |
| Go | `go version` | `go version go1.26.0 linux/amd64` | 0 |
| systemd 命令 | `systemctl --version` | `systemd 255 (255.4-1ubuntu8.18)` | 0 |
| systemd 包 | `dpkg-query -W systemd`，读取版本字段 | `255.4-1ubuntu8.18` | 0 |
| Supervisor | `supervisord --version` / `dpkg-query -W supervisor` | PATH 中未发现 `supervisord`；发行版包查询提示无对应包 | 命令未执行 / 1 |

内存和可用空间是采集时快照；WSL 报告的文件系统空间不作为宿主机物理磁盘可用量证明。Docker 数据目录尚不可获取，OTA 工作目录尚未确定，因此尚未形成升级与回滚空间门槛。

## 服务管理复核

| 执行视图 | 命令 | 实际结果 | 退出码 | 结论 |
| --- | --- | --- | --- | --- |
| 默认沙箱 | `cat /proc/1/comm` | `codex` | 0 | 属于沙箱 PID 视图，不能据此断言 WSL 主机未运行 systemd |
| 默认沙箱 | `systemctl is-system-running` | `Failed to connect to bus: Operation not permitted` | 1 | 总线访问受限，不作为主机服务失败证据 |
| 沙箱外只读复核 | `cat /proc/1/comm` | `systemd` | 0 | 确认主机 PID 1 为 systemd |
| 沙箱外只读复核 | `systemctl is-system-running` | `running` | 0 | 确认本轮采集时主机 systemd 正常运行 |
| 沙箱外只读复核 | `systemctl is-active docker` | `inactive` | 4 | 未观察到运行中的 Docker 服务，不能开展依赖 daemon 的验证 |

本轮只确认 systemd 实际存在并运行；尚未验证 Agent service、退出拉起、WSL 关闭/重启及 Agent 状态恢复。

## 启用前 Docker 与 Compose 就绪检查

| 命令/检查 | 结果 | 退出码 |
| --- | --- | --- |
| `docker --version` | 命中 Windows Docker 安装目录提供的 WSL 入口，提示当前 WSL 发行版中找不到 Docker，建议启用 Docker Desktop WSL 集成 | 1 |
| `docker version --format '{{json .Server}}'` | 同上，未取得 Docker Engine 版本 | 1 |
| `docker compose version --short` | 同上，未取得 Compose 插件版本 | 1 |
| 发行版包查询 | 未发现 `docker-ce`、`docker-ce-cli`、`docker.io`、`docker-compose-plugin`、`docker-compose-v2` 的包记录 | 1 |
| 常见入口路径检查 | `/var/run/docker.sock` 及 `/mnt/wsl/docker-desktop/cli-tools/usr/bin/docker` 在当前视图中不存在 | 不适用 |

Docker 命令的关键原始提示为：

```text
The command 'docker' could not be found in this WSL 2 distro.
We recommend to activate the WSL integration in Docker Desktop settings.
```

这些结果说明启用前的测试入口不可用，不能据此判断当时 Windows Docker Desktop 是否正在运行或其版本。随后用户选择现有 Docker Desktop 的 WSL 集成并表示已经启用，后续复核结果如下。

## 集成启用后的运行时复核

复核时间：2026-10-23 22:43:51（Asia/Shanghai），即 `2026-10-23T14:43:51.552018+00:00`。默认沙箱内连接 Docker socket 遭拒绝，随后在沙箱外使用相同用户访问 daemon 成功；这是执行沙箱边界，不是集成失败或主机用户无权限。

| 检查 | 实际结果 | 退出码 |
| --- | --- | --- |
| Docker CLI | 29.9.2，Linux/amd64，API 1.56 | 0 |
| Docker Engine | 29.9.2，Linux/amd64，API 1.56，最小 API 1.40 | 0 |
| Engine 内置 Go | 1.26.10；此值与本机用于编译 Agent 的 Go 1.26.0 分开记录 | 0 |
| containerd | v2.4.2 | 0 |
| runc | 1.5.2 | 0 |
| docker-init | 0.19.0 | 0 |
| Compose CLI 插件 | 5.6.1 | 0 |
| daemon 环境 | `OperatingSystem=Docker Desktop`，`OSType=linux`，`Architecture=x86_64` | 0 |
| daemon 内核 | `6.6.114.1-microsoft-standard-WSL2` | 0 |
| daemon 数据目录/存储驱动 | `/var/lib/docker` / `overlayfs` | 0 |

Engine/CLI 通过 `docker version` 的选择性字段采集，组件通过 `.Server.Components` 采集，daemon 环境通过 `docker info` 的选择性字段采集；Compose 通过 `docker compose version --short` 采集。这里只记录支持决策所需信息，未保存凭证或敏感地址。

客户端位于 Ubuntu 24.04 WSL，daemon 位于 Docker Desktop 环境。因此，Ubuntu 中 `systemctl is-active docker` 的启用前结果不能用来判断集成后的 Desktop daemon 状态；Ubuntu 工作区磁盘可用量也不能替代 Desktop 数据目录容量。

## 独立项目基础验证

- 执行时间：2026-10-23 22:45:12 至 22:45:25（Asia/Shanghai）。
- 执行命令：仓库根目录下 `python3 -u .wiki/evidence/wsl-smoke/run.py`，使用可访问 Docker socket 的执行环境。
- 历史执行脚本名 `wsl-smoke/run.py`，当时记录的 SHA-256 为 `c23bf3af1702f3d0a83b897f7df1c3154b41b01bfc0fd318323610f5d4a303c5`。
- 当时生成的结果快照名为 `result-20261023T144512Z.json`，配置快照名为 `compose-20261023T144512Z.yaml`。
- 本次结项校验时，上述脚本、结果和配置文件均已不在工作区，未在仓库其他位置找到。本 Markdown 保留实际命令和结果摘录，不声称历史附件现已留存。2026-10-24 已重建当前样例/脚本并重跑保存完整原始证据，见[兼容性验证记录](Compatibility-Matrix-2026-10-24.md)；历史日志仍不重建或猜测。
- 独立 project name：`ota-wsl-smoke-458bac2d31`；运行前检查同名项目没有容器。
- 镜像先拉取 `busybox:1.37.0`，随后所有容器使用固定引用 `busybox@sha256:bdf57e528e45e4433820e045b29b4597825a1c9e38353532d90a01445013f82e`。
- 未发布宿主机端口，未创建数据卷，绑定挂载仅指向本次测试的 `wsl-smoke/www` 目录。

| 步骤 | 预期 | 实际结果 | 退出码 |
| --- | --- | --- | --- |
| 版本预检查 | Compose 能解析且达到 5.0.1 下限，Engine 可访问 | Compose 5.6.1，Engine 29.9.2；通过 | 0 |
| 公网镜像拉取及 digest 采集 | 拉取成功且得到固定引用 | BusyBox 镜像拉取成功并记录 digest | 0 |
| 单容器 `docker run --rm` | 输出 `single-container-ok` | 匹配预期，容器自动退出并删除 | 0 |
| `docker compose config --quiet` | 配置可解析 | 通过 | 0 |
| `docker compose pull` | 按 digest 拉取 | 通过 | 0 |
| `docker compose up -d` | 独立服务启动 | 通过，随后健康状态由 `starting` 转为 `healthy` | 0 |
| `docker compose ps --format json` | 服务运行且健康 | `State=running`、`Health=healthy` | 0 |
| 业务探针 | 容器内 HTTP `/health` 可访问 | healthcheck 成功；仅作为测试样例探针，不代替业务方实际探针 | 0 |
| 初始配置读取 | HTTP `/version` 返回 `version-1` | 匹配预期 | 0 |
| 配置目录内文件更新 | 宿主机文件写为 `version-2` 后，容器内重新请求可读到新值 | 返回 `version-2`；验证目录绑定挂载的读取可见性 | 0 |
| `docker compose down` | 删除本次项目容器和默认网络 | 通过，未使用 `-v` | 0 |
| 清理后核对 | 本次运行标签下无容器，同项目标签下无网络 | 均为空；`cleanup_passed=true` | 0 |

脚本退出码为 0，`passed=true`。镜像留在 Docker 缓存中，未运行任何全局 prune。配置可见性测试使用直接读取文件的 BusyBox HTTP 服务，不推断真实应用的 reload、生效方式、原子切换或失败回滚；本轮也未测量停机和 RTO。

## 网络条件记录

用户已确认设备联网方案为公网。本轮只检查当前进程常见代理变量是否设置，未输出地址或凭证：`HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`、`NO_PROXY` 及其小写形式均未设置。这不代表系统、Docker Desktop 或仓库层面不存在代理，也不构成镜像仓库可达性或拉取成功的证据。

集成后的基础验证额外确认本次 Docker Hub BusyBox 镜像拉取成功；这不证明所有公网/私有仓库、带宽或长期网络条件满足要求。

## 存储与代理补充快照

2026-10-23 23:30:40（Asia/Shanghai），即 `2026-10-23T15:30:40.784298+00:00`，为本机运行条件追加采集：

| 项目 | 方式 | 实际结果 | 退出码 |
| --- | --- | --- | --- |
| WSL 工作区容量 | `df -Pk /home/seeker32/projects/ota` | 总量 `1055762868` KiB、已用 `84362788` KiB、可用 `917696608` KiB，约 875.18 GiB 可用，使用率 9% | 0 |
| daemon 存储视图容量 | 已缓存的固定 digest BusyBox 临时容器执行 `df -Pk /` | overlay 总量 `1055762868` KiB、已用 `11036420` KiB、可用 `991022976` KiB，约 945.11 GiB 可用，使用率 1% | 0 |
| Docker 镜像 | `docker system df --format '{{json .}}'`，选择统计字段 | 11 个镜像，约 4.77 GB | 0 |
| 容器可写层 | 同上 | 4 个容器，活跃 0，约 32.77 kB | 0 |
| 本地卷 | 同上 | 5 个卷，约 146.9 MB | 0 |
| 构建缓存 | 同上 | 40 项，约 4.042 GB | 0 |
| daemon 代理设置是否存在 | 只提取 `docker info` 中 HTTPProxy、HTTPSProxy、NoProxy 的布尔存在性 | HTTPProxy 未配置，HTTPSProxy 未配置，NoProxy 已配置；不记录地址或值 | 0 |

容量探测使用 `--pull never --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges`，临时容器自动删除，没有挂载宿主机敏感目录，没有接触现有业务容器或卷，也没有执行缓存清理。

WSL 与 Desktop 容器存储容量分别记录，不相加；daemon 值来自容器 overlay 文件系统的逻辑容量视图，不作为 Windows 物理磁盘余量或未来所有发布包都放得下的保证。统计中的可回收空间不表示已授权删除业务卷或镜像。

本轮补齐实际容量和代理快照。用户随后确认本机阶段先用 Docker Hub 公有/本地镜像并沿用当前网络，私有仓库及额外代理后续按需接入；允许容器重建/重启，不自动重启主机；激活前下载校验、保护当前及上一成功版本，空间不足拒绝激活且不自动删除业务卷。实际业务探针由 Seeker32 在实际接管前补齐。

## 候选偏差与覆盖边界

| 项目 | 本轮结果 | 处理 |
| --- | --- | --- |
| Ubuntu | 当前为 24.04.4 LTS，属于 24.04 候选环境 | 作为一个临时环境的实际 OS 记录 |
| CPU | 仅 amd64 | arm64 与真实设备仍未验证 |
| 内核 | WSL2 内核 | 不替代目标 Ubuntu/Debian 的内核记录、开机管理或断电验证 |
| Go | 当前 1.26.0，候选为 1.27.3 | 记录偏差；未更换工具链，也未完成 SDK 构建/API 协商验证 |
| 服务管理 | systemd 运行，Supervisor 未发现 | systemd 的 Agent 生命周期及 Supervisor 方案仍待验证 |
| Docker/Compose | 集成后 Engine/CLI 29.9.2、Compose 5.6.1 可用，基础验证通过 | 5.6.1 与补充候选 5.6.0 有差异，显式记录额外实测组合；5.0.1 最低边界与原候选均未完成验证，不静默替换候选或宣称整段版本兼容 |
| 试点设备/存量应用 | 未在本轮采集 | `WSL-DEV-01` 不作为已选定的 4 台真实试点之一，不把缺少 daemon 解释为无存量应用 |
| 停机/RTO | 没有执行应用升级 | 未验证 ≤180 秒停机及确认失败后 ≤60 秒恢复目标 |

## 后续动作与验收结论

1. Docker Desktop WSL 集成已就绪，Engine/CLI、Compose、containerd/runc 及 daemon 环境已采集，基础验证通过；环境不可用缺口 Q-11 关闭。
2. 2026-10-24 已完成脚本/样例重建、重跑和原始日志保存；[兼容性 Story](../stories/Story-Compatibility-Matrix.md)已按 5.0.1 最低边界、5.6.0 补充候选和实际 5.6.1 完成命令/配置子集、超时取消与 SDK 验证，结果见[支持矩阵](../technical/Compatibility-Matrix.md)。
3. 按[设备基线的未决项](../technical/Device-Support-Baseline.md#未决项与风险)补齐真实设备、存量应用、资源及负责人/期限。

本记录提供一个临时环境的实际输入及基础测试摘录；设备基线 Story 已另行结合用户确认的本机阶段范围、运行策略和阶段门禁结项。兼容性 Story 已于 2026-10-24 完成并留存新证据；本记录仍不构成真实设备、原生 arm64、Debian、Supervisor 或 M0 全量验收通过。

## 关联文档

- [设备与支持范围基线](../technical/Device-Support-Baseline.md)
- [设备基线 Story](../stories/Story-Device-Baseline.md)
- [M0 证据索引](M0-Evidence-Index.md)
