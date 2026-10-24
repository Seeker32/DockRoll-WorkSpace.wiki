---
schema_version: 1
id: ota-release-manifest-schema-20261024
type: evidence
title: 发布清单 Schema 验证记录（2026-10-24）
summary: 记录 manifest v1.0 的 JSON Schema 自检、3 个合法样例与 32 个非法样例的字段路径级校验结果、签名样例和文件哈希。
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

- 执行时间：2026-10-24 20:29:09（Asia/Shanghai），运行脚本 `run-validation.sh`。
- 执行方：本对话中的 Codex；交付责任人和案例确认人为 Seeker32。
- 校验对象：[manifest.schema.json](../../verification/release-schema-2026-10-24/manifest.schema.json)（JSON Schema Draft 2020-12）、[validate_manifest.py](../../verification/release-schema-2026-10-24/validate_manifest.py)（结构 + 语义规则）、3 个合法样例和 32 个非法样例。
- 执行方式：`python3 validate_manifest.py`；合法样例额外用 test fixture 公钥验证 Ed25519 签名；非法样例断言退出码为 1、输出包含 `$.` 字段路径和指定原因。
- 环境：Python 3.12.3、jsonschema 4.26.0、cryptography 50.0.2；WSL2 Ubuntu 24.04.4 LTS amd64。
- workspace HEAD：`ea2fb18180e3e6cf82c108a6e48577f8c6f05c3a`；本轮 schema 加固（共享资源路径、bind mount 边界、密钥前缀、上限与语义规则）及字段名 camelCase 重命名发生在此提交之后（未提交）。
- 完整输出：[validation-2026-10-24.txt](../../verification/release-schema-2026-10-24/output/validation-2026-10-24.txt)；一键复现：[run-validation.sh](../../verification/release-schema-2026-10-24/run-validation.sh)。

```bash
cd verification/release-schema-2026-10-24
./run-validation.sh
# 结果：RESULT: PASS (3 valid fixtures accepted, 32 invalid fixtures rejected, oversized manifest rejected)
```

## 环境与依赖

| 项目 | 实际值 |
| --- | --- |
| OS / 内核 | Ubuntu 24.04.4 LTS（WSL2），`6.6.114.1-microsoft-standard-WSL2`，x86_64 |
| Python | 3.12.3 |
| jsonschema | 4.26.0（Draft 2020-12） |
| cryptography | 50.0.2（仅用于可选签名验证） |
| 执行时间 | 2026-10-24 20:29:09 +08:00 |
| 网络/镜像 | 未拉取镜像、未启动容器；只读取本地制品文件；合法样例 digest 是固定测试值，不对应可拉取镜像 |

## 结果总览

| 检查 | 结果 |
| --- | --- |
| JSON Schema 自身合法性（`Draft202012Validator.check_schema`） | 通过 |
| 合法样例：单容器 / Compose / 配置 | 3/3 通过（schema + 语义 + 签名） |
| 非法样例：32 类 | 32/32 拒绝，全部包含字段路径和原因 |
| schema + 语义聚合 | 同一文件同时输出 schema 和语义错误（`aggregate-errors`） |
| 超大 manifest（>1 MiB） | 拒绝：`manifest.too-large`（在 JSON 解析前检查） |
| 非法样例退出码 | 全部为 1 |
| 非法样例输出字段路径 | 全部包含 `$.` |
| 签名验证（仅合法样例，test key） | 3/3 通过 |

## 合法样例

三个样例覆盖 `single_container`、`compose`、`config` 三种 `releaseType`，全部包含兼容性条件、资源归属标签、健康检查/观察窗口、回滚策略和签名信息。

