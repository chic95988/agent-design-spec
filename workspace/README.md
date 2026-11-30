# 企业级 Agent Workspace 设计规范导读

> **当前规范版本**：`v1.0.0`
>
> **核心正文**：[`WORKSPACE-SPEC.md`](WORKSPACE-SPEC.md)

在企业级 Agent 研发体系中，我们不再将每一个业务智能体重复建设为包含私有前端、私有模型配置后台和私有 Agent 循环的“烟囱式独立应用”，而是统一收敛为**“共享宿主 Harness + 标准可挂载 Workspace”**模式。

**Agent Workspace 就是企业内部的“Agent 容器镜像”**——它是每个业务 Agent 团队对外的唯一标准交付单元。同一份构建产出的 `<name>-workspace`：
- **在本地研发/早期推广阶段**：同事解压后直接用 `Codex CLI`、`Claude Code` 或 `OpenClaw` 打开目录即可使用，免手动配环境；
- **在企业平台托管阶段**：直接上架至企业 Agent 平台，由平台共享 `codex app-server` 挂载运行，自动接入统一权限、只读镜像卷、结构化审批卡片与交付物下载，**业务代码与 Skills 零改写**。

---

## 1. 三十秒定级指南（立项必看）

启动任何新 Agent Workspace 前，必须先根据业务风险与确定性要求选定以下三个治理等级（Profile）之一：

```mermaid
flowchart TD
    Q1{"是否需要调用本地自定义工具<br/>或访问外部企业系统 (MCP/API)？"}
    Q1 -->|"否（纯知识问答 / 文档撰写审查 / SOP 引导）"| L1["定级：L1-Lite<br/>知识与 SOP 型"]
    Q1 -->|"是"| Q2{"是否存在跨阶段强因果锁、<br/>上游变更需自动作废下游产物，<br/>或需对特定数据哈希留存合规签批证据？"}
    Q2 -->|"否（单任务灵活编排工具，<br/>仅需拦截高危写操作并校验输出格式）"| L2["定级：L2-Tool<br/>工具增强任务型"]
    Q2 -->|"是（多阶段严谨工程转换 / 合规签核 / 生产变更）"| L3["定级：L3-Governed<br/>强状态机与门禁管控型"]
```

| 等级 | 核心特征 | 典型样板 |
| --- | --- | --- |
| **`L1-Lite`** | 仅含根指令 + Skills + 只读知识/规则/模板；沙箱物理禁外部写操作，对话澄清节奏由 Skill 控制 | [`templates/workspace.l1-lite.toml`](templates/workspace.l1-lite.toml) |
| **`L2-Tool`** | 增加 `./bin/` 黑盒工具或外部 MCP/API 声明；Agent 灵活编排步骤，但**一切外部写操作/高危动作必须由宿主按 `action_gates` 硬拦截审批** | [`templates/workspace.l2-tool.toml`](templates/workspace.l2-tool.toml) |
| **`L3-Governed`** | 由 `./bin/` 确定性状态机独占阶段流转、持久账本与 `sha256` 所见即所批门禁，实时输出 `runs/<id>/status.json` 供平台接管硬审批 | [`templates/workspace.l3-governed.toml`](templates/workspace.l3-governed.toml)<br/>[`examples/uds-workspace.toml`](examples/uds-workspace.toml) |

---

## 2. 本目录文件清单

| 路径 | 说明 |
| --- | --- |
| [`WORKSPACE-SPEC.md`](WORKSPACE-SPEC.md) | 《企业级 Agent Workspace 设计规范 v1.0》完整六层规范（L1 目录四区 ～ L6 构建准入） |
| [`schemas/workspace-manifest.schema.json`](schemas/workspace-manifest.schema.json) | `workspace.toml` 机器校验 Schema（含 L1/L2/L3 条件约束） |
| [`schemas/run-status.schema.json`](schemas/run-status.schema.json) | `runs/<run_id>/status.json` 运行态、人工硬门禁与交付物标准协议 Schema |
| [`templates/`](templates/) | 新建 L1 / L2 / L3 Workspace 的标准 `workspace.toml` 起步模板 |
| [`examples/uds-workspace.toml`](examples/uds-workspace.toml) | `ai4uds`（车规 UDS 诊断规范提取与测试用例生成）作为首个 `L3-Governed` 标杆的完整清单示例 |

---

## 3. 新建一个企业级 Workspace 的标准五步法

1. **定级与建仓**：按上方决策树确定 `L1-Lite` / `L2-Tool` / `L3-Governed`，在**开发态源码仓**拷贝对应 `templates/workspace.*.toml` 为模板。
2. **裁剪单事实源资产**：将裁决红线整理入 `policies/`，纯查询字典整理入 `references/`（已被提炼为规则的母本留在源码仓，绝不重复打入交付包）。
3. **实现黑盒工具与模型解耦（`L2/L3`）**：所有确定性逻辑封装进 `./bin/<cli>`（支持 `--version`、`--help`、`--bootstrap`、`doctor`），**严禁在代码内私自调用任何外部 LLM API**。
4. **编写薄根指令与业务 Skills**：维护单一 `AGENTS.md` 与 `.agents/skills/`，通过构建脚本同源生成 `CLAUDE.md` 与 `.claude/skills/` 实体副本。
5. **构建与准入自检**：构建生成干净的交付态 `<name>-workspace/` 目录，校验 Schema、零源码/零凭据泄漏及离线 `--bootstrap` 可用性后，先用本地 CLI 挂载实测，再上架企业 Agent 平台。
