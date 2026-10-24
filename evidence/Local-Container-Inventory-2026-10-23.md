---
schema_version: 1
id: ota-local-container-inventory-20261023
type: technical
title: 本机 Docker 容器只读盘点
summary: 扫描当前 Docker Desktop Engine 的全部容器，记录 backend Compose 应用栈候选及其资源边界。
status: active
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, evidence, inventory, docker]
updated_at: 2026-10-23
order: 34
area: ota
---

# 本机 Docker 容器只读盘点

## 范围与方式

2026-10-23 用户说明目前没有试点设备，先在本机环境测试，应用名单仍在考虑，并提出扫描设备上的所有容器。本轮据此只读盘点当前 WSL 连接的 Docker Desktop Engine，使用 `docker ps -aq` 包含已停止容器，通过 `docker inspect` 和 `docker image inspect` 选择性提取支持决策所需字段。

- 首次快照时间：2026-10-23 23:19:43（Asia/Shanghai），即 `2026-10-23T15:19:43.674122+00:00`；随后补充配置端口、路径及镜像信息。
- 执行方：本对话中的 Codex；读取 Docker socket 时使用沙箱外执行环境。
- 扫描边界：此 daemon 是共享的 Docker Desktop Engine，结果不限定为当前 Ubuntu 发行版创建的容器，不代表未来所有设备的应用全集。
- 只保存容器标识、镜像、Compose 归属、资源规格、挂载和端口等字段；未保存环境变量、启动命令、健康检查命令、IP、凭证或配置/证书内容。
- Compose 工作目录统一脱敏为 `${APP_ROOT}`，其下路径保留相对结构。此标记不能直接用作执行路径。
- 所有只读查询退出码均为 0；本轮未启动、停止、修改或接管这些容器。

## 发现结果

共发现 **4 个容器，运行中 0 个，均为 exited**。四者具有相同的 Compose project label `backend`，因此归为 **1 个 Compose 应用栈候选**；未发现无 Compose 归属标签的独立容器候选。

| 容器/Compose service | 项目 | 镜像引用 | 状态 | 健康字段 | 配置的宿主机→容器 TCP 端口 | CPU/内存上限 |
| --- | --- | --- | --- | --- | --- | --- |
| backend | backend | `backend-backend` | exited | 有健康检查，保留的状态为 unhealthy | 8080→8080 | 1 CPU / 512 MiB |
| database | backend | `timescale/timescaledb:2.27.0-pg17` | exited | 有健康检查，保留的状态为 unhealthy | 15432→5432 | 1 CPU / 1024 MiB |
| rabbitmq | backend | `rabbitmq:4.2.6-management` | exited | 未声明容器健康检查 | 5672→5672、15672→15672、15692→15692 | 0.5 CPU / 300 MiB |
| emqx | backend | `emqx/emqx:5.8.5` | exited | 未声明容器健康检查 | 1883→1883、8083→8083、18083→18083 | 1 CPU / 800 MiB |

以上端口来自 `HostConfig.PortBindings`，表示创建规格，不代表停止状态下端口正在监听。健康字段来自已停止容器的保留信息，不能用于判断当前业务可用性。CPU/内存为配置上限，不是实测消耗。

四个镜像架构均为 amd64；四个容器的重启策略均为 `unless-stopped`、`Privileged=false`。Compose 标签中的创建版本为 5.3.1，当前 CLI 实际版本为 5.6.1；创建标签不作为任一版本已经通过兼容性验证的证据。

## Compose 项目与镜像固定引用

- project name：`backend`。
- 工作目录：`${APP_ROOT}`。
- Compose 文件：`${APP_ROOT}/docker-compose.yaml`，取自现有容器标签；未读取文件内容，也未验证文件是否仍可用。
- 网络：四个容器均关联 `backend_iot-bridge`，是本应用栈内的共享网络候选，外部使用及删除权限尚未核实。

以下引用来自本地镜像的 `RepoDigests`；记录现有引用不等于已确认发布源可重拉取、完成镜像签名校验或授权纳入 OTA。