| 类型 | Manifest | releaseId / appId | canonical digest | 关键覆盖 |
| --- | --- | --- | --- | --- |
| 单容器 | [manifest.json](../../verification/release-schema-2026-10-24/samples/valid/single-container/manifest.json) | `rel-20261024-single-001` / `demo-single` | `sha256:d40004ba…c803b6af` | 镜像 digest、command/env、端口、bind mount、network、restart policy、资源限制、受管 secretRef、bind_path 共享资源、健康检查、回滚 |
| Compose | [manifest.json](../../verification/release-schema-2026-10-24/samples/valid/compose/manifest.json) / [compose.yaml](../../verification/release-schema-2026-10-24/samples/valid/compose/compose.yaml) | `rel-20261024-compose-002` / `demo-compose` | `sha256:dd9d3e8a…565b27` | 2 服务、adopt_existing 接管、服务新增、共享卷保护、Compose 文件哈希/大小、reload、服务级健康检查 |
| 配置 | [manifest.json](../../verification/release-schema-2026-10-24/samples/valid/config/manifest.json) / [app.conf](../../verification/release-schema-2026-10-24/samples/valid/config/payload/app.conf) | `rel-20261024-config-003` / `demo-config` | `sha256:8833f75c…bdda6f` | 文件哈希/大小、受管目标路径、0640 权限、uid/gid、reload 命令、command 健康检查 |

合法样例的签名使用 `test-fixture-ed25519-2026` 测试密钥，公钥见 [test-ed25519-public.pem](../../verification/release-schema-2026-10-24/samples/keys/test-ed25519-public.pem)，PEM SHA-256 为 `048c6c07950a33b271ff9e8a06cc69904e09640f5f7ce1286bc3b96714c3d4c6`。该密钥**不是生产信任根**，仅用于回归规范化+签名流程；生产信任根由安全设计 Story 负责。

## 非法样例与拒绝输出

