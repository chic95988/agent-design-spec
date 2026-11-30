# 企业级 AI Agent 设计规范总仓（Enterprise Agent Design Specifications）

本仓库用于集中沉淀与版本化维护企业级 AI Agent 体系的顶层架构规范、交互协议与机器可校验契约，确保**通用 Agent 平台底座研发**与**各业务线领域 Agent 研发**在统一契约下解耦演进。

---

## 1. 核心架构解耦视图

企业级 Agent 体系由两个独立演进的层面组成：

```mermaid
flowchart TB
    subgraph HOST["宿主运行层（Host Harness Layer）"]
        PLAT["企业级 Agent 平台<br/>共享 Harness (如 Codex App Server) · 统一鉴权 · 审计与门禁 UI · MCP/凭据网关"]
        CLI["个人级本地 Agent 客户端<br/>Codex CLI · Claude Code · OpenClaw"]
    end

    subgraph SPEC["标准挂载契约（本规范仓定义）"]
        CONTRACT["Workspace 标准协议<br/>workspace.toml · 四区读写边界 · ./bin 黑盒工具 · runs/status.json"]
    end

    subgraph WS["业务交付层（Domain Workspaces）"]
        W1["L1-Lite 知识与 SOP 型 Workspace"]
        W2["L2-Tool 工具增强任务型 Workspace"]
        W3["L3-Governed 强状态机与门禁管控型 Workspace"]
    end

    PLAT --> CONTRACT
    CLI --> CONTRACT
    CONTRACT --> W1
    CONTRACT --> W2
    CONTRACT --> W3
```

---

## 2. 规范域目录结构

各子目录按职责正交划分、独立演进，互不耦合具体业务项目实现：

| 规范域目录 | 状态 | 核心职责 |
| --- | --- | --- |
| [`workspace/`](workspace/README.md) | **现役 (v1.0.0)** | **Agent Workspace 设计规范**：定义自包含领域 Agent 交付包的目录拓扑、三级治理模型（`L1-Lite` / `L2-Tool` / `L3-Governed`）、`workspace.toml` 清单、根指令与 Skills 规则、`./bin/` 确定性工具契约、`runs/<run_id>/` 平台交互协议及构建准入门禁 |
| `platform/`（预留） | 规划中 | **企业级 Agent 平台规范**：定义共享 Agent Harness 托管、多租户容器/卷挂载调度、SSO 身份注入、硬门禁审批执行器与通用产物 UI 协议 |
| `connectors/`（预留） | 规划中 | **外部连接与安全网关规范**：定义企业内部 MCP Server 注册、分级读写权限控制、Secret 动态注入与出网白名单策略 |
| `evaluation/`（预留） | 规划中 | **Agent 质量测评与回归基线规范**：定义合成数据集构造、离线/在线分级验收指标与回归门禁 |

---

## 3. 快速导航（Workspace 规范域）

- **导读与 30 秒定级指南**：[`workspace/README.md`](workspace/README.md)
- **正式规范全文（L1～L6）**：[`workspace/WORKSPACE-SPEC.md`](workspace/WORKSPACE-SPEC.md)
- **机器校验 JSON Schemas**：
  - 清单契约 Schema：[`workspace/schemas/workspace-manifest.schema.json`](workspace/schemas/workspace-manifest.schema.json)
  - 运行态与门禁协议 Schema：[`workspace/schemas/run-status.schema.json`](workspace/schemas/run-status.schema.json)
- **三级标准配置样板**：
  - `L1-Lite`：[`workspace/templates/workspace.l1-lite.toml`](workspace/templates/workspace.l1-lite.toml)
  - `L2-Tool`：[`workspace/templates/workspace.l2-tool.toml`](workspace/templates/workspace.l2-tool.toml)
  - `L3-Governed`：[`workspace/templates/workspace.l3-governed.toml`](workspace/templates/workspace.l3-governed.toml)
- **标杆项目参考实例**：
  - AI4UDS（车规诊断规范提取与测试用例生成）：[`workspace/examples/uds-workspace.toml`](workspace/examples/uds-workspace.toml)

---

## 4. 版本演进原则

1. 规范采用语义化版本（SemVer）：新增可选字段或向后兼容扩展递增次版本号（`1.x`）；破坏现有 Workspace 挂载契约或 Schema 必填结构的变更递增主版本号（`2.0`）。
2. 所有破坏性协议变更必须同时更新对应的 `schemas/*.schema.json` 与 `templates/*.toml`，确保自动化准入检查工具与文字规范零漂移。
