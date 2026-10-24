---
schema_version: 1
id: ota-roadmap
type: technical
title: 边缘端 OTA 路线图与技术栈
summary: Go OTA Agent 的技术选择、Docker 与 Compose 升级模型、恢复机制及分阶段交付计划。
status: draft
lang: zh-CN
owners: [Team]
tags: [ota, go, docker, compose, roadmap]
updated_at: 2026-10-21
order: 20
area: ota
---

# 路线图与技术栈

## 目标与范围

使用 Go 实现边缘 Linux OTA Agent，优先保证升级可验证、失败可恢复、过程可追踪，再扩展远程管理和灰度发布。

第一版覆盖：

1. Docker 单容器：镜像、启动参数、网络和挂载配置更新。
2. Docker Compose 应用栈：Compose 文件、镜像、环境参数和配套配置联合更新。
3. 配置文件：下载、校验、权限与属主设置，以及 reload 或容器重建。
4. 镜像和配置按应用发布版本关联，支持恢复上一成功版本。
5. 允许短暂停机及容器重启，维护时间暂不固定；提供断网重试与 Agent/主机重启后的恢复流程。本次应用与配置升级不主动重启主机。

后续评估：Agent 自升级、离线发布、Docker Engine 与 Compose 插件自身升级、操作系统升级、零停机部署。业务数据和数据库迁移需要单独设计兼容及备份方案，不承诺随容器回滚自动恢复。