| # | 目录 | 注入的缺陷 | 实际拒绝输出（字段路径 + 原因 + 规则） |
| --- | --- | --- | --- |
| 1 | [missing-required-field](../../verification/release-schema-2026-10-24/samples/invalid/missing-required-field/manifest.json) | 删除必填 `health` | `$.health: missing required field 'health' [schema.required]` |
| 2 | [image-tag-not-digest](../../verification/release-schema-2026-10-24/samples/invalid/image-tag-not-digest/manifest.json) | 镜像用 `:latest` 而非 digest | `$.container.image.repository: image repository must not contain a tag; pin the image with digest [image.tag-forbidden]`；另有 pattern 错误 |
| 3 | [artifact-hash-mismatch](../../verification/release-schema-2026-10-24/samples/invalid/artifact-hash-mismatch/manifest.json) | 配置文件声明哈希与内容不符 | `$.config.files[0].source.sha256: sha256 mismatch: declared 0000…, actual 6ba48a… [artifact.hash-mismatch]` |
| 4 | [artifact-size-mismatch](../../verification/release-schema-2026-10-24/samples/invalid/artifact-size-mismatch/manifest.json) | 配置大小多报 1 字节 | `$.config.files[0].source.sizeBytes: size mismatch: declared 97, actual 96 [artifact.size-mismatch]` |
| 5 | [unknown-field](../../verification/release-schema-2026-10-24/samples/invalid/unknown-field/manifest.json) | 顶层加入 `unexpected_release_note` | `$.unexpected_release_note: unknown field 'unexpected_release_note' is not allowed [schema.additionalProperties]` |
| 6 | [inline-secret](../../verification/release-schema-2026-10-24/samples/invalid/inline-secret/manifest.json) | 在 secret 引用中内联 `value` | `$.secrets[0].value: inline secret value is forbidden; declare a controlled ref instead [secret.inline]`；另有 additionalProperties 错误 |
| 7 | [unsupported-schema-version](../../verification/release-schema-2026-10-24/samples/invalid/unsupported-schema-version/manifest.json) | `schemaVersion=1.1` | `$.schemaVersion: unsupported schemaVersion '1.1'; supported 1.0 … [schema-version.unsupported]` |
| 8 | [project-name-mismatch](../../verification/release-schema-2026-10-24/samples/invalid/project-name-mismatch/manifest.json) | project name 与 `appId` 不同 | `$.ownership.composeProjectName: compose project name must equal appId 'demo-compose' … [identity.project-name-mismatch]` |
| 9 | [secret-ref-unknown](../../verification/release-schema-2026-10-24/samples/invalid/secret-ref-unknown/manifest.json) | `secretRef` 未在 `secrets[]` 声明 | `$.container.env[1].secretRef: secretRef 'DB_TOKEN' is not declared in secrets[] [secret.ref-unknown]` |
| 10 | [config-target-outside-root](../../verification/release-schema-2026-10-24/samples/invalid/config-target-outside-root/manifest.json) | 配置目标逃出受管根目录 | `$.config.files[0].targetPath: targetPath must be a file under the managed app root '/etc/dockroll/apps/demo-config/' [config.target-outside-root]` |
| 11 | [config-mode-world-writable](../../verification/release-schema-2026-10-24/samples/invalid/config-mode-world-writable/manifest.json) | 配置权限 `0777` | `$.config.files[0].mode: mode 0777 is world-writable; use 0640/0644 or stricter [config.mode-insecure]` |
| 12 | [compose-duplicate-service](../../verification/release-schema-2026-10-24/samples/invalid/compose-duplicate-service/manifest.json) | Compose 服务名重复 | `$.compose.services[2].name: duplicate compose service name 'api' [compose.service-duplicate]` |
| 13 | [secret-ref-unmanaged](../../verification/release-schema-2026-10-24/samples/invalid/secret-ref-unmanaged/manifest.json) | `file` 密钥引用指向 `/etc/passwd` | `$.secrets[0].ref: '/etc/passwd' does not match '^/run/dockroll-secrets/…' [schema.pattern]` |
| 14 | [bind-path-relative](../../verification/release-schema-2026-10-24/samples/invalid/bind-path-relative/manifest.json) | `bind_path.path` 使用相对路径 | `$.sharedResources[0].path: 'srv/shared' does not match '^/[A-Za-z0-9._/-]+$' [schema.pattern]` |
| 15 | [invalid-timestamp](../../verification/release-schema-2026-10-24/samples/invalid/invalid-timestamp/manifest.json) | `createdAt` 为`2026-13-45T99:99:99Z` | `$.createdAt: createdAt is not a valid UTC timestamp … [timestamp.invalid]` |
| 16 | [timestamp-order](../../verification/release-schema-2026-10-24/samples/invalid/timestamp-order/manifest.json) | `signedAt` 早于 `createdAt` | `$.signature.signedAt: signedAt must not be earlier than createdAt [timestamp.order]` |
| 17 | [duplicate-env-name](../../verification/release-schema-2026-10-24/samples/invalid/duplicate-env-name/manifest.json) | 两个 env 项同名 `APP_ENV` | `$.container.env[2].name: duplicate environment variable name 'APP_ENV' … [env.duplicate-name]` |
| 18 | [host-network-ports](../../verification/release-schema-2026-10-24/samples/invalid/host-network-ports/manifest.json) | `network.mode=host` 时仍声明 ports | `$.container.ports: ports must not be declared when network.mode is host or none [network.ports-forbidden]` |
| 19 | [restart-on-failure-no-retries](../../verification/release-schema-2026-10-24/samples/invalid/restart-on-failure-no-retries/manifest.json) | `on-failure` 未给 `maxRetries` | `$.container.restartPolicy.maxRetries: missing required field 'maxRetries' [schema.required]` |
| 20 | [platform-arch-mismatch](../../verification/release-schema-2026-10-24/samples/invalid/platform-arch-mismatch/manifest.json) | 仅声明 arm64 却 pin `linux/amd64` | `$.container.image.platform: image platform 'linux/amd64' is not covered by compatibility.arch ['arm64'] [image.platform-arch-mismatch]` |
| 21 | [health-timeout-exceeds-interval](../../verification/release-schema-2026-10-24/samples/invalid/health-timeout-exceeds-interval/manifest.json) | `timeoutSeconds=30` 大于 `intervalSeconds=10` | `$.health.timeoutSeconds: timeoutSeconds (30) must be less than intervalSeconds (10) [health.timeout-vs-interval]` |
| 22 | [label-key-invalid](../../verification/release-schema-2026-10-24/samples/invalid/label-key-invalid/manifest.json) | label 键含空格和大写 | `$.ownership.labels: 'Bad Key' does not match '^[a-z0-9][a-z0-9._-]{0,127}$' [schema.pattern]` |
| 23 | [too-many-secrets](../../verification/release-schema-2026-10-24/samples/invalid/too-many-secrets/manifest.json) | `secrets` 65 项超过上限 64 | `$.secrets: items count 65 violates maxItems=64 [schema.maxItems]` |
| 24 | [bind-mount-docker-sock](../../verification/release-schema-2026-10-24/samples/invalid/bind-mount-docker-sock/manifest.json) | bind mount 源为 `/var/run/docker.sock` | `$.container.mounts[0].source: Docker socket must not be bind-mounted; use the Docker SDK instead [mount.docker-socket-forbidden]` |
| 25 | [bind-mount-outside-allowlist](../../verification/release-schema-2026-10-24/samples/invalid/bind-mount-outside-allowlist/manifest.json) | bind mount 源为 `/etc/nginx` | `$.container.mounts[0].source: bind mount source is outside the allowlist … [mount.source-not-allowed]` |
| 26 | [bind-mount-writable-config](../../verification/release-schema-2026-10-24/samples/invalid/bind-mount-writable-config/manifest.json) | 配置目录 bind mount 未设只读 | `$.container.mounts[0].readOnly: configuration bind mounts under /etc/dockroll/apps/<appId>/ must be readOnly [mount.read-only-required]` |
| 27 | [bind-mount-other-app](../../verification/release-schema-2026-10-24/samples/invalid/bind-mount-other-app/manifest.json) | bind mount 指向其他应用的 `/srv/other-app/...` | `$.container.mounts[0].source: bind source must be under the app-specific root for 'demo-single' [mount.app-id-mismatch]` |
| 28 | [aggregate-errors](../../verification/release-schema-2026-10-24/samples/invalid/aggregate-errors/manifest.json) | 同时缺 `health` 且配置哈希不符 | `$.health: missing required field 'health' [schema.required]` 与 `$.config.files[0].source.sha256: sha256 mismatch … [artifact.hash-mismatch]` 同时输出 |
| 29 | [invalid-host-ip](../../verification/release-schema-2026-10-24/samples/invalid/invalid-host-ip/manifest.json) | `hostIp=1.2.3` | `$.container.ports[0].hostIp: hostIp '1.2.3' is not a valid IPv4 or IPv6 address [port.host-ip-invalid]` |
| 30 | [invalid-expected-status](../../verification/release-schema-2026-10-24/samples/invalid/invalid-expected-status/manifest.json) | `expectedStatus=6xx` | `$.health.check.expectedStatus: expectedStatus '6xx' must be an exact 100-599 code or a class such as 2xx [health.expected-status-invalid]` |
| 31 | [shared-resource-duplicate-name](../../verification/release-schema-2026-10-24/samples/invalid/shared-resource-duplicate-name/manifest.json) | 同名 shared resource 跨 kind | `$.sharedResources[1].name: duplicate shared resource name 'demo-single-config'; names must be unique across volume/network/bind_path [resource.duplicate]` |
| 32 | [config-target-prefix-conflict](../../verification/release-schema-2026-10-24/samples/invalid/config-target-prefix-conflict/manifest.json) | 一个 targetPath 是另一个的文件前缀 | `$.config.files[1].targetPath: targetPath '…/app.conf/nested' conflicts with file prefix '…/app.conf' [config.target-prefix-conflict]` |

