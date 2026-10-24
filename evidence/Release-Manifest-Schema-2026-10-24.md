---
schema_version: 1
id: ota-release-manifest-schema-20261024
type: evidence
title: 发布清单 Schema 验证记录（2026-10-24）
summary: 记录 manifest v1.0 的 JSON Schema 自检、3 个合法样例与 12 个非法样例的字段路径级校验结果、签名样例和文件哈希。
status: active
lang: zh-CN
owners: [Seeker32]
tags: [ota, m0, release, schema, evidence]
updated_at: 2026-10-24
order: 36
area: ota
---

# 发布清单 Schema 验证记录（2026-10-24）

## 范围与执行方式

- 执行时间：2026-10-24 12:47:29（Asia/Shanghai），运行脚本 `run-validation.sh`。
- 执行方：本对话中的 Codex；交付责任人和案例确认人为 Seeker32。
- 校验对象：[manifest.schema.json](../../verification/release-schema-2026-10-24/manifest.schema.json)（JSON Schema Draft 2020-12）、[validate_manifest.py](../../verification/release-schema-2026-10-24/validate_manifest.py)（结构 + 语义规则）、3 个合法样例和 12 个非法样例。
- 执行方式：`python3 validate_manifest.py`；合法样例额外用 test fixture 公钥验证 Ed25519 签名；非法样例断言退出码为 1、输出包含 `$.` 字段路径和指定原因。
- 环境：Python 3.12.3、jsonschema 4.10.3、cryptography 41.0.7；WSL2 Ubuntu 24.04.4 LTS amd64。
- wiki HEAD：`b1849055ecd0e1435d244568fde66e1a0b1493a8`；该提交之后新增本证据目录及相关文档。
- 完整输出：[validation-2026-10-24.txt](../../verification/release-schema-2026-10-24/output/validation-2026-10-24.txt)；一键复现：[run-validation.sh](../../verification/release-schema-2026-10-24/run-validation.sh)。

```bash
cd verification/release-schema-2026-10-24
./run-validation.sh
# 结果：RESULT: PASS (3 valid fixtures accepted, 12 invalid fixtures rejected)
```

## 环境与依赖

| 项目 | 实际值 |
| --- | --- |
| OS / 内核 | Ubuntu 24.04.4 LTS（WSL2），`6.6.114.1-microsoft-standard-WSL2`，x86_64 |
| Python | 3.12.3 |
| jsonschema | 4.10.3（Draft 2020-12） |
| cryptography | 41.0.7（仅用于可选签名验证） |
| 执行时间 | 2026-10-24 12:47:29 +08:00 |
| 网络/镜像 | 未拉取镜像、未启动容器；只读取本地制品文件；合法样例 digest 是固定测试值，不对应可拉取镜像 |

## 结果总览

| 检查 | 结果 |
| --- | --- |
| JSON Schema 自身合法性（`Draft202012Validator.check_schema`） | 通过 |
| 合法样例：单容器 / Compose / 配置 | 3/3 通过（schema + 语义 + 签名） |
| 非法样例：12 类 | 12/12 拒绝，全部包含字段路径和原因 |
| 非法样例退出码 | 全部为 1 |
| 非法样例输出字段路径 | 全部包含 `$.` |
| 签名验证（仅合法样例，test key） | 3/3 通过 |

## 合法样例

三个样例覆盖 `single_container`、`compose`、`config` 三种 `release_type`，全部包含兼容性条件、资源归属标签、健康检查/观察窗口、回滚策略和签名信息。

| 类型 | Manifest | release_id / app_id | canonical digest | 关键覆盖 |
| --- | --- | --- | --- | --- |
| 单容器 | [manifest.json](../../verification/release-schema-2026-10-24/samples/valid/single-container/manifest.json) | `rel-20261024-single-001` / `demo-single` | `sha256:837b9f91…f2a38` | 镜像 digest、command/env、端口、bind mount、network、restart policy、资源限制、secret_ref、健康检查、回滚 |
| Compose | [manifest.json](../../verification/release-schema-2026-10-24/samples/valid/compose/manifest.json) / [compose.yaml](../../verification/release-schema-2026-10-24/samples/valid/compose/compose.yaml) | `rel-20261024-compose-002` / `demo-compose` | `sha256:f04c498c…d80d94f` | 2 服务、adopt_existing 接管、服务新增、共享卷保护、Compose 文件哈希/大小、reload、服务级健康检查 |
| 配置 | [manifest.json](../../verification/release-schema-2026-10-24/samples/valid/config/manifest.json) / [app.conf](../../verification/release-schema-2026-10-24/samples/valid/config/payload/app.conf) | `rel-20261024-config-003` / `demo-config` | `sha256:ff94a28e…95adf` | 文件哈希/大小、受管目标路径、0640 权限、uid/gid、reload 命令、command 健康检查 |

