---
schema_version: 1
id: ota-release-schema-review-20261024
type: evidence
title: 发布清单 Schema v1.0 评审记录（2026-10-24）
summary: 对照 Story 验收标准评审 manifest v1.0 的字段规则、校验器、合法/非法样例和演进策略，记录结论、决策与遗留事项。
status: active
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, release, schema, review]
updated_at: 2026-10-24
order: 37
area: ota
---

# 发布清单 Schema v1.0 评审记录（2026-10-24）

## 基本信息

| 项目 | 内容 |
| --- | --- |
| 评审对象 | [manifest.json v1.0 契约](../technical/Release-Manifest-Schema-v1.md)、[JSON Schema](../../verification/release-schema-2026-10-24/manifest.schema.json)、[校验器](../../verification/release-schema-2026-10-24/validate_manifest.py)、合法/非法样例 |
| 评审日期 | 2026-10-24 |
| 评审方式 | 对照 [Story 验收标准](../stories/Story-Release-Manifest-Schema.md) 逐项核查；运行 `./run-validation.sh` 复核 3 个合法样例、32 个非法样例、超大 manifest 拒绝和 schema 自检 |
| 评审执行 | Agent Engineer（本对话 Codex，作者自查） |
| Owner / 最终验收 | Seeker32；M0 全量验收与里程碑目标仍由[M0 证据评审与基线冻结](../stories/Story-Baseline-Review.md)判定 |
| 验证证据 | [发布清单 Schema 验证记录（2026-10-24）](Release-Manifest-Schema-2026-10-24.md)、[完整输出](../../verification/release-schema-2026-10-24/output/validation-2026-10-24.txt) |
| 结论 | **技术评审通过（有条件）**；无阻塞项；条件项均为已分配 owner 和门禁的后续工作 |

本次评审是 Story 级技术评审，不是 M0 证据评审。评审通过不代表 M0 的 `ota-m0-release-contract` 目标自动完成，也不代表真实设备或 M1 执行器已验证。

## 验收标准逐项核查