| 服务 | 本地镜像固定引用 |
| --- | --- |
| backend | `backend-backend@sha256:91db14b70d7d7ffd13452ff89b79a5478a985b746dc22244cf721096d01bc673` |
| database | `timescale/timescaledb@sha256:c2b230fd8343c713c6003d17d18b00237674532794372a44fe845d4ec3121f65` |
| rabbitmq | `rabbitmq@sha256:3ab808deef2f6552bc10ede59bdba1437b0d5c778e29d8927c5afbfa2586c22f` |
| emqx | `emqx/emqx@sha256:0291419919054fd7e8bc14d0382c9a0326f6dd754601508acf166ecfbba37ca3` |

## 挂载与配置路径

| 服务 | 类型 | 来源（宿主机路径已脱敏） | 容器目标 | 权限 |
| --- | --- | --- | --- | --- |
| backend | bind | `${APP_ROOT}/backend/config.yaml` | `/app/config.yaml` | 只读 |
| backend | volume | `backend_backend-uploads` | `/app/uploads` | 读写 |
| database | volume | `backend_pgdata` | `/var/lib/postgresql/data` | 读写 |
| rabbitmq | volume | `backend_rabbitmq-data` | `/var/lib/rabbitmq` | 读写 |
| rabbitmq | bind | `${APP_ROOT}/services/rabbitmq/log` | `/var/log/rabbitmq` | 读写 |
| emqx | bind | `${APP_ROOT}/services/emqx/data` | `/opt/emqx/data` | 读写 |
| emqx | bind | `${APP_ROOT}/services/emqx/log` | `/opt/emqx/log` | 读写 |
| emqx | bind | `${APP_ROOT}/services/emqx/etc/acl.conf` | `/opt/emqx/etc/acl.conf` | 读写 |
| emqx | bind | `${APP_ROOT}/services/emqx/etc/certs` | `/opt/emqx/etc/certs` | 读写 |
| emqx | bind | `${APP_ROOT}/services/emqx/etc/emqx.conf` | `/opt/emqx/etc/emqx.conf` | 读写 |

这些卷和绑定路径在本次发现的容器中各关联 1 个容器；不据此认定它们没有外部使用方或可以删除。数据库、上传文件、消息队列、EMQX 数据及证书目录保留原状，不作为普通配置文件自动替换。

## 发现与接管边界

当前结论为 **仅发现、未纳管**。`backend` 应用栈作为一个候选展示，不把四个服务自动拆成四个可独立更新的应用；其依赖关系需在接管前明确。

本次扫描未授权以下操作：启动这组已停止服务、重建/升级镜像、改写 Compose 或配置、执行数据迁移、删除卷/共享网络。具体应用名单仍由用户后续决定，现阶段继续使用独立测试样例验证 OTA 所需能力。

自动发现未来可覆盖全部容器；实际更新仍需应用范围、资源归属、健康探针、回滚边界及原部署工具管理权移交的显式记录。此处仅记录本轮盘点方式，不表示已经实现 Agent 自动发现功能。

## 遗留事项

- 是否将 `backend` 应用栈纳入首批接管，尚未决定。
- 2026-10-23 用户确认实际应用、健康探针及备份/恢复负责人均为 Seeker32；获取期限、原部署管理权、具体业务探针及持久化数据恢复方案仍待明确。
- 当前本机仅观察到一个 Compose 栈；单容器场景继续由独立样例验证，真实 arm64 和现场设备后续补充。
- 此快照不替代真实试点设备盘点；4 台设备先行、扩大到 100 台的安排仍是后续试点计划。

## 关联文档

- [存量部署盘点表](../technical/Existing-Deployment-Inventory.md)
- [设备与支持范围基线](../technical/Device-Support-Baseline.md)
- [WSL 环境与基础验证](WSL-Ubuntu-24.04-Baseline-2026-10-23.md)
- [M0 证据索引](M0-Evidence-Index.md)