2026-10-23 设备基线已确认当前先用 WSL Ubuntu 本机测试；本机先用 Docker Hub 公有/本地镜像及当前网络，私有仓库和额外代理后续按需接入。先完成在线升级，离线升级保留在后续阶段；暂不固定维护时间、允许容器重建/重启，不自动重启主机。公网下载失败重试与完整离线包导入分别定义。当前暂无真实试点设备，4 台先行并扩大至 100 台保留为后续计划，见[试点范围](Device-Support-Baseline.md#首批试点范围)。Seeker32 统一负责应用健康探针提供、OTA 执行及后续事项；具体业务探针/恢复方案在实际接管前补齐。

## 总体架构

```text
管理 API / CLI → 发布管理服务 → PostgreSQL
                       ↑
                  HTTPS 拉取任务/上报状态
                       ↓
                   Go Agent
                 /     |      \
          OCI 镜像仓库  制品存储  本机执行器
                               ├─ Docker SDK
                               ├─ Docker Compose CLI 插件
                               └─ 配置文件管理
```

Agent 由 systemd 或 Supervisor 管理，按设备实际环境选择，主动连接管理服务。初期采用 HTTPS 轮询、随机抖动和指数退避，避免依赖设备入站网络。只有出现明确实时需求时再引入通知通道，任务记录仍作为执行依据。两类服务管理方式均需验证开机启动、退出恢复与重启后的状态核对，现场版本和验证计划见[设备与支持范围基线](Device-Support-Baseline.md)。

## 推荐技术栈

| 模块 | 初步选择 | 落地要求 |
| --- | --- | --- |
| 语言 | Go，受支持的稳定版本 | P0 锁定版本及支持架构 |
| 服务管理 | systemd 或 Supervisor（2026-10-21 用户确认） | 开机启动、退出恢复；日志接入按管理器适配，最低版本与验证记录待补齐 |
| 单容器执行 | 官方 Go SDK `github.com/moby/moby/client` | 固定依赖、协商 API 版本，验证设备兼容性 |
| Compose 执行 | Docker Compose CLI 插件，最低版本 v5.0.1 + `os/exec.CommandContext` | 使用 `docker compose`；最低边界验证 v5.0.1，补充验证 v5.6.0；P0 锁定实测组合，参数数组调用、超时后核对真实状态 |
| 本地状态 | SQLite，候选驱动 `modernc.org/sqlite` | 持久化任务、步骤、版本和恢复记录 |
| 通信 | `net/http` + HTTPS | 超时、身份验证、重试、幂等上报 |
| 日志 | `log/slog` + journald | 携带 task_id、release_id、app_id，敏感信息脱敏 |
| 发布协议 | 带 schema 版本的 JSON 清单 | 严格字段校验，兼容规则明确 |
| 安全 | TLS、独立设备身份、签名发布清单 | 可信公钥预置，定义密钥轮换、过期和重放策略 |
| 管理服务 | Go + PostgreSQL | 设备、任务、发布版本、审计 |
| 制品分发 | OCI Registry + HTTP/S3 兼容存储 | 镜像按 digest 固定，配置按哈希验证 |
| 验证环境 | Go testing、Docker、Linux VM、目标设备 | 覆盖实际执行与故障恢复 |

以上为技术决策草案；版本号和依赖清单在 P0 通过兼容性验证后固定。

### Compose 版本基线

2026-10-21 用户确定 Docker Compose CLI 插件最低版本为 v5.0.1，以该版本验证最低边界，原计划 v5.6.0 保留为补充验证候选。本文使用“Docker Compose CLI 插件”描述执行方式，不将当前插件统称为 Compose v2。

CLI 版本、`docker compose` 命令形式以及 Compose 文件格式是不同概念；CLI 升级到 v5 不意味着应在 `compose.yaml` 中填写 `version: "5"`。配置以 Compose Specification 和已验证的功能子集为准。

Agent 预检查读取 `docker compose version --short`，按语义版本核对 v5.0.1 下限及明确的支持矩阵，并验证实际使用的命令参数和配置能力。候选版本不等于已经完成兼容验收，达到最低版本也不代表自动接受全部更新版本。低于 v5.0.1 的插件及旧版 Python `docker-compose` 不进入首版支持范围；缺失、无法识别或未验证的组合在改变现有业务前拒绝，不自动升级运行时。其他组件候选版本及参考资料见[设备与支持范围基线](Device-Support-Baseline.md#候选验证环境)。

## 应用发布模型

每个发布版本包含完整目标状态：

```text
release/
├── manifest.json
├── compose.yaml          # Compose 类型发布
└── configs/              # 配套配置
```

清单至少包含：schema_version、release_id、app_id、发布类型、适用 OS/架构、最低 Agent/Docker/Compose 条件、镜像 digest、文件哈希与大小、启动规格、配置生效策略、健康检查和观察时间、回滚策略、签名信息。

环境参数应显式声明；密钥采用独立受控引用，禁止直接写入普通发布日志或诊断输出。发布版本不可原地修改，业务回退通过新的授权任务引用旧版本完成。

## 升级状态机与恢复

```text
接收 → 预检查 → 下载 → 校验 → 准备 → 激活 → 健康观察 → 成功
                                         ↓ 失败
                                     回滚 → 验证恢复
                                               ↓ 失败
                                           需要人工处理
```

- 每步记录执行意图、结果及必要恢复信息；启动时核对文件与 Docker 实际状态。
- SQLite 事务不能覆盖 Docker 和文件系统，执行器必须可重入并能处理部分完成。
- 首版主机级升级互斥；任务重复投递不重复产生副作用。
- 所有制品完成下载和校验后才允许切换；网络中断不提前停止旧业务。
- 新配置写入版本目录，保留上一成功版本及对应镜像、启动规格。
- 文件切换需考虑持久化顺序、同步及重启后的状态核对，不能将 rename 等同于整个升级事务完成。
- 配置使用目录挂载或明确的重建策略；验证符号链接及单文件挂载的实际生效行为。
- 业务健康检查与观察窗口通过后才提交成功；回滚失败停止自动切换并保留诊断。
- 垃圾回收保护当前版本、上一成功版本和正在执行任务的制品，禁止自动删除业务数据卷。

## Compose 专项约束

1. 固定 app_id 与 project name 的映射，显式指定版本目录、Compose 文件和环境文件，隔离不同应用。
2. 在切换前解析并校验 Compose 配置，验证支持的字段、架构、挂载、端口和外部网络/卷。
3. 首版镜像由 CI 构建，设备只拉取；拒绝未支持的 build、远程 include 等输入，禁止升级时临时下载未验证配置。
4. 预拉取全部镜像后执行 `compose up -d`，常规升级不先执行 `down`，禁止 `down -v`。
5. 文件哈希变化应映射到受影响服务，通过明确的 reload 或强制重建生效。
6. 定义必需服务、依赖顺序和一次性任务的判定规则，结合容器健康和业务探针验收。
7. 多服务切换不具备原子性；中途失败时用上一版本重新部署并逐项核对，包括新增或删除服务的处置。
8. 仅管理归属本项目的资源；任何 orphan 清理必须验证资源归属，不清理共享资源。
9. 对 privileged、宿主机路径和 Docker socket 挂载建立明确授权策略，发布签名不能替代本地权限边界。

## 分阶段路线图

| 阶段 | 目标 | 初步投入 | 对应里程碑 |
| --- | --- | --- | --- |
| P0 | 确定设备基线、发布协议、Compose 范围与恢复设计 | 约 1 周 | [M0 方案冻结](../milestones/Milestone-0-Baseline.md) |
| P1 | 本地单容器、Compose、配置及联合升级闭环 | 约 3～4 周 | [M1 本地升级闭环](../milestones/Milestone-1-Local-Upgrade.md) |
| P2 | 远程任务、设备认证、签名验证与状态上报 | 约 2～3 周 | [M2 远程 MVP](../milestones/Milestone-2-Remote-MVP.md) |
| P3 | 故障恢复、灰度控制、缓存管理和真实设备试点 | 约 2～4 周 | [M3 试点验收](../milestones/Milestone-3-Pilot.md) |
| P4 | 离线发布、多架构、自升级及主机维护 | 按需求拆分 | [M4 扩展能力规划](../milestones/Milestone-4-Extensions.md) |

以上是工作量估算，不是日历承诺；Compose 支持已计入 P1。各阶段以[里程碑验收](../milestones.md)为准，不以周数结束为完成标志。

## P0 待决策项

- 设备数量、CPU 架构、发行版、systemd 或 Supervisor / Docker / Compose 版本基线；已确认范围见[设备与支持范围基线](Device-Support-Baseline.md)，具体现场版本待补齐。
- 已有单容器及 Compose 部署方式，以及是否需要接管存量应用。
- 网络在线比例、带宽、代理、私有仓库认证、离线包需求。
- 可用磁盘、停机预算、健康探针、恢复时间目标及试点设备范围。
- 配置路径、密钥来源、允许的宿主机操作和数据迁移责任。
- 发布控制面是否已有平台，任务取消及维护窗口规则。

## 参考

- [Docker Go SDK](https://docs.docker.com/reference/api/engine/sdk/)
- [Compose 生产部署](https://docs.docker.com/compose/how-tos/production/)
- [Docker Compose v5.6.0 发布记录](https://github.com/docker/compose/releases/tag/v5.6.0)
- [Docker Compose v5.0.1 发布记录](https://github.com/docker/compose/releases/tag/v5.0.1)
- [Compose 版本与文件格式说明](https://docs.docker.com/compose/intro/history/)
- [SQLite Go 驱动候选](https://pkg.go.dev/modernc.org/sqlite)
- [TUF 安全模型，供后续可信更新机制评估](https://theupdateframework.io/docs/security/)
