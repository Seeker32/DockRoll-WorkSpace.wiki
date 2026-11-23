---
schema_version: 1
id: ota-recovery-security-design
type: technical
title: OTA 状态机、恢复与安全设计
summary: 定义可重入执行、逐步中断恢复、任务幂等互斥、签名与任务信任、回滚授权及人工处置边界，作为 M1 实现契约。
status: active
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, recovery, security, state-machine]
updated_at: 2026-10-24
order: 40
area: ota
---

# OTA 状态机、恢复与安全设计

## 范围与约束

本设计选定 M1 的执行与恢复规则，承接[设计 Story](../stories/Story-Recovery-Security-Design.md)、[manifest v1.0](Release-Manifest-Schema-v1.md)、[兼容性矩阵](Compatibility-Matrix.md)和[设备基线](Device-Support-Baseline.md)。设计及作者技术自审完成于 2026-10-24，见[评审记录](../evidence/Recovery-Security-Review-2026-10-24.md)；M0 最终验收另行进行。

M1 实现单容器、Compose、配置及联合更新的本地闭环；M2 在相同执行入口前增加设备认证和远程任务授权。本文不新增 manifest 字段，不交付 SQLite 迁移、执行器或生产密钥，也不将设计走查视为故障实测。

约束如下：

1. 一台主机只有一个 OTA 写入执行器。所有下载校验完成前不停止旧业务；所有任务先记录意图，再产生外部副作用，最后核对并记录结果。
2. SQLite 只保证数据库事务，不与 Docker、配置文件组成原子事务。成功依据实际服务集合、镜像、配置和业务健康，不能只看 CLI 退出码。SQLite 的原子提交范围见[官方说明](https://www.sqlite.org/atomiccommit.html)。
3. 自动回滚必须有切换前已固定且在本机可用的恢复目标；不删除业务卷，不运行宿主机迁移脚本，不自动重启主机。
4. 发布签名证明内容来源；任务授权决定谁可在何设备执行；本地权限决定允许哪些宿主机能力。三者必须分别通过。
5. 当前版本、上一成功版本、恢复目标和活动任务制品始终受 GC 保护。数据库损坏、归属不明、回滚失败时停止自动切换。

## 状态机与可观测状态

主路径按顺序为 `received → prechecking → downloading → verifying → preparing → activating → observing → succeeded`。切换前失败终止为 `failed` 或 `cancelled`；切换后失败进入 `rolling_back → verifying_recovery → rolled_back`，恢复失败进入 `manual_required`。`rolled_back` 表示升级失败且旧业务已恢复，不算升级成功。

所有状态共同持久化 `taskId/state/stateRevision/updatedAt/errorCode`；状态变化和同序号事件在一个数据库事务内提交。下表字段为内部模型名，不改变 manifest 的 camelCase 契约。

| 状态（对外 stage） | 进入条件 | 退出条件与后继 | 额外持久化内容 / 对外证据 |
| --- | --- | --- | --- |
| `received`（接收） | 入口身份/权限检查通过，任务身份与授权收据原子落库 | 获得执行资格 → `prechecking`；取消 → `cancelled` | 目标 digest、幂等键、授权人/来源、序号、任务有效期；排队原因 |
| `prechecking`（预检查） | 主机写锁已持有，无其他活动/待人工任务 | 兼容、权限、资源、旧业务与回滚条件通过 → `downloading`；不通过 → `failed` | 主机/daemon 身份、版本、空间、资源归属、策略版本和拒绝原因 |
| `downloading`（下载） | manifest 的来源、签名、任务绑定均通过 | 全部制品/镜像在本地 → `verifying`；重试耗尽 → `failed` | 每个 digest、临时路径、ETag/进度、重试次数/下次重试时间；已收字节 |
| `verifying`（校验） | 下载完成 | 大小/哈希、镜像平台、Compose 语义及挂载校验全部通过 → `preparing`；失败 → `failed` | 校验结果、签名 keyId/信任版本、渲染后规格摘要；被拒字段路径 |
| `preparing`（准备） | 已验证制品可用，旧业务未被修改 | 恢复快照/镜像/配置、保护引用和切换计划持久化，再次检查授权与实际状态 → `activating` | 固定恢复目标、基线规格摘要、逐文件/服务操作计划、预算；准备完成证据 |
| `activating`（激活） | 事务已提交 `activationStartedAt` 和第一项变更意图 | 目标完整实际状态收敛 → `observing`；失败或预算不足 → `rolling_back` 或 `manual_required` | 每项动作的前/后指纹、实际容器 ID、配置进度、CLI 进程身份；切换进度 |
| `observing`（健康观察） | 规格/文件核对通过 | 连续观察满足健康要求 → `succeeded`；失败 → 恢复策略 | bootId、观察开始、最近探针结果、连续成功时长/失败数；业务可用时间 |
| `succeeded`（成功） | 成功事务提交，部署指针及事件一致 | 终态；重复投递只返回结果 | current/previousSuccess 指针、完成时间、实际摘要；结果 `success` |
| `failed` / `cancelled`（失败/取消） | 尚未提交切换边界且无业务修改，已停止子进程并核对 | 终态；仅释放临时制品引用 | 失败阶段/代码或取消收据；结果 `failed` / `cancelled`，旧业务是否仍可用 |
| `rolling_back`（回滚） | 已切换且策略允许；恢复目标已授权且可用 | 完整恢复规格部署完毕 → `verifying_recovery`；超限/无法确认安全 → `manual_required` | recoveryId、原失败、目标摘要、每步意图、尝试次数、固定截止时间 |
| `verifying_recovery`（验证恢复） | 恢复动作已完成 | 服务、配置、卷/端口及恢复健康通过 → `rolled_back`；剩余预算内可重试 → `rolling_back`，否则转人工 | 恢复实际摘要、健康样本和恢复时间；恢复进度 |
| `rolled_back`（已恢复） | 恢复验证与部署指针更新同事务提交 | 终态；不再尝试原升级 | current=恢复目标、保留原失败、恢复结束；结果 `failed_recovered` |
| `manual_required`（人工处理） | 回滚失败、被禁止、归属/信任/持久化无法确认 | 自动执行终止；本地授权处置后建立新任务 | 主机隔离标记、当前实际摘要/未知项、诊断引用、保护引用；结果 `manual_required` |

`retryCount/nextRetryAt` 是当前步骤字段，不另造“重试任务”。切换后 `rollback.failureAction=keep_failed` 表示不自动回滚，直接进入 `manual_required` 并保留现场；`escalate` 表示先按授权目标回滚，回滚无法完成时转人工。首次部署没有健康基线或可验证恢复快照时，M1 在预检查拒绝自动升级，初次安装走单独的本地部署流程。

## 持久化模型与事务边界

数据库位于本地 `/var/lib/dockroll/state.db`，目录 root:root `0700`，数据库及旁文件 `0600`；禁止放在 NFS/共享目录。M1 选用 SQLite 单写连接、`journal_mode=DELETE`、`synchronous=EXTRA`、`foreign_keys=ON`，启动读取并确认设置生效；不引入 WAL 和多个写入器。EXTRA 的目录同步行为见[SQLite PRAGMA](https://www.sqlite.org/pragma.html#pragma_synchronous)，存储是否兑现同步仍须 M3 验证。

| 记录 | 主键、关联和最小内容 |
| --- | --- |
| `tasks` | `taskId` 主键；唯一 `(deviceId,idempotencyKey)`；appId、action、targetReleaseId/digest、请求摘要、授权收据、状态/修订、取消请求、切换时间、预算、结果；同主机最多一个未终结的执行任务 |
| `steps` | `(taskId,stepName,operationKey,attempt)` 唯一；task 外键；`intent`、前置指纹、目标指纹、输入摘要、进程身份、开始/截止时间、实际结果/错误；每个服务/配置文件都有独立 operationKey |
| `releases` | `(appId,releaseId)` 唯一且不可变；manifestDigest、完整签名 manifest 的文件哈希、制品路径/哈希、镜像 digest→平台 image ID、验证时 keyId/信任版本；同 ID 不同摘要直接冲突 |
| `deployments` | appId 主键；current、previousSuccess 和 lastVerifiedRecovery 引用；当前完整启动规格/配置集合与资源清单摘要；回滚后 current 改为恢复目标，previousSuccess 不得指向失败目标 |
| `recoveries` | recoveryId 主键、task 外键；来源部署、固定恢复目标/快照、授权凭据、原错误、恢复次数/截止、验证/人工结果；不覆盖原任务失败原因 |
| `authorizations` | commandId 唯一、设备最高已消费序号、nonce 唯一、请求摘要、身份/权限/keyId、信任版本及授权结果；本地 CLI 和远程入口共用；cancel 收据绑定 targetTaskId |
| `events` | `(taskId,eventSeq)` 唯一；追加状态/诊断摘要、上报确认游标；与状态同事务写入，形成持久化待上报队列 |

大文件不塞入 SQLite；记录受保护文件的路径和哈希，文件完整落盘后才插入可使用引用。任务、步骤、版本和恢复记录通过外键关联，释放任务引用不等于删除版本或业务数据。SQL 迁移和索引语句由 M1 实现，本设计冻结的是上述唯一性与关系。

每项有副作用的动作遵循：

1. **事务 A**：检查当前 stateRevision、取消标记和前置条件；插入操作 `intent`、目标摘要、重试/截止值与制品保护引用，提交后才能行动。切换边界也在此提交。
2. **事务外**：核对当前文件/Docker 指纹。已符合目标就不再执行；符合预期基线才执行；已知部分结果按计划补齐；无法归属或未知漂移转人工。
3. **事务 B**：重新读取实际状态，提交操作结果、下一状态及 eventSeq；成功时原子更新部署指针及保护引用。数据库提交失败不能声称成功，下次从同一意图重新核对。

外部调用期间不持有 SQLite 事务。准备/预检查可分两遍：第一次只对有界 manifest 做结构、签名、权限与兼容检查，下载后才能解析被哈希绑定的 Compose/配置内容并完成完整预检查。验签前不解析/执行 Compose，不访问 manifest 提供的宿主机路径。

## 文件与实际运行状态

发布制品存入 `/var/lib/dockroll/releases/<appId>/<releaseId>/`，下载临时文件位于相同文件系统的受控 staging 目录；目录不对业务用户可写。新文件按顺序写入、设置属主/权限、`fsync(file)`、rename 到最终位置并 `fsync(parent)`，确认后再提交数据库引用。只 rename 不保证目录项持久化，见[fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html)。同步错误立即停止新增副作用，数据库不可写时也禁止继续切换。

配置目标仍为 manifest 规定的 `/etc/dockroll/apps/<appId>/...`，不改变现有路径契约：

- 准备阶段保存每个目标的旧内容/哈希、存在与否、mode/uid/gid，以及完整旧配置集合；新临时文件放在目标同一目录，禁止跟随符号链接。激活阶段逐文件替换并同步目录，多文件替换不承诺原子性。
- 稳定目录 bind mount 使用同一目录内文件替换，所有文件到位后执行容器内 reload 或 restart；单文件 bind mount 替换 inode 必须 `recreate_container`。`restart_container` 不适用于这种单文件替换，预检查拒绝该组合并要求发布者改策略，不能仅靠 restart 宣称配置生效。
- 不以替换宿主机目录符号链接让已有 mount 自动切换。reload/health 命令通过 Docker exec 参数数组在受管容器内运行，不调用宿主机 shell；必须是声明的可重复操作，业务方不能确认 reload 幂等性时要求重建策略。
- 回滚恢复完整配置集合和元数据，包括恢复被替换文件、移除本任务新建的受管配置文件；不删除未记录的用户文件，也不修改业务数据目录内容。实际配置生效需业务探针或配置版本回读，不能只比较宿主机哈希。

Docker 状态核对统一读取：固定 daemon 身份、受管 appId 标签及 Compose project/service 标签、容器 ID、平台 image ID/RepoDigests、启动规格、挂载、端口、restart/health 状态和预期服务集合。manifestDigest 不能替代 Docker 平台镜像指纹；多架构镜像需保存 registry 索引/平台 digest 与本地 image ID 的对应关系。配置类型发布还须引用当前应用启动规格，否则无法执行重建与回滚。

Compose 用固定 project name、显式 `--project-directory/-f/--env-file`，最小环境执行；不继承用户 `COMPOSE_*`、`DOCKER_HOST` 等隐式设置，连接已登记的本地 daemon。下载完成后激活/回滚禁止临时拉镜像或构建。常规升级不先 `down`；目标集合外的容器只能在确认本应用归属后逐项停止/移除，不盲用 `--remove-orphans` 或 prune。共享网络和所有业务卷均保留。

## 步骤与中断后核对恢复

Agent 启动先取得主机锁、确认旧执行子进程已退出、数据库能恢复且完整性检查通过，再读取未终结任务及主机人工隔离标记。即使没有未终结任务，也对已登记部署做只读摘要核对，漂移时隔离并报告；不自动重部署历史成功任务。Docker 不可达表示“未知”，不能当作容器不存在；daemon 身份变化直接转人工。

| 中断位置 | 读取的意图/记录 | 核对文件和 Docker 实态 | 继续、重试或回滚判定 |
| --- | --- | --- | --- |
| 接收 / 事务未提交 | tasks、authorizations、最高序号 | 无任务意图不得有业务变更；核对已登记部署 | 已提交返回同任务；未提交允许同一请求重送；同键异内容拒绝 |
| 预检查 | 主机/策略快照、基线摘要 | 当前版本、空间、权限、project/标签/卷、旧业务健康 | 重新检查；不满足则切换前失败，保持业务；外部漂移须隔离 |
| 下载 | 每项下载意图、临时路径/偏移/ETag | staging 文件大小、镜像是否完整存在；业务仍旧版本 | 稳定对象/ETag 可续传，否则重下该项；只有完整哈希通过才标记完成；网络失败退避 |
| 校验 | 制品声明、校验结果、keyId/信任版本 | 重算文件哈希/权限；inspect 本地镜像/平台；重新做 Compose 及权限检查 | 所有检查重新确认后推进；哈希/签名失败拒绝并隔离污染项，不停旧业务 |
| 准备 / 快照落盘但 DB 未提交 | 准备意图、快照/操作计划、恢复保护引用 | 快照/临时文件是否完整、旧基线是否未变、恢复镜像是否在本地 | 完整文件可按哈希补记；不完整重建；基线漂移或恢复不可用时拒绝切换 |
| 切换意图已提交，第一动作未知 | activationStartedAt、逐项 intent 和前置/目标指纹 | 文件可能仍旧版；容器也可能已改变；确认无旧 CLI 继续运行 | 已过切换边界，取消不再标记 cancelled；完全旧态且授权仍有效可执行计划，授权失效/预算耗尽则恢复旧态并验证 |
| 激活：单容器 | 创建/停止/重建意图、旧完整规格 | 同 app 的全部容器、名称/端口占用、镜像/挂载/配置指纹 | 已达目标不重复创建；已知部分状态且预算允许时补齐；冲突或失败按恢复策略处理，未归属容器不删除 |
| 激活：Compose 部分服务完成 | 每服务意图、目标/旧完整集合 | `compose ps --all` + project 标签 `docker ps -a` + inspect，包括退出容器 | 全部目标且无旧受管残留则观察；部分完成按计划收敛；失败则完整恢复旧集合，恢复被删服务并清除本任务新增的受管服务 |
| 激活：配置替换/reload 被杀 | 每文件旧/新哈希、存在性、apply 意图 | 每文件只能为已记录旧/新值；容器 mount、配置版本、reload 可能已执行 | 已知混合态补齐后重复幂等 reload/重建；异常第三种内容转人工；失败还原完整集合并验证，不把 CLI 被杀当成未执行 |
| 健康观察 | 实际部署摘要、bootId、观察开始/样本 | 规格未漂移、容器重启次数、业务探针 | 中断丢失连续性，重新观察完整窗口；不刷新全局激活预算。失败/预算不足则回滚 |
| 成功提交前后 | 步骤结果、部署指针、终态事务、eventSeq | 成功前重查目标及健康；成功后仅核对漂移与补上报 | 未提交则仍观察并重新验证；已提交不重复升级、不因上报丢失回滚 |
| 回滚中 | recoveryId、固定目标、每步 intent、次数/原截止 | 旧配置/镜像/完整服务集的部分恢复状态、端口、卷 | 已恢复项跳过，其余继续；重启不重置次数/截止，不再切回失败目标；超限/不安全转人工 |
| 验证恢复 | 恢复摘要、探针/观察预算 | 目标规格、业务探针、卷挂载和共享资源保留 | 完整恢复验证后才 rolled_back；重启重做观察但沿用恢复截止；失败按剩余次数/时间重试或人工 |
| 终态 / 人工处理 | 任务结果、主机隔离标记、事件游标/保护引用 | 只读盘点实际状态、诊断是否可读 | 终态仅补报；人工标记跨重启保留，任何远程重试不得解锁 |

上述核对适用于进程被杀和主机重启后的逻辑恢复；断电后的文件丢失、设备缓存/磁盘损坏不能据此认定通过。数据库/快照损坏时不新建空数据库覆盖历史，不猜测哪一版本成功，保留现场转人工。

## 任务身份、幂等、互斥与取消

任务采用唯一 `taskId`（UUID）及设备范围 `idempotencyKey`；目标由 `(appId,releaseId,manifestDigest)` 唯一绑定，不能只按 releaseId 判断。请求摘要覆盖设备、action、目标、预期当前部署摘要、回滚授权、有效期；认证成功后先查 commandId/幂等键，相同摘要返回原任务和当前状态，不续期、不重跑；不同摘要返回 `TASK_CONFLICT`。终态、失败和取消收据也保留，恢复状态数据库前不得丢弃去重/最高序号信息。同目标的新 taskId 在 current 已匹配且健康时作为无变更成功，不创建第二套应用。

主机锁使用本地固定 `/run/dockroll/upgrade.lock` 的 `flock(LOCK_EX|LOCK_NB)`，root 控制目录、文件不删除/重建。Agent 整个写入生命周期持锁，本地 CLI 只经受权 Unix socket 提交请求，不能自行绕过执行器。锁争用返回 `HOST_BUSY`；队列可持久化接收任务，只有一个可进入预检查。手工维修、信任更新和 GC 也走同一锁；`manual_required` 的持久化隔离标记阻断整机新升级，不因进程锁释放失效。flock 是协作锁，文件描述符关闭后的释放语义见[flock(2)](https://man7.org/linux/man-pages/man2/flock.2.html)，它不能约束宿主机 root 的其他工具。

只杀父 Agent 不保证 Compose 子进程停止：M1 给 CLI 建独立进程组，持久化 bootId/PID/进程开始标识/PGID；超时先终止进程组并等待退出，再核对 Docker。服务管理器须在重启 Agent 前清空旧执行子进程（systemd 使用 control-group 杀进程；Supervisor 验证 stopasgroup/killasgroup）。无法证明旧 writer 已退出时，持锁但只读并转人工，不允许第二个 CLI 并发。Docker daemon 已接受的请求仍可能继续完成，故停止 CLI 后仍须核对并等待相关资源无变化、无进行中操作；不能证明已静止时转人工。

取消以事务顺序划界：

- `activationStartedAt` 未提交：cancel 原子设置 `cancelRequested`；执行器在事务 A 检查，停下载/子进程、核对业务未变后标记 `cancelled`。准备阶段不修改业务。
- 切换事务先提交：cancel 返回 `CANCEL_TOO_LATE`，记录请求并按当前恢复策略完成观察/回滚；不能结束 CLI 后直接报告“已取消”。用户要回退已成功版本时须提交新的授权 rollback 任务。
- 终态取消只返回已有结果；远程取消需要匹配设备、taskId 和 `cancel` 权限，不能授予人工解锁权。

## 失败分类、预算与上报

| 类别 / 例码 | 切换前 | 切换后 |
| --- | --- | --- |
| 可重试：`NETWORK_TIMEOUT`、`REGISTRY_429`、短暂 daemon 不可达 | 1/2/4/8/16 秒上限、加 0～20% 抖动，最多 5 次重试；持久化重试次数，耗尽 failed | 仅在已记录操作和剩余恢复预算内重试；不得重拉完整发布或刷新截止 |
| 不可重试：`SIGNATURE_INVALID`、`TASK_REPLAY`、`POLICY_DENIED`、`SCHEMA_UNSUPPORTED`、`ARTIFACT_MISMATCH`、空间不足 | 拒绝并指出字段/规则，旧业务不动；需要修正后新任务 | 信任/权限不能靠重试放宽；已改变业务时只执行仍获准的恢复，否则人工 |
| 执行/健康失败：`ACTIVATE_FAILED`、`HEALTH_FAILED`、`BUDGET_EXCEEDED` | 预检查发现则 failed | 记原失败，按 rollback 策略恢复；keep_failed 转人工 |
| 需人工：`OWNERSHIP_UNKNOWN`、`STATE_CORRUPT`、`DISK_IO_ERROR`、`ROLLBACK_FAILED`、`RECOVERY_UNTRUSTED` | 隔离主机；能写库则持久化，否则停止写入并告警 | 停止自动切换、保留诊断与保护引用；不得用清理/重建库“自愈” |

按[基线计时](Device-Support-Baseline.md#停机与恢复计时口径)，从业务不可用到恢复 ≤180 秒，确认失败到旧业务恢复 ≤60 秒；断电/磁盘损坏另验收。正常执行进程内用单调时钟，持久化 UTC 截止与 bootId；重启后根据可信时间扣除已用时间，绝不重置截止。时钟回退/未知时不再续跑新激活，优先验证/恢复；无法可信计算恢复预算时标记预算未知并告警，仍只允许一次有界恢复，失败转人工，不能宣称满足 RTO。

准备阶段必须给出经应用负责人确认的激活、启动宽限/探针检测、观察、恢复部署及恢复观察预算：保守总和 ≤180 秒；恢复部署与恢复观察总和 ≤`min(rollback.deadlineSeconds,60)` 秒。`deadlineSeconds` 从确认失败开始且包含验证恢复，不能恢复部署用满 60 秒后再开始观察。180 秒运行截止保守地从第一项可能中断业务的动作开始；预计剩余时间不能容纳回滚时立即进入恢复，不能等待新版本观察耗尽。即使目标服务表面健康，也必须在成功提交前完成规定观察窗口。

例如预算可为激活 30 秒、启动/失败检测 20 秒、观察 60 秒、回滚部署 30 秒及恢复观察 20 秒，共 160 秒，恢复 50 秒；这仅为预算示例，不是当前设备实测。若旧目标的健康观察参数无法放进恢复预算、`stopGracePeriodSeconds` 太长或没有业务探针，预检查拒绝，不自动缩短验收窗口。`health.retries` 为启动宽限结束后连续失败阈值；观察窗口从首次全量满足开始，任一失败打断连续性，达到阈值或总预算截止则失败。必需服务按 manifest 的 successCriteria 判定，另强制校验完整服务集合与归属；required=false 的服务也不能遗留错误规格/占端口的旧容器。

每次状态变化在本地提交 `(deviceId,taskId,eventSeq,stateRevision,stage,result,releaseId,manifestDigest,errorCode,retryable,observedAt)` 与安全摘要，M2 按 `(deviceId,taskId,eventSeq)` 幂等上报，服务端只推进较新修订；ACK 游标独立更新。断网上报失败不回滚、不重新执行任务，终态事件保留到确认收到。事件空间不足时拒绝新任务，不丢弃未确认终态；诊断采用有界轮转，资源准入预留恢复与事件空间。

诊断导出默认只包含脱敏任务/步骤/事件、版本和制品哈希、归属资源清单、探针摘要及退出码；不直接导出 SQLite、完整 inspect、渲染 Compose、配置正文、环境变量、reload/health 任意输出或进程 argv。Authorization/Cookie、私钥、口令/token、registry 凭据、带签名 URL 的 query/userinfo 全部剔除；错误只输出受控代码/字段路径，容器输出按白名单截断脱敏。确需敏感原文时由本地管理员单独提取，不进入普通上报。诊断包 root:root `0600`，读取/导出有身份与审计记录，不自动外传。

## 信任根、公钥生命周期与设备身份

### 发布信任

M1 默认发布签名为 Ed25519；manifest 已允许的 `ecdsa-p256-sha256` 只在本地信任策略明确批准同算法/曲线的 keyId 时接受，验签保持现有校验器的 DER ECDSA 编码。继续使用删除 `signature.signature` 的既定 RFC 8785 受限字节及 manifestDigest，不另造一种 digest。跨语言实现须拒绝重复 JSON key、非有限数/浮点、无效 Unicode，整数绝对值不得超过 `2^53-1`；这些是 M1 入口加固检查，当前离线校验器不应被当作生产完整信任实现。JCS 输入约束依据[RFC 8785](https://www.rfc-editor.org/rfc/rfc8785.html)。

信任根选用 Ed25519。设备安装阶段由本地管理员核对生产根公钥指纹，预置到 root:root `0644`、目录 `0755` 且不可被 Agent 外业务用户修改的 `/etc/dockroll/trust/`；根私钥离线保管，不进入设备、发布包或仓库。样例 `samples/keys` 一律不列入生产信任。M1 测试环境使用另行显式安装的开发根，环境标识与生产隔离。

根公钥只验证一份版本化信任策略；策略载荷包含 `trustVersion`、环境/设备范围、`notBefore/expiresAt` 以及各 key 的 keyId、公钥/算法、role（release/task）、appId 范围、有效期与撤销状态，根对规范化载荷签名（签名信封不在载荷内）。任务 key 不得签任意发布，release key 不得发任务或修改信任。信任策略只收取更高版本并持久化最高版本；先完整写盘/同步，再提交生效指针；恢复时严格核对摘要/版本，不能回退到更早策略。根自身的有效期和指纹属于本地安装记录。

| 事件 | 规则 |
| --- | --- |
| 发行/任务公钥预置 | 根签策略授予明确 role/appId/环境，未知 keyId、算法不符或越权拒绝；不在线按 manifest 中的地址找公钥 |
| 正常轮换 | 旧 key 尚有效时下发更高 trustVersion，先让设备同时信任新旧 key；确认设备接受后切换签名者，再撤销旧 key；激活前重查当前策略 |
| 根轮换 | 新根及安装记录由旧根、新根双签且版本递增，经本地管理员授权导入；旧根已过期/失陷时只允许现场核验指纹的本地恢复，不接受发布包自带的新根 |
| 过期 | 新任务接收和首次激活时，可信当前时间、signedAt 均须在 key 有效期内，策略/根也须有效，`createdAt <= signedAt <= now+300秒`；时间戳来自签名者，不能单靠它证明历史签名可信 |
| 撤销/失陷 | 更新策略后立即禁止对应 key 的新激活；已运行服务不自动停机。已固定恢复目标若命中显式 key/digest 禁用也不得自动部署，转人工选可信目标 |
| 已固定的本地恢复 | 接收且准备时在信任有效期内完成验签、保留信任版本/哈希和本地授权凭据的恢复目标，可在普通时间过期后用于该任务恢复；不能借此授权新的历史回退，显式撤销/禁用始终优先 |

策略过期时不接受新升级；设备离线不能刷新信任有效期。已接受但未激活的任务等待补齐有效信任/授权，过了任务期限则失败。切换已经开始的任务仅允许依据持久化授权完成当前收敛或恢复，不能扩大权限。离线设备无法即时知道尚未收到的撤销；本设计以策略有效期限制窗口，不声称实现完整 TUF 或防止已掌控宿主机 root 的攻击者回滚磁盘快照。

### 任务授权与重放防护

M1 本地提交仅允许 Unix socket 的管理员 peer UID，socket `0600`；Agent 自己生成并持久化 commandId、nonce 和单调设备序号，记录本地授权身份。无远程未认证 HTTP 入口。M2 设备以独立 mTLS 客户端证书主动连接固定 HTTPS 服务，校验服务端证书和主机名，禁止跳过 TLS 验证；deviceId 由注册分配并绑定证书身份，不以 MAC、IP 或可复制的机器名认证。

M2 任务信封由独立 task 角色 key 签名，最少绑定 `commandId/taskId/deviceId/appId/action/releaseId/manifestDigest/expectedCurrentDigest/idempotencyKey/sequence/nonce/issuedAt/expiresAt/rollbackAuthorization`；cancel 额外绑定 targetTaskId。签名覆盖全部载荷、算法/keyId/信封版本，不含签名值，规范化复用现有 JCS 规则；具体 API/信封 schema 属于 M2，不能塞进严格拒绝未知字段的 manifest。

接收顺序为：有界解析 → 身份、信任/签名、目标权限检查 → 查已消费收据（重复只返回旧结果）→ 检查当前时间与新序号/nonce → 一个事务写授权收据、推进最高序号并建立/取消任务。新命令 `sequence > highestAcceptedSequence`，nonce 未见过；相同 commandId 不同摘要拒绝。控制面按设备串行发命令，乱序旧序号拒绝后由服务端重发新命令，设备不回退最高序号。接收消耗序号，即使任务随后失败也不退还。

本设计选定远程新任务满足 `0 < expiresAt-issuedAt <= 24小时`、`issuedAt <= now+300秒` 且 `now <= expiresAt`；安装/恢复后未确认系统时间同步或比持久化可信时间回退超过 300 秒时，不接受新任务。激活前必须仍未超过 expiresAt，并复核 expectedCurrentDigest、权限/信任、取消状态；重复投递不延长任务生命。manifest 不增设 nonce/序号，也不靠 semver、createdAt 或 signedAt 大小判断“新旧”；旧签名内容只有在新授权任务明确引用该 digest 时才可能执行，防止重放历史包直接触发回退。

设备私钥 root:root `0600`，证书轮换须与已认证设备或本地注册流程绑定；设备被撤销后控制面拒绝其取任务/上报。更换磁盘、数据库恢复/丢失或克隆设备时必须重新登记身份并从可信控制面恢复序号与信任版本，禁止从零计数继续用旧证书。M1 没有远程身份时也不允许通过删除本地 DB 清空重放记录。

## 回滚授权与本地权限

自动故障恢复与操作员主动回退使用不同授权：

| 操作 | 必要授权与目标规则 |
| --- | --- |
| 自动恢复 `previous_release` | 原任务明确允许，准备时将当时已验证 current 的完整 manifest/规格/配置固定为 recovery target；后续不重新解释“previous”，也不跟随它的 rollback 形成递归链 |
| 自动恢复 `explicit_release` | 原任务 rollbackAuthorization 精确授权该 appId/releaseId/manifestDigest，准备阶段已验签、兼容、健康/数据兼容并缓存完整目标；发布签名中的 targetReleaseId 本身不授予回退权限 |
| 操作员主动回退 | 新 action=rollback、更新 commandId/序号和有效期，授权精确历史 digest；按一次新部署做权限检查及观察，current 变化需匹配 expectedCurrentDigest |
| 接管存量应用 | 本地管理员单独授权 appId/project、容器 ID、受保护卷/路径及快照；仅有同名 project/标签不够。无可重建、可健康验证的旧完整规格时拒绝切换 |
| 人工解锁/选替代目标 | 本地管理员认证，提供诊断/原因、预期实际摘要及新任务授权；不能改 DB 状态伪造成功，不能让远程重试自动清人工标记 |

回滚不回写业务数据库、不运行数据降级脚本；应用负责人须在接管前确认旧版本能读取升级后数据，或另有恢复方案。缺少该确认不允许以“容器可重建”推导“可回滚”。密钥引用只存引用与受控版本/可用性证据；恢复所需旧 secret 版本必须由本地 secret provider 继续提供，不把明文复制进快照。无法保留/获得恢复版本则预检查拒绝。

本地策略由管理员安装、普通发布不可修改；对照 manifest allowlist 取交集，不可放宽 schema。Docker 控制权具有宿主机高权限风险，官方说明见[Docker Engine security](https://docs.docker.com/engine/security/)。M1 Agent 是受信任的宿主机执行组件，不能把加入 docker 组视作受限沙箱。

| 能力 | M1 默认与授权边界 |
| --- | --- |
| `privileged`、host PID/IPC、devices、cap_add、security_opt 绕过 | 默认拒绝；本地批准也不能越过当前首版子集，须先单独评审/升级契约后才可支持 |
| 宿主机 bind/config 写路径 | 只允许 manifest 中既有 appId 路径，且须命中本地 root 管理的应用授权；realpath 后复查边界，父目录不得被业务用户换链接；用目录 fd/禁止跟随 symlink 的方式避免检查后替换；拒绝覆盖 Agent 状态/密钥/信任目录 |
| Docker socket | 只允许 Agent 连接登记的 daemon；禁止挂进任何业务容器；变更 daemon 端点、代理权限需本地管理员，发布者无权指定 |
| host 网络、公开端口、外部卷/网络 | manifest 可表达不等于自动获准；需本地按 appId 允许的网络模式、端口范围、卷/网络身份，冲突预检查拒绝 |
| secrets | provider/ref 须匹配本地应用授权，file 只在 `/run/dockroll-secrets/` 且不跟随逃逸链接；不允许任意读取 Agent 进程 env 或其他应用密钥 |
| 接管/删除资源 | 单独本地接管授权；只移除记录归属的容器/本任务资源；所有业务数据卷、sharedResources 和宿主机数据目录禁止 OTA 删除，禁 `down -v`/prune |
| reload/健康命令 | 仅 Docker exec 至受管容器、已授权发布中的参数数组，超时/输出有界；不支持宿主机任意脚本，镜像仍须满足上述权限限制 |

制品 URL/registry 由本地配置的来源与网络范围约束，禁止下载 URL 覆盖信任根/任意路径或携带外传凭据；HTTPS 重定向须重新检查来源，不跨域转发 Authorization。Compose 插值/解析仅传已登记 env/secret 引用，完整渲染内容不记日志；支持子集由[参考发布包 Story](../stories/Story-Release-Packages.md)冻结，权限交集是其不可放宽的前置边界。

## 人工处置与制品保护

回滚次数按 `rollback.maxAttempts`（最多 3）及共享截止双重限制；同一次恢复重入不新增尝试，发起新一轮已失败恢复动作前先持久化增加计数。失败原因为不安全/不可验证时直接人工，不为凑满次数反复切换。达到次数/截止后停止全部自动业务变更、保持现有运行状态，不自动停止尚健康的服务。

转人工时保留新旧 manifest/Compose/配置快照、镜像、每步意图、探针摘要、原失败与恢复失败、实际资源盘点和主机隔离标记；不能回收这些引用来解决磁盘不足。诊断失败时至少留下受控错误码到服务日志；禁止在状态存储失败后继续 Docker 写操作。普通 GC 只删未被 current、previousSuccess、recovery 或活动/人工任务引用的发布制品；不执行 Docker 全局清理，不删业务卷。去重收据/最高序号不能随制品 GC 删除。

本地处置顺序是：取得同一锁并认证 → 导出脱敏诊断、检查磁盘/daemon/归属/卷及备份 → 选择可信且数据兼容的目标或修复外部条件 → 创建与实际基线绑定的新处置任务 → 完整健康验证并记录操作者/理由/目标 → 清主机隔离标记。维修任务执行期间维持隔离且只放行这一任务；失败保持隔离，原任务仍为 manual_required，审计记录关联处置任务。任何步骤不以删除业务卷、全局 down 或清空数据库作为标准处理方式。

## M1 验证交接与未决事项

以下是 M1 必须实现的验收场景，本次仅做设计走查：

| ID | 故障/攻击输入 | 预期可断言结果 |
| --- | --- | --- |
| V1 | 每个事务 A 前后、外部动作后/事务 B 前杀 Agent，再重启 | 按本页恢复表收敛；没有重复容器/并发 writer；无成功证据不报成功 |
| V2 | 相同请求重复、同键异摘要、乱序序号、跨设备任务、过期任务 | 同请求同结果，其余拒绝；失败/重启不重置序号；重放不触发历史回退 |
| V3 | 两入口并发、GC 与升级并发、kill 父 Agent 留 CLI | 至多一个 writer；旧子进程未确认退出时拒绝新执行；受保护制品不被删除 |
| V4 | 下载断网、上报断网、daemon 不可达、下载对象改变 | 下载不影响旧业务；上报只补事件；未知态不当作不存在；最终哈希不符拒绝 |
| V5 | Compose 更新一半且服务有增删；配置替换一半或 reload 已执行未记结果 | 恢复旧完整集合/配置与生效状态，无端口残留，业务卷内容保留 |
| V6 | 新版健康失败、回滚失败/超时、keep_failed、重启发生在回滚中 | 回滚只指向固定授权目标；不重置预算/次数；失败人工隔离跨重启保留 |
| V7 | 替换签名、未知/过期/撤销 key、旧 trustVersion、重复 JSON key、时钟回退 | 新激活拒绝；只有有记录且未显式禁用的恢复例外可用；不绕过本地权限 |
| V8 | symlink 路径替换、Docker socket/privileged/其他 app secret、敏感 CLI 输出 | 路径/权限拒绝，执行不扩大宿主机能力；普通日志/诊断无密钥与配置正文 |
| V9 | SQLite 提交/文件同步失败、快照丢失、切换后数据不兼容 | 无意图不执行；损坏/无法恢复时隔离，不新建空库、不删卷 |
| V10 | 连续观察中重启、旧单文件 bind inode、预算不足 | 重做完整观察但不续总预算；单文件替换需重建；不虚报配置生效或 RTO |

未决事项及日期见[评审记录](../evidence/Recovery-Security-Review-2026-10-24.md#未决事项与实施门禁)。生产根指纹、实际应用授权/健康与数据兼容、M1 故障实测、M2 注册/证书撤销和 M3 断电证据未交付前，不得据本文开放对应生产能力。设计变更须同步本页、Story 证据映射及 M1 测试；不原地改写已签名 manifest。
