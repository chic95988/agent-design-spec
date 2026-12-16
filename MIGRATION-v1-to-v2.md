# 规范升级迁移指南：`Workspace v1.0` → `Capability Pack & Platform v2.0`

本文档指导现有基于 `AGENT-WS-SPEC-1.0`（如 `ai4uds` 的 `uds-workspace`）构建的项目平滑迁移至 `v2.0`（[`pack/`](pack/PACK-SPEC.md) + [`platform/`](platform/PLATFORM-SPEC.md)）。

---

## 1. 为什么要从 `Workspace v1.0` 升级至 `v2.0`？

在 `v1.0` 中，交付单元假设“一个 Workspace 独占一个工作目录（`cd <name>-workspace`）”。当企业演进为 **“单一顶层 Agent + 应用商店式挂载数十个业务能力包”** 架构时，`v1.0` 存在五处结构性摩擦，`v2.0` 对此做了彻底解耦：

| 变更点 | 旧版 `Workspace v1.0` | 新版 `Pack + Platform v2.0` | 核心收益 |
| --- | --- | --- | --- |
| **1. 概念与目录解耦** | `workspace.toml`，包内混装只读代码与可写 `runs/`、`shared/` | `pack.toml`（100% 纯只读无状态包）；`runs/` 与 `shared/` 移交平台托管 | 支持多包并发复用只读镜像、组合调用零 `CWD` 冲突 |
| **2. 指令与技能布局** | 根目录必放常驻 `AGENTS.md` + `CLAUDE.md`，双份复制 `.agents/` 与 `.claude/` | 取消包根常驻指令；统一顶层 `skills/` + 隔离专家 `agents/<specialist>.md`，构建生成 `.codex-plugin` / `.claude-plugin` | 顶层 Agent 挂 50 个包也不撑爆上下文；告别双隐藏目录冗余拷贝 |
| **3. 位置无关寻址** | 写死 `./bin/<cli>` 与 `runs/<id>` 相对路径 | 宿主注入 `${PACK_ROOT}` 与 `${AGENT_RUN_DIR}`（CLI 支持 `--run-dir`） | 能力包安装位置与任务运行沙箱彻底解耦，自动冠以 `<pack_id>:` 命名空间 |
| **4. 双入口任务契约** | 无结构化任务启动参数定义 | `pack.toml` 新增 `[[entrypoints]]`（含 `input_schema` 与 `file_slots`） | 同时支撑商店卡片自动生成表单、`/pack:cmd` 唤起与顶层对话追问补参 |
| **5. `status.json` 安全边界** | 在可写 `status.json` 中直接输出裸 `approval_action.argv` 命令行数组 | 在只读 `pack.toml` 预声明 `[governance.gates.<id>]` 模板；`status.json` 仅输出 `gate_id` 与 `view_sha256` | 彻底切断沙箱内 Prompt Injection 篡改 `status.json` 注入恶意命令的攻击面 |

---

## 2. 存量项目（如 `ai4uds`）五步改造核对单

1. **重命名清单并升级头部元数据**：
   - 将 `workspace.toml` 改名为 `pack.toml`，`[workspace]` 改为 `[pack]`，`id` 去掉冗余后缀（如 `"uds-workspace"` → `"uds"`），`spec_version = "2.0"`。
   - 删除原 `[mounts]` 段；若使用了跨运行共享目录，改为声明 `[storage.shared]`（`enabled = true, scope = "project"`）。
2. **迁移根指令至专家子智能体**：
   - 将原根目录 `AGENTS.md` 中的领域红线与路由表迁入 `agents/uds-specialist.md`，并在 `[hosts]` 中设置 `execution_mode = "delegated_agent"` 与 `default_agent = "agents/uds-specialist.md"`。
   - 将运行态技能输出目录统一为顶层非隐藏 `skills/`（构建脚本自动生成极薄的 `.codex-plugin/plugin.json` 与 `.claude-plugin/plugin.json`）。
3. **替换为位置无关路径变量**：
   - 将清单 `action_gates` 及 `SKILL.md` / `agents/*.md` 中的 `./bin/uds-converter` 统一替换为 `"${PACK_ROOT}/bin/uds-converter"`。
   - 确认 CLI 支持 `--run-dir`（或回退读取环境变量 `AGENT_RUN_DIR`）以及从 `${AGENT_SHARED_DIR}` 读写共享 Profile。
4. **补充结构化任务入口（`[[entrypoints]]`）**：
   - 在 `pack.toml` 中声明调查表上传槽位 `file_slots` 与启动参数 `input_schema`（参考 [`pack/examples/uds-pack.toml`](pack/examples/uds-pack.toml)）。
5. **收紧 `L3` 门禁协议**：
   - 将各里程碑门禁（`HC-01`、`HC-02` 等）的审批命令行迁入只读 `pack.toml` 的 `[governance.gates.<gate_id>]`；
   - 修改 Python 状态机输出 `status.json` 的序列化器：`schema_version` 设为 `"2.0"`，`workspace_id` 改为 `pack_id`，移除 `pending_gate.approval_action` 字段。