合法样例的签名使用 `test-fixture-ed25519-2026` 测试密钥，公钥见 [test-ed25519-public.pem](../../verification/release-schema-2026-10-24/samples/keys/test-ed25519-public.pem)，PEM SHA-256 为 `4ff05b6da7314a077250840362fdfff603104fa3609bcc43e1832c80b18eac98`。该密钥**不是生产信任根**，仅用于回归规范化+签名流程；生产信任根由安全设计 Story 负责。

## 非法样例与拒绝输出

| # | 目录 | 注入的缺陷 | 实际拒绝输出（字段路径 + 原因 + 规则） |
| --- | --- | --- | --- |
| 1 | [missing-required-field](../../verification/release-schema-2026-10-24/samples/invalid/missing-required-field/manifest.json) | 删除必填 `health` | `$.health: missing required field 'health' [schema.required]` |
| 2 | [image-tag-not-digest](../../verification/release-schema-2026-10-24/samples/invalid/image-tag-not-digest/manifest.json) | 镜像用 `:latest` 而非 digest | `$.container.image.repository: image repository must not contain a tag; pin the image with digest [image.tag-forbidden]`；另有 pattern 错误 |
| 3 | [artifact-hash-mismatch](../../verification/release-schema-2026-10-24/samples/invalid/artifact-hash-mismatch/manifest.json) | 配置文件声明哈希与内容不符 | `$.config.files[0].source.sha256: sha256 mismatch: declared 0000…, actual 6ba48a… [artifact.hash-mismatch]` |
| 4 | [artifact-size-mismatch](../../verification/release-schema-2026-10-24/samples/invalid/artifact-size-mismatch/manifest.json) | 配置大小多报 1 字节 | `$.config.files[0].source.size_bytes: size mismatch: declared 97, actual 96 [artifact.size-mismatch]` |
| 5 | [unknown-field](../../verification/release-schema-2026-10-24/samples/invalid/unknown-field/manifest.json) | 顶层加入 `unexpected_release_note` | `$.unexpected_release_note: unknown field 'unexpected_release_note' is not allowed [schema.additionalProperties]` |
| 6 | [inline-secret](../../verification/release-schema-2026-10-24/samples/invalid/inline-secret/manifest.json) | 在 secret 引用中内联 `value` | `$.secrets[0].value: inline secret value is forbidden; declare a controlled ref instead [secret.inline]`；另有 additionalProperties 错误 |
| 7 | [unsupported-schema-version](../../verification/release-schema-2026-10-24/samples/invalid/unsupported-schema-version/manifest.json) | `schema_version=1.1` | `$.schema_version: unsupported schema_version '1.1'; supported 1.0 … [schema-version.unsupported]` |
| 8 | [project-name-mismatch](../../verification/release-schema-2026-10-24/samples/invalid/project-name-mismatch/manifest.json) | project name 与 `app_id` 不同 | `$.ownership.compose_project_name: compose project name must equal app_id 'demo-compose' … [identity.project-name-mismatch]` |
| 9 | [secret-ref-unknown](../../verification/release-schema-2026-10-24/samples/invalid/secret-ref-unknown/manifest.json) | `secret_ref` 未在 `secrets[]` 声明 | `$.container.env[1].secret_ref: secret_ref 'DB_TOKEN' is not declared in secrets[] [secret.ref-unknown]` |
| 10 | [config-target-outside-root](../../verification/release-schema-2026-10-24/samples/invalid/config-target-outside-root/manifest.json) | 配置目标逃出受管根目录 | `$.config.files[0].target_path: target_path must be a file under the managed app root '/etc/dockroll/apps/demo-config/' [config.target-outside-root]` |
| 11 | [config-mode-world-writable](../../verification/release-schema-2026-10-24/samples/invalid/config-mode-world-writable/manifest.json) | 配置权限 `0777` | `$.config.files[0].mode: mode 0777 is world-writable; use 0640/0644 or stricter [config.mode-insecure]` |
| 12 | [compose-duplicate-service](../../verification/release-schema-2026-10-24/samples/invalid/compose-duplicate-service/manifest.json) | Compose 服务名重复 | `$.compose.services[2].name: duplicate compose service name 'api' [compose.service-duplicate]` |