上表覆盖 schema 层和语义层规则；所有错误都经过路径格式化，嵌套数组下标也能准确定位。另有一条自动生成的超大 manifest（1,050,702 字节）在 JSON 解析前被 `manifest.too-large` 拒绝。

## 覆盖的规则

| 验收要求 | 实现位置 | 证据 |
| --- | --- | --- |
| schema 版本、发布标识、appId、发布类型 | schema 顶层 | 3 个合法样例；#7 版本拒绝 |
| OS/架构、最低 Agent/Docker/Compose | `compatibility` + 语义下限检查 | 合法样例；语义规则 `compatibility.compose-floor` |
| 镜像按 digest 固定 | `image.repository` pattern + `image.digest` + 预扫描 | 合法样例；#2 拒绝 |
| 文件哈希与大小 | `artifact` + 文件系统重算 | 合法 Compose/配置样例；#3、#4 拒绝 |
| 启动规格（命令、网络、挂载、资源、重启） | `container` | 单容器样例 |
| 配置生效策略 | `applyPolicy` + if/then | 单容器 restart、Compose/config reload |
| 健康检查与观察窗口 | `health` | 3 个合法样例 |
| 回滚策略 | `rollback` | 3 个合法样例 |
| 签名信息与规范化 | `signature` + Ed25519 测试验证 | 3 个合法样例 |
| 未知字段拒绝 | 全局 `additionalProperties: false` | #5 拒绝 |
| 密钥只允许引用 | `secretEntry` 禁止 value；`file` 前缀受管；`env` 仅 `secretRef` | #6、#9、#13 拒绝 |
| appId/project name 映射与资源标签 | `ownership` + 语义检查 | #8 拒绝；合法样例标签齐全 |
| 存量接管与服务增删信息 | `takeover` + `compose.services` + `sharedResources` | Compose 样例（接管 api、新增 worker、保护共享卷）；单容器样例覆盖 `bind_path` + `path`；#14 拒绝相对路径 |
| 配置目标/权限/属主 | `configFile` + 受管根规则 | 配置样例；#10、#11 拒绝 |
| 时间戳合法性与顺序 | `parse_timestamp` 语义检查 | #15 非法日期、#16 签名早于创建时间 |
| 数组/对象上限与预解析大小 | schema `maxItems`/`maxProperties` + 1 MiB 文件上限 | #23；自动生成的 1,050,702 字节 manifest 被 `manifest.too-large` 拒绝 |
| 跨字段一致性 | env 唯一、restart policy、network mode、platform/arch、health timeout | #17～#21 拒绝 |
| label 键格式与 JCS 排序 | label key ASCII pattern + UTF-16 code unit 排序 | #22；合法样例标签键全部为 ASCII |
| bind mount 安全边界 | `$defs.bindSource` allowlist + appId/read-only/敏感路径语义 | 合法样例 `/srv/demo-single/config`；#24～#27 拒绝 |

