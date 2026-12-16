# 企业级 Agent 平台运行态规范导读（Platform v2.0）

> **当前规范版本**：`v2.0.0`
>
> **正式规范全文**：[`PLATFORM-SPEC.md`](PLATFORM-SPEC.md)

本目录定义企业级 Agent 平台底座（`agent-platform`）在挂载并运行 [`pack/`](../pack/README.md) 业务能力包时遵循的运行态目录布局、环境变量注入、`codex app-server` 会话编排与双轨门禁协议。

---

## 核心职责速览

| 规范章节 | 解决的核心工程问题 |
| --- | --- |
| **R1 分级隔离执行模型** | 顶层会话按需内联展开 `L1-Lite` 技能；针对 `L2-Tool` / `L3-Governed` 自动拉起隔离的 `codex app-server` 委托子线程（绑定 `parentTurnId` 与最小权限沙箱），实现“用户体感合一，底层安全隔离” |
| **R2 运行态文件系统与卷契约** | 平台集中托管只读包镜像（`${PACK_ROOT}`）、跨运行沉淀资产卷（`${AGENT_SHARED_DIR}`）与单次运行五槽位目录（`${AGENT_RUN_DIR}`：`inputs/`、`work/`、`views/`、`outputs/`、`status.json`） |
| **R3 受控 `status.json` 协议** | 剥离一切裸命令行参数，仅传递状态、诊断与 `view_sha256` 数据，驱动平台前端零定制渲染进度卡片、待审视图与交付物下载 |
| **R4 双轨门禁与受信代执行** | 结合 `codex app-server` 实时审批拦截（Action Gate）与只读 `pack.toml` 声明式门禁模板拼装执行（Milestone & Hash Gate），阻断 Prompt Injection 越权风险 |
| **R5 商店上架预热与多租户治理** | 禁网 `--bootstrap` 预热固化、租户级凭据安全注入、`doctor` 健康体检与长任务 Pack 版本钉死 |

## 本目录文件清单

- [`PLATFORM-SPEC.md`](PLATFORM-SPEC.md)：《企业级 Agent 平台挂载与运行态交互规范 v2.0》正式全文
- [`schemas/run-status.schema.json`](schemas/run-status.schema.json)：`${AGENT_RUN_DIR}/status.json` 机器校验 JSON Schema（`schema_version = "2.0"`）