上述 4 个 schema 层错误（#1、#5 以及 #2/#6 的附加错误）由 Draft 2020-12 的 `required`/`additionalProperties`/`pattern` 产生；其余由语义校验器产生。所有错误都经过路径格式化，嵌套数组下标和带点号的 label 键也能准确定位。

## 覆盖的规则

| 验收要求 | 实现位置 | 证据 |
| --- | --- | --- |
| schema 版本、发布标识、app_id、发布类型 | schema 顶层 | 3 个合法样例；#7 版本拒绝 |
| OS/架构、最低 Agent/Docker/Compose | `compatibility` + 语义下限检查 | 合法样例；语义规则 `compatibility.compose-floor` |
| 镜像按 digest 固定 | `image.repository` pattern + `image.digest` + 预扫描 | 合法样例；#2 拒绝 |
| 文件哈希与大小 | `artifact` + 文件系统重算 | 合法 Compose/配置样例；#3、#4 拒绝 |
| 启动规格（命令、网络、挂载、资源、重启） | `container` | 单容器样例 |
| 配置生效策略 | `apply_policy` + if/then | 单容器 restart、Compose/config reload |
| 健康检查与观察窗口 | `health` | 3 个合法样例 |
| 回滚策略 | `rollback` | 3 个合法样例 |
| 签名信息与规范化 | `signature` + Ed25519 测试验证 | 3 个合法样例 |
| 未知字段拒绝 | 全局 `additionalProperties: false` | #5 拒绝 |
| 密钥只允许引用 | `secret_entry` 禁止 value；`env` 仅 `secret_ref` | #6、#9 拒绝 |
| app_id/project name 映射与资源标签 | `ownership` + 语义检查 | #8 拒绝；合法样例标签齐全 |
| 存量接管与服务增删信息 | `takeover` + `compose.services` + `shared_resources` | Compose 样例（接管 api、新增 worker、保护共享卷） |
| 配置目标/权限/属主 | `config_file` + 受管根规则 | 配置样例；#10、#11 拒绝 |

## 文件哈希

| 文件 | SHA-256 |
| --- | --- |
| `manifest.schema.json` | `e7d57db4d530bb85b648f8925084b9d420ae5130f4f86a3bafe5420e8c8cdc90` |
| `validate_manifest.py` | `798579b71555cbef1f47a55571b433daf1a98ea74310cd1f78a444db8eb2ad46` |
| `run-validation.sh` | `8dfe6c8fc2e04e36e0023a7c690b68563a258503b0a5b7245057d05b02cf9971` |
| `requirements.txt` | `2fa55f308f237592da39a8f3a6e00755d9cb610698508534f0a8b1c44b5a2994` |
| `samples/valid/single-container/manifest.json` | `8d5274f6ff36b210fba69c4f19aab69463287c058ff46e626a3daad33a4816d8` |
| `samples/valid/compose/manifest.json` | `c4f47d87210d1cdf159fd4c4a5eb1be52596b9d6983788e47d9c51acfc0e7558` |
| `samples/valid/config/manifest.json` | `5bb2090e5b0cbef222c2560611630a85c78ac03e8a48235aa3f6074367afde0a` |
| `samples/keys/test-ed25519-public.pem` | `4ff05b6da7314a077250840362fdfff603104fa3609bcc43e1832c80b18eac98` |

每次运行都会在输出文件的 `## Fixture hashes` 段重新列出全部样例哈希；以该输出为准。

## 边界与未覆盖项

- 未拉取真实镜像、未访问 registry，因此“digest 固定”只证明 manifest 表达和结构规则；镜像内容与 registry digest 的一致性由 M1 下载校验。
- 未在真实设备上执行配置落盘、reload 或回滚；本 Story 只冻结契约和拒绝规则。
- 生产签名信任根、公钥分发/轮换/过期、重放防护未实现；`--trusted-key` 使用测试公钥，仅用于验证规范化与签名流程。
- Compose 文件字段子集、`compose config` 解析、manifest 服务集合与 Compose 文件的一致性检查留给[Story 4](../stories/Story-Release-Packages.md)和 M1 预检查。
- schema/校验器当前位于 wiki 证据目录；M1 需要复制到 DockRoll 代码仓库并固定依赖版本和 SHA-256。

## 关联文档

- [发布清单 Schema v1.0 与校验规则](../technical/Release-Manifest-Schema-v1.md)
- [发布清单 Schema v1.0 评审记录](Release-Manifest-Schema-Review-2026-10-24.md)
- [Story：发布清单 schema v1 与校验](../stories/Story-Release-Manifest-Schema.md)
- [M0 证据索引](M0-Evidence-Index.md)
