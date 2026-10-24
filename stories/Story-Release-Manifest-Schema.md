---
schema_version: 1
id: ota-m0-release-schema
type: story
title: 发布清单 schema v1 与校验
summary: 定义带版本的发布清单 schema、字段规则和机器可执行校验，使不合规发布在激活前被拒绝。
status: done
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, release, schema]
updated_at: 2026-10-24
order: 3
sprint_id: sprint-2026-10-19
story_type: technical
priority: critical
points: 5
assignee: Seeker32
---

# 发布清单 schema v1 与校验

## 描述

作为发布工程师，我希望有一个带版本、可机器校验的发布清单 schema，以便设备端在激活前拒绝不合规发布，并让管理服务、构建流水线和 Agent 共享同一契约。

## 交付物

- `manifest.json` schema v1.0 和字段规则文档。
- JSON Schema 校验器/命令，以及合法与非法样例。
- schema 兼容与演进规则。

## 验收标准

- [x] schema v1 至少包含：schemaVersion、releaseId、appId、releaseType（single_container/compose/config）、兼容性条件（OS/架构、最低 Agent/Docker/Compose）、镜像 digest、配置/文件哈希与大小、启动规格、配置生效策略、健康检查与观察窗口、回滚策略和签名信息。证据：[字段规则](../technical/Release-Manifest-Schema-v1.md#顶层字段)与 [manifest.schema.json](../../verification/release-schema-2026-10-24/manifest.schema.json)。
- [x] 明确必填/可选字段、类型、枚举、默认值、未知字段处理策略，以及 schema 版本演进和向后兼容规则。证据：[字段表与默认值](../technical/Release-Manifest-Schema-v1.md#未知字段默认值与版本演进)、[版本演进规则](../technical/Release-Manifest-Schema-v1.md#未知字段默认值与版本演进)。
- [x] 规定镜像必须按 digest 固定、配置文件按哈希和大小校验、密钥只允许受控引用且禁止内联；给出违规示例。证据：[镜像/制品规则](../technical/Release-Manifest-Schema-v1.md#镜像制品与哈希规则)、[密钥规则](../technical/Release-Manifest-Schema-v1.md#密钥与内联禁止)、[非法样例与拒绝输出](../evidence/Release-Manifest-Schema-2026-10-24.md#非法样例与拒绝输出)。
- [x] 规定 appId 与 Compose project name 的映射、资源归属字段或约束，以及存量接管和服务增删需要的清单信息。证据：[资源归属](../technical/Release-Manifest-Schema-v1.md#资源归属与映射)、[存量接管与服务增删](../technical/Release-Manifest-Schema-v1.md#存量接管与服务增删)、Compose 合法样例与 `takeover` 字段。
- [x] 提供 JSON Schema 和一条机器可执行校验命令；合法样例通过，非法样例返回包含字段路径和原因的错误。证据：[校验命令](../technical/Release-Manifest-Schema-v1.md#文件布局与命令)、[完整校验输出](../../verification/release-schema-2026-10-24/output/validation-2026-10-24.txt)。
- [x] 非法样例至少覆盖：缺失必填字段、镜像未按 digest 固定、哈希或大小不符、未知字段、内联密钥；均被拒绝。证据：32 类非法样例全部拒绝，见[验证记录](../evidence/Release-Manifest-Schema-2026-10-24.md#非法样例与拒绝输出)。
- [x] schema 与规则完成评审，评审记录和样例链接到 M0 证据索引。证据：[发布清单 Schema v1.0 评审记录](../evidence/Release-Manifest-Schema-Review-2026-10-24.md)、[M0 证据索引](../evidence/M0-Evidence-Index.md)。

## 说明

- schema 只描述发布目标和执行契约，不包含业务数据迁移或数据库变更承诺。
- 字段名使用稳定的英文标识；错误信息需包含字段路径和原因，便于日志定位。
- 与[三类参考发布包](Story-Release-Packages.md)共用同一套合法/非法样例，避免 schema 与样例脱节。

## 交付物与证据

| 交付物 | 位置 |
| --- | --- |
| 发布清单 v1.0 规则文档（字段、默认值、演进、边界） | [发布清单 Schema v1.0 与校验规则](../technical/Release-Manifest-Schema-v1.md) |
| JSON Schema Draft 2020-12 | [manifest.schema.json](../../verification/release-schema-2026-10-24/manifest.schema.json) |
| 结构 + 语义校验器 | [validate_manifest.py](../../verification/release-schema-2026-10-24/validate_manifest.py) |
| 一键校验命令（自检 schema、合法/非法断言） | [run-validation.sh](../../verification/release-schema-2026-10-24/run-validation.sh) |
| 合法样例（单容器、Compose、配置） | [samples/valid](../../verification/release-schema-2026-10-24/samples/valid/) |
| 非法样例（32 类） | [samples/invalid](../../verification/release-schema-2026-10-24/samples/invalid/) |
| 验证记录与完整输出 | [验证记录（2026-10-24）](../evidence/Release-Manifest-Schema-2026-10-24.md)、[validation-2026-10-24.txt](../../verification/release-schema-2026-10-24/output/validation-2026-10-24.txt) |
| 评审记录 | [评审记录（2026-10-24）](../evidence/Release-Manifest-Schema-Review-2026-10-24.md) |

## 本轮交付结果

| 项目 | 结果 |
| --- | --- |
| schema 版本 | v1.0，`schemaVersion="1.0"`；major/minor 演进规则已冻结 |
| 合法样例 | 3/3 通过（单容器、Compose、配置），含 schema、语义和 Ed25519 签名流程验证 |
| 非法样例 | 32/32 拒绝，且支持同一文件聚合 schema/语义错误，退出码均为 1，输出均含 `$.` 字段路径和原因；另有 >1 MiB manifest 在解析前被拒绝 |
| 关键拒绝规则 | 缺失必填、镜像 tag、哈希/大小不符、未知字段、内联密钥、版本不支持、project name 不一致、secretRef 未声明或不在受管前缀、配置目标越界、权限过宽、服务重名、bind_path 相对路径、bind mount 越界/可写配置/Docker socket、非法时间戳、env 重名、host 网络带 ports、on-failure 无重试上限、platform/arch 不一致、timeout ≥ interval、label 键非法、数组超限、非法 hostIp、expectedStatus 非法、shared resource 同名、targetPath 前缀冲突；一次校验可同时返回 schema 与语义错误 |
| 资源归属与接管 | `appId == composeProjectName`；三个 `io.dockroll.*` label 强制；`takeover.existingServices` + 目标 `compose.services` 支持服务增删；`sharedResources` 保护共享资源，`bind_path` 用逻辑名 + 显式 `path` |
| 签名 | 删除 `signature.signature` 后按 RFC 8785 子集规范化并签名，键按 UTF-16 code unit 排序；测试密钥仅用于回归，不是信任根 |

## 结项记录

- 完成日期：2026-10-24；实际负责人：Seeker32；执行与记录：本对话中的 Codex。
- 结论：本 Story 的 7 项验收标准均有可复核证据，通过 Story 级技术评审；状态置为 `done`。
- 2026-10-24 复审整改：按用户对 v1.0 的 6 组评审意见完成共享资源路径、密钥前缀、数组/大小上限、时间戳语义、跨字段一致性和 label/JCS 排序修复；记录见[评审记录](../evidence/Release-Manifest-Schema-Review-2026-10-24.md#2026-10-24-复审整改)。
- 完成边界：冻结的是 manifest v1.0 契约、校验器和样例，不实现 M1 的镜像拉取、Docker/Compose 执行器、配置落盘/reload、回滚执行或生产签名信任根。生产信任根、Compose 文件字段子集和 M1 vendoring 分别由安全设计 Story、[Story 4](Story-Release-Packages.md) 和 M1 承接，见[评审记录](../evidence/Release-Manifest-Schema-Review-2026-10-24.md#遗留事项与门禁)。
- M0 的 `ota-m0-release-contract` 目标保持 `done: false`，由[M0 证据评审](Story-Baseline-Review.md)统一判定；本 Story 完成不自动完成 M0。