## 文件哈希

| 文件 | SHA-256 |
| --- | --- |
| `manifest.schema.json` | `913d77557fd519d7c919ef0debbd7cdce8c9cb4311c8ba73c2ce90931fe5bb0b` |
| `validate_manifest.py` | `1cd764ed91a25f1eaa96162db99afe723189df48615d60b2b03e6f69b42ac065` |
| `run-validation.sh` | `b5d6096dc96a68b01e5494da0696999979f41e7e5969203aac11faaefcd9470f` |
| `requirements.txt` | `210e6a3cedb7c9969d61ed6632b1df52c1bdf17dba5453d8585825fd73efd22c` |
| `samples/valid/single-container/manifest.json` | `d15f45aeb05897f235cfc2713412bccb871d855772f51f44810c8925172611f5` |
| `samples/valid/compose/manifest.json` | `c29c67cb4837e82cd6384e8c6ee2b65420bb2980fbb18c575d619ab65db5a904` |
| `samples/valid/config/manifest.json` | `7e2f2214cad8e49e273b031e96a6b59f3b9e32b885c3a776f3cf464ab86a7250` |
| `samples/keys/test-ed25519-public.pem` | `048c6c07950a33b271ff9e8a06cc69904e09640f5f7ce1286bc3b96714c3d4c6` |

每次运行都会在输出文件的 `## Fixture hashes` 段重新列出全部样例哈希；以该输出为准。

## 边界与未覆盖项

- 未拉取真实镜像、未访问 registry，因此“digest 固定”只证明 manifest 表达和结构规则；镜像内容与 registry digest 的一致性由 M1 下载校验。
- 未在真实设备上执行配置落盘、reload 或回滚；本 Story 只冻结契约和拒绝规则。
- 生产签名信任根、公钥分发/轮换/过期、重放防护未实现；`--trusted-key` 使用测试公钥，仅用于验证规范化与签名流程。
- Compose 文件字段子集、`compose config` 解析、manifest 服务集合与 Compose 文件的一致性检查留给[Story 4](../stories/Story-Release-Packages.md)和 M1 预检查。
- schema/校验器当前位于工作区 `verification/release-schema-2026-10-24/`；M1 需要复制到 DockRoll 代码仓库并固定依赖版本和 SHA-256。

## 关联文档

- [发布清单 Schema v1.0 与校验规则](../technical/Release-Manifest-Schema-v1.md)
- [发布清单 Schema v1.0 评审记录](Release-Manifest-Schema-Review-2026-10-24.md)
- [Story：发布清单 schema v1 与校验](../stories/Story-Release-Manifest-Schema.md)
- [M0 证据索引](M0-Evidence-Index.md)
