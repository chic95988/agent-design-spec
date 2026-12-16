# 企业级业务能力包规范导读（Capability Pack v2.0）

> **当前规范版本**：`v2.0.0`
>
> **正式规范全文**：[`PACK-SPEC.md`](PACK-SPEC.md)

在企业级 Agent 平台体系中，业务团队不再重复开发独立前后端应用，也不再将静态能力包与运行目录混为一谈，而是统一交付**纯只读、无状态的业务能力包（Capability Pack）**，如同向企业内部的“AI 应用商店”发布标准插件。

同一份经 `pack build` 产出的 `<id>-pack`：
- **在企业 Agent 平台上架后**：用户在顶层统一对话或商店快捷卡片中即可使用，自动接入平台托管沙箱（`${AGENT_RUN_DIR}`）、分级子线程隔离、双轨门禁卡片与企业资产归档；
- **在个人本地研发调试时**：直接通过 `Codex` 本地插件或 `claude --plugin-dir` 加载，无需将业务包当作当前工作目录，业务代码与 `SKILL.md` 零改写。

---

## 1. 三十秒定级指南（立项必看）

```mermaid
flowchart TD
    Q1{"是否需要调用本地确定性工具 (bin/)<br/>或连接外部企业系统 (MCP / Secrets)？"}
    Q1 -->|"否（纯知识问答 / 文档审查撰写 / SOP 引导）"| L1["定级：L1-Lite<br/>知识与 SOP 型 (inline_skill)"]
    Q1 -->|"是"| Q2{"是否存在跨多阶段因果锁、<br/>上游修改需自动作废下游产物，<br/>或需对视图哈希留存合规签批记录？"}
    Q2 -->|"否（灵活编排工具与查询，<br/>仅需宿主实时拦截外部写操作）"| L2["定级：L2-Tool<br/>工具增强任务型 (delegated_agent)"]
    Q2 -->|"是（多阶段严格状态机与所见即所批）"| L3["定级：L3-Governed<br/>强状态机管控型 (delegated_agent)"]
```

---

## 2. 本目录文件清单

| 路径 | 说明 |
| --- | --- |
| [`PACK-SPEC.md`](PACK-SPEC.md) | 《企业级业务能力包设计规范 v2.0》完整规范（`P1` 纯只读拓扑 ～ `P5` 十项准入门禁） |
| [`schemas/pack-manifest.schema.json`](schemas/pack-manifest.schema.json) | `pack.toml` 机器校验 JSON Schema（含 `L1`/`L2`/`L3` 条件约束与声明式门禁模板校验） |
| [`templates/pack.l1-lite.toml`](templates/pack.l1-lite.toml) | `L1-Lite`（知识与 SOP 型）标准清单样板 |
| [`templates/pack.l2-tool.toml`](templates/pack.l2-tool.toml) | `L2-Tool`（工具增强任务型）标准清单样板 |
| [`templates/pack.l3-governed.toml`](templates/pack.l3-governed.toml) | `L3-Governed`（强状态机管控型）标准清单样板 |
| [`examples/uds-pack.toml`](examples/uds-pack.toml) | `ai4uds`（车规 UDS 诊断规范提取与测试用例生成）`v2.0` 完整标杆清单 |

---

## 3. 合作开发一个业务能力包的标准五步法

1. **定级与选样板**：按上方决策树选定 `L1-Lite` / `L2-Tool` / `L3-Governed`，拷贝对应 `templates/pack.*.toml` 为起点，确定简短的命名空间标识 `pack.id`（如 `uds`）。
2. **裁剪单事实源资产**：裁决红线入 `policies/`，纯查阅字典入 `references/`，原始制度母本留在开发态源码仓，绝不重复打入交付包。
3. **封装确定性工具（`L2/L3`）**：确定性逻辑封装进 `bin/<cli>`（实现 `--version`、`--help`、`--bootstrap`、`doctor`、`--run-dir`），所有路径引用统一基于 `${PACK_ROOT}` 与 `${AGENT_RUN_DIR}`，严禁私自调用外部 LLM API。
4. **编写渐进式 `skills/` 与专家 `agents/`**：轻量 SOP 放入 `skills/<name>/SKILL.md`；重度领域边界与状态机路由放入 `agents/<specialist>.md`；在 `[[entrypoints]]` 中声明任务输入参数 Schema 与文件槽位。
5. **构建与十项门禁自检**：执行 `pack build` 自动生成本地插件兼容头并运行 `pack check`（CHK-01～CHK-10），本地验证通过后打包上架企业 Agent 平台商店。
