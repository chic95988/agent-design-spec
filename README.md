# 企业级 AI Agent 设计规范总仓（Enterprise Agent Design Specifications）

本仓库用于集中沉淀与版本化维护企业级 AI Agent 体系的顶层架构规范、交互协议与机器可校验契约，确保**通用 Agent 平台底座（`agent-platform`）**与**各业务团队能力包（`Capability Pack`）**在统一标准契约下解耦演进。

---

## 1. 核心架构解耦视图（v2.0）

企业级 Agent 体系采用 **“单一平台控制面 + 应用商店式可挂载业务能力包”** 架构：

```mermaid
flowchart TB
    subgraph HOST["宿主运行层（Host Harness Layer）"]
        PLAT["企业级 Agent 平台 (agent-platform)<br/>托管 codex app-server · 统一对话与能力商店 · 双轨门禁与审计 · 多租户沙箱调度"]
        CLI["个人级本地 Agent 客户端<br/>Codex CLI · Claude Code · OpenClaw"]
    end

    subgraph SPEC["双域标准契约（本规范仓 v2.0 定义）"]
        PACK_SPEC["pack/ 业务能力包规范<br/>pack.toml · 纯只读无状态包 · skills/ + agents/ · 声明式门禁模板"]
        PLAT_SPEC["platform/ 平台运行态规范<br/>分级子线程隔离 · 五槽位 ${AGENT_RUN_DIR} · 受控 status.json 协议"]
    end

    subgraph PACKS["业务交付层（Domain Capability Packs）"]
        P1["L1-Lite 知识与 SOP 型能力包"]
        P2["L2-Tool 工具增强任务型能力包"]
        P3["L3-Governed 强状态机管控型能力包"]
    end

    PLAT --> PLAT_SPEC
    PLAT --> PACK_SPEC
    CLI --> PACK_SPEC
    PACK_SPEC --> P1
    PACK_SPEC --> P2
    PACK_SPEC --> P3
```

---

## 2. 规范域目录结构

各子目录按职责正交划分、独立演进，互不耦合具体业务项目实现：

| 规范域目录 | 状态 | 核心职责 |
| --- | --- | --- |
| [`pack/`](pack/README.md) | **现役 (v2.0.0)** | **业务能力包设计规范（`AGENT-PACK-SPEC-2.0`）**：定义纯只读领域能力包的目录拓扑、三级治理模型（`L1-Lite` / `L2-Tool` / `L3-Governed`）、`pack.toml` 契约、渐进式 `skills/` 与专家 `agents/`、`bin/` 离线预热工具及 10 项准入硬门禁 |
| [`platform/`](platform/README.md) | **现役 (v2.0.0)** | **企业级 Agent 平台运行态规范（`AGENT-PLATFORM-SPEC-2.0`）**：定义 `codex app-server` 分级隔离调度、`${PACK_ROOT}` / `${AGENT_RUN_DIR}` 卷挂载与环境变量注入、五槽位运行沙箱、零裸命令信任的 `status.json` 协议与双轨门禁执行引擎 |
| `connectors/`（预留） | 规划中 | **外部连接与安全网关规范**：定义企业内部 MCP Server 注册、分级读写权限控制、Secret 动态注入与出网白名单策略 |
| `evaluation/`（预留） | 规划中 | **能力包质量测评与回归基线规范**：定义合成数据集构造、离线/在线分级验收指标与上架回归门禁 |

---

## 3. 快速导航

- **业务团队开发能力包入口**：
  - 导读与 30 秒定级指南：[`pack/README.md`](pack/README.md)
  - 能力包正式规范全文：[`pack/PACK-SPEC.md`](pack/PACK-SPEC.md)
  - 清单机器校验 Schema：[`pack/schemas/pack-manifest.schema.json`](pack/schemas/pack-manifest.schema.json)
  - 三级起步样板：[`pack.l1-lite.toml`](pack/templates/pack.l1-lite.toml) · [`pack.l2-tool.toml`](pack/templates/pack.l2-tool.toml) · [`pack.l3-governed.toml`](pack/templates/pack.l3-governed.toml)
  - 标杆参考实例（`ai4uds`）：[`pack/examples/uds-pack.toml`](pack/examples/uds-pack.toml)
- **平台团队研发底座入口**：
  - 平台规范导读：[`platform/README.md`](platform/README.md)
  - 平台运行态正式规范全文：[`platform/PLATFORM-SPEC.md`](platform/PLATFORM-SPEC.md)
  - 运行态与门禁协议 Schema：[`platform/schemas/run-status.schema.json`](platform/schemas/run-status.schema.json)
- **版本迁移指南**：
  - 从旧版 `Workspace v1.0` 升级至 `Pack + Platform v2.0`：[`MIGRATION-v1-to-v2.md`](MIGRATION-v1-to-v2.md)

---

## 4. 版本演进原则

1. 规范采用语义化版本（SemVer）：新增可选字段或向后兼容扩展递增次版本号（`2.x`）；破坏现有挂载契约或 Schema 必填结构的变更递增主版本号（`3.0`）。
2. 所有契约变更必须同步更新对应的 `schemas/*.schema.json`、`templates/*.toml` 与标杆示例，确保自动化准入检查工具与文字规范零漂移。