| # | 验收项 | 证据 | 结论 |
| --- | --- | --- | --- |
| 1 | schema v1 至少包含 schemaVersion、releaseId、appId、releaseType，OS/架构与最低 Agent/Docker/Compose，镜像 digest，配置/文件哈希与大小，启动规格，配置生效策略，健康检查与观察窗口，回滚策略，签名信息 | [字段规则](../technical/Release-Manifest-Schema-v1.md#顶层字段)、[schema](../../verification/release-schema-2026-10-24/manifest.schema.json)、三类合法样例 | 通过：全部字段存在且被样例覆盖；单容器覆盖启动规格，Compose/config 覆盖文件哈希/大小 |
| 2 | 明确必填/可选、类型、枚举、默认值、未知字段处理，以及版本演进和向后兼容规则 | [字段表](../technical/Release-Manifest-Schema-v1.md#顶层字段)、[默认值](../technical/Release-Manifest-Schema-v1.md#未知字段默认值与版本演进)、[版本演进](../technical/Release-Manifest-Schema-v1.md#未知字段默认值与版本演进) | 通过：必填/可选/枚举/默认值有表；未知字段全局拒绝；major/minor 规则和旧设备拒绝更高 minor 的语义明确 |
| 3 | 镜像按 digest 固定、配置文件按哈希和大小校验、密钥只允许受控引用且禁止内联；给出违规示例 | [镜像/制品规则](../technical/Release-Manifest-Schema-v1.md#镜像制品与哈希规则)、[密钥规则](../technical/Release-Manifest-Schema-v1.md#密钥与内联禁止)、非法样例 #2/#3/#4/#6/#9 | 通过：三类违规均有样例且被拒绝，错误含路径和原因 |
| 4 | appId 与 Compose project name 映射、资源归属字段/约束、存量接管和服务增删所需清单信息 | [资源归属](../technical/Release-Manifest-Schema-v1.md#资源归属与映射)、[接管与增删](../technical/Release-Manifest-Schema-v1.md#存量接管与服务增删)、Compose 合法样例、#8 | 通过：固定映射和三个归属 label 由 schema+语义强制；`takeover.existingServices` 与目标 `compose.services` 可计算增删；`sharedResources` 保护共享资源 |
| 5 | 提供 JSON Schema 和一条机器可执行校验命令；合法/非法样例返回字段路径和原因 | [schema](../../verification/release-schema-2026-10-24/manifest.schema.json)、[命令](../technical/Release-Manifest-Schema-v1.md#文件布局与命令)、[输出](../../verification/release-schema-2026-10-24/output/validation-2026-10-24.txt) | 通过：`./run-validation.sh` 与单文件命令可用；非法输出均为 `$...: reason [rule]`；退出码 1 |
| 6 | 非法样例至少覆盖缺失必填、镜像未按 digest 固定、哈希或大小不符、未知字段、内联密钥，且均被拒绝 | [非法样例表](Release-Manifest-Schema-2026-10-24.md#非法样例与拒绝输出) | 通过：32 类非法样例全部拒绝，其中 #1/#2/#3/#4/#5/#6 对应最低要求，另补充版本、映射、密钥引用、配置根/权限、重复服务、时间戳、上限和跨字段一致性 |
| 7 | schema 与规则完成评审，评审记录和样例链接到 M0 证据索引 | 本记录；[M0 证据索引](M0-Evidence-Index.md) | 通过：本记录、技术文档、schema、样例和验证输出已登记到证据索引；M0 目标状态保持未完成 |

## 评审决策

| ID | 决策 | 理由 |
| --- | --- | --- |
| D1 | `schemaVersion` 使用 `major.minor` 字符串，v1.0 只接受 `1.0` | 允许未来向后兼容的 minor 扩展；旧设备在字段校验前拒绝更高 minor，避免把新字段误报为未知字段 |
| D2 | 在受支持版本内未知字段一律拒绝 | 与兼容性验证结论一致：不能依赖 Docker/Compose 的未知字段错误文本；字段白名单是 OTA 预检查的一部分 |
| D3 | 镜像用 `repository` + `digest` 分离表达，禁止 tag | 便于机器判断 digest 固定；tag 只允许在构建/发布系统内部使用，不进入 manifest |
| D4 | 签名对象为删除 `signature.signature` 后的 JCS 规范化字节，禁止浮点，键按 UTF-16 code unit 排序 | 保护算法、keyId、signedAt；整数单位避免浮点差异；UTF-16 排序符合 RFC 8785 |
| D5 | 配置目标固定在 `/etc/dockroll/apps/<appId>/`，拒绝 world-writable | 限制受管文件边界，防止通过配置发布写系统路径或扩大权限 |
| D6 | Compose project name 必须等于 `appId`，接管时现有项目名也必须一致 | 保证回滚、orphan 清理和诊断可按单一映射过滤；不一致的存量栈需单独授权改名 |
| D7 | `compose.services[]` 是目标完整集合，`takeover.existingServices[]` 是接管前集合；增删由差集推导 | 无需维护容易失真的增量列表；回滚按目标 manifest 恢复完整集合 |
| D8 | 本 Story 只做信封和签名流程验证，生产信任根留给安全设计 | 避免在 schema Story 中擅自冻结公钥分发、轮换和重放策略；职责与 M0 安全目标分离 |
| D9 | 2026-10-24 复审整改按 v1.0 冻结前修正处理，不升级 `schemaVersion` | 目前尚无 M1/设备消费方或外部 v1.0 清单；若 v1.0 已对外发布，按版本演进规则这些收窄属于 breaking change，必须升 major/minor |
| D10 | 字段名统一为 camelCase，枚举值保持不变 | 字段命名风格统一；枚举值是协议值，单独演进，避免重命名扩散到执行语义 |

## 2026-10-24 复审整改

用户对 v1.0 提出的 7 组问题已逐项核实并整改；其中第 1 条的原始描述与当时 schema 有一处偏差（`sharedResources.name` 当时并未设置该 pattern，pattern 实际位于 `takeover.preserveSharedResources`），但“`bind_path` 没有真实路径字段、接管引用无法表达路径、样例未覆盖”成立。

| # | 反馈 | 核实结论 | 整改 | 验证 |
| --- | --- | --- | --- | --- |
| 1 | `sharedResources` 的 `bind_path` 无法表达路径 | 部分成立：`name` 当时只限制长度，但无 `path` 字段，且 `preserveSharedResources` 的 pattern 不允许 `/`；样例只用 volume | 明确 `name` 为逻辑名（接管引用），`bind_path` 新增必填 `path`；volume/network 禁止 `path`；校验绝对路径、规范化和 `..`；单容器合法样例加入 `bind_path` | [共享资源声明](../technical/Release-Manifest-Schema-v1.md#共享资源声明)、#14 |
| 2 | `secrets[provider=file].ref` 只查 `/` 前缀 | 成立：`/etc/passwd`、`/run/anything` 都能通过 | `file` 引用必须位于 `/run/dockroll-secrets/`；schema pattern + 语义检查；合法样例改用受管前缀 | #13；[密钥规则](../technical/Release-Manifest-Schema-v1.md#密钥与内联禁止) |
| 3 | 无 `maxItems`、无 manifest 大小上限、验签前可被大输入消耗 | 成立 | 所有主要数组/对象增加上限；校验器在 JSON 解析前拒绝超过 1 MiB 的文件；超限测试自动生成并断言拒绝 | #23、`manifest.too-large` 输出；[上限表](../technical/Release-Manifest-Schema-v1.md#单容器载荷) |
| 4 | 时间戳只靠正则，`createdAt`/`signedAt` 无日历和顺序校验 | 成立 | 增加 UTC 日历解析和 `signedAt >= createdAt` 语义检查 | #15、#16；[时间戳语义](../technical/Release-Manifest-Schema-v1.md#时间戳语义) |
| 5 | 跨字段一致性缺失 | 成立 | env 名称唯一；`on-failure` 强制 `maxRetries`；`host`/`none` 禁止 ports/network.name；`image.platform` 与 `compatibility.arch` 交叉校验；`timeout < interval`；明确 `check.port` 为容器端口，`rollback.deadline` 不含观察窗口 | #17～#21；[单容器载荷](../technical/Release-Manifest-Schema-v1.md#单容器载荷)、[健康检查](../technical/Release-Manifest-Schema-v1.md#健康检查与观察窗口) |
| 6 | label 键无格式/上限；JCS 排序与 Python code point 差异 | 成立 | label 键限制为 ASCII pattern、最多 16 个；规范化器改为按 UTF-16 code unit 排序键 | #22；[签名](../technical/Release-Manifest-Schema-v1.md#签名) |
| 7 | bind mount 源路径无边界，可挂载 Docker socket、`/etc`、`/var/run` | 成立 | 固定 allowlist：`/etc/dockroll/apps/<appId>/`（只读）、`/var/lib/dockroll/apps/<appId>/`、`/srv/<appId>/`、`/opt/<appId>/`；拒绝 Docker socket、`/etc`、`/var/run`、`/proc`、`/sys`、`/dev` 等；M1 需 `realpath` 后再校验，Compose 文件套用同一策略 | #24～#27；[bind mount 安全边界](../technical/Release-Manifest-Schema-v1.md#bind-mount-安全边界) |

复审后结论保持 **技术评审通过（有条件）**；以上整改不改变 M0 里程碑目标状态，仍由 M0 证据评审汇总判定。

## 2026-10-24 第二轮复审整改

第二轮反馈的 8 项问题已逐项处理：

| # | 反馈 | 核实结论 | 整改 | 验证 |
| --- | --- | --- | --- | --- |
| R1 | 任一 schema 错误跳过全部语义检查，一次只暴露一类错 | 成立 | 移除 `if not schema_errors` 短路；语义检查始终运行，单条 `semantic.internal-error` 兜底，避免异常中断整个结果 | #28；`aggregate-errors` 同时输出 `health` 缺失和 `sha256 mismatch` |
| R2 | `hostIp` pattern 接受 `:::::`、`1.2.3` 等垃圾串 | 成立 | 保留 schema pattern，校验器增加 `ipaddress.ip_address` 语义校验；`hostIp` 改为必填，删除隐式默认值 | #29 |
| R3 | `expectedStatus` 只支持单值 | 成立 | 支持 100～599 整数或 `2xx`/`3xx`/`4xx`/`5xx` 类；合法样例使用 `2xx` | #30 |
| R4 | `sharedResources` 同名不同 kind 可共存，按 name 引用有歧义 | 成立（schema 无法表达跨项唯一，原语义层已拒绝但 schema 未体现） | `name` 明确为跨 kind 全局唯一；语义层去重并加说明 | #31 |
| R5 | `targetPath` 之间的前缀冲突不查 | 成立 | 任意两个 target 不能互为文件前缀（文件不能同时是目录） | #32 |
| R6 | `networkName` 被 volume source 复用，命名误导 | 成立 | 新增 `$defs.volumeName`，volume source 使用该定义；`networkName` 只用于 network.name | schema 自检；合法样例 |
| R7 | schema `default` 只是注释，跨实现默认值可能分叉 | 成立 | 删除全部 `default` 注解；`hostIp`、`stopGracePeriodSeconds`、`compose.services[].required` 改为显式必填；空数组/缺省块语义写入文档 | schema 无 `default`；合法样例、#29 |
| R8 | `requirements.txt` 依赖偏旧 | 成立 | 升级并在 venv 实测 `jsonschema==4.26.0`、`cryptography==50.0.2` | 完整回归通过；输出记录 jsonschema 4.26.0 / cryptography 50.0.2 |

第二轮后结论仍为 **技术评审通过（有条件）**，遗留事项和 M0 目标状态不变。

## 遗留事项与门禁

| ID | 事项 | Owner | 门禁/期限 | 对本次结论的影响 |
| --- | --- | --- | --- | --- |
| O1 | 生产签名信任根、公钥预置/轮换/过期、重放防护 | 安全/平台 owner（Seeker32 暂代） | M0 安全设计评审；M1 签名校验实现前 | 非阻塞：本 Story 只要求签名信息与规范化；样例密钥明确为非信任根 |
| O2 | Compose 文件字段子集、`compose config` 解析、manifest 服务集合与 Compose 文件一致性 | Platform Engineer | Story 4 / M1 预检查 | 非阻塞：本 Story 冻结 manifest 契约；Compose 语义属于下一个 Story |
| O3 | schema、校验器和样例复制到 DockRoll 仓库并固定依赖/SHA-256 | Agent Engineer | M1 开始前 | 非阻塞：当前证据目录为冻结副本，M1 需 vendoring |
| O4 | registry 按 digest 拉取与校验失败分类 | Agent Engineer | M1 下载/校验实现 | 非阻塞：本 Story 校验器明确不拉取镜像 |
| O5 | 真实设备配置落盘、reload/重建、回滚执行 | Platform Engineer | M1/M3 | 非阻塞：本 Story 是契约与拒绝规则，不是执行验证 |
| O6 | 样例签名密钥为 test fixture，不可用于生产 | Seeker32 | 持续 | 已在文档、样例 keyId 和验证输出中标注 |

## 结论

- 7 项验收标准均有可复核证据；32 个非法样例和超大 manifest 全部按预期拒绝并返回字段路径。
- 本记录将 Story 状态更新为 `done`，完成日期 2026-10-24；该状态表示 Story 交付物完成并通过 Story 级技术评审。
- 遗留事项 O1～O5 均已分配 owner 和门禁，不影响 manifest v1.0 作为 M0 发布契约；其中 O1、O2 分别由安全设计 Story 和 Story 4 承接。
- M0 的 `ota-m0-release-contract` 目标仍保持 `done: false`，等待 [M0 证据评审](../stories/Story-Baseline-Review.md) 汇总判定；本记录不能替代 M0 评审。
