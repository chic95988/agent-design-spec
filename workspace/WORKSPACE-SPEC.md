# 企业级 Agent Workspace 设计规范（v1.0）

> **规范编号**：`AGENT-WS-SPEC-1.0`
>
> **状态**：正式基线（Active）
>
> **规范版本**：`1.0.0`（对应 `workspace.toml` 中 `spec_version = "1.0"`）
>
> **适用范围**：企业内所有面向个人 Agent 客户端（Codex CLI / Claude Code / OpenClaw）及企业级 Agent 平台（基于共享 Codex App Server 等 Harness）交付的业务领域 Agent Workspace。

---

## 目录

- [1. 设计目标、术语与三级治理模型](#1-设计目标术语与三级治理模型)
- [2. L1：标准目录拓扑与四区权限模型](#2-l1标准目录拓扑与四区权限模型)
- [3. L2：清单契约 `workspace.toml` 规范](#3-l2清单契约-workspacetoml-规范)
- [4. L3：根指令与业务 Skills 规范](#4-l3根指令与业务-skills-规范)
- [5. L4：确定性工具（`./bin/`）与状态治理契约](#5-l4确定性工具bin与状态治理契约)
- [6. L5：运行沙箱 `runs/<run_id>/` 与平台交互协议](#6-l5运行沙箱-runsrun_id-与平台交互协议)
- [7. L6：构建、准入校验与版本生命周期](#7-l6构建准入校验与版本生命周期)
- [附录 A：准入检查（`workspace check`）十项硬门禁核对表](#附录-a准入检查workspace-check十项硬门禁核对表)

---

## 1. 设计目标、术语与三级治理模型

### 1.1 规范关键词约定

本文档中的规范性约束词采用 RFC 2119 语义：
- **必须（MUST） / 严禁（MUST NOT）**：绝对强制要求，违反即无法通过准入校验或平台拒绝上架。
- **应当（SHOULD） / 不应（SHOULD NOT）**：强烈推荐的标准做法；仅在有明确架构依据并在文档登记后方可豁免。
- **可选（MAY）**：按业务复杂度按需启用的能力槽位。

### 1.2 核心术语定义

- **宿主（Host Harness）**：为 Workspace 提供大模型推理连接、工具执行沙箱、会话上下文管理与用户交互界面的外层运行底座，包括**企业级 Agent 平台**（托管 `codex app-server` 等内核）和**个人级本地客户端**（`Codex CLI`、`Claude Code`、`OpenClaw` 等）。
- **开发态仓库（Source Repository）**：工程团队日常编写业务工具代码（`src/`）、单元测试（`tests/`）、规则原始母本与开发辅助配置的 Git 仓库。
- **交付态工作区（Deliverable Workspace）**：从开发态仓库确定性构建产出、可直接分发给用户解压运行或上架至企业平台挂载的自包含目录包（`<name>-workspace/`）。
- **动作门禁（Action Gate）**：由宿主 Harness 在执行具有外部副作用或高风险的 CLI 命令 / MCP 工具前实施的强制拦截与人工确认机制。
- **里程碑门禁（Milestone & Hash Gate）**：由 `L3-Governed` 确定性状态机实施的阶段推进锁，强制绑定人类所审阅视图的内容哈希（`expected_sha256`）与批准人身份。

### 1.3 四条全局架构铁律（Global Invariants）

所有企业级 Agent Workspace **必须（MUST）**遵守以下四条核心不变量：

1. **开发态与交付态物理隔离**：交付态 Workspace **严禁（MUST NOT）**包含明文业务源码树（`src/`）、测试套件（`tests/`）、Git 仓库历史（`.git/`）、开发辅助型 Skills（如代码重构、架构评审类辅助 Skill）及已被提炼的规则母本。这既防止上下文污染，也防止运行态 Agent 越权阅读或篡改校验逻辑。
2. **单层宿主 Harness 原则**：交付态 Workspace 内部代码与工具 **严禁（MUST NOT）**私自直连外部 HTTP LLM API（不维护私有模型密钥与计费连接），也 **严禁（MUST NOT）**嵌套启动第二层子 Agent Server。一切大模型语义推理统一由挂载该 Workspace 的外层宿主承担。
3. **双宿主同源兼容（Local CLI ↔ Enterprise Platform）**：同一份交付态 Workspace **必须（MUST）**在不修改任何业务文件的前提下，同时支持个人客户端本地挂载即用与企业平台容器化托管挂载。
4. **静态只读与动态读写分区隔离**：控制指令、Skills、可执行工具、Schema 与领域基线资产全部归入只读区；跨运行沉淀资产（`shared/`）与单次运行沙箱（`runs/<run_id>/`）独立归入受控读写区。

### 1.4 三级治理模型（Governance Profiles）

为兼顾轻量业务场景的敏捷交付与高风险工程/合规场景的严密把关，规范在同一套目录骨架下定义三个标准治理等级。**运行状态事实源与人工审批拦截权绝不全由大模型自觉决定**，而是由宿主、确定性工具与 Agent 分层共治：

| 治理维度 | `L1-Lite`（知识与 SOP 型） | `L2-Tool`（工具增强任务型） | `L3-Governed`（强状态机管控型） |
| --- | --- | --- | --- |
| **适用场景** | 需求澄清、文档撰写与评审、制度问答、方案解读 | 日志与故障排查、数据分析、跨系统工单处理、配置生成与语法校验 | 车规/工程规范提取与用例生成、合规审计签核、财务核算、生产变更审批 |
| **1. 流程编排权**<br/>（下一步做什么） | **Agent 决定**（按 Skill SOP 引导对话） | **Agent 决定**（动态组合调用本地工具或 MCP，无需预设固定状态图） | **`./bin/` 确定性状态机独占**（Agent 只能在当前阶段槽位内生成提案或解释） |
| **2. 运行状态事实源**<br/>（当前在哪/是否完成） | **宿主会话状态** + `runs/<run_id>/outputs/` 产出文件 | **宿主会话与工具执行日志** + 确定性校验器退出码（`exit code == 0`） | **`runs/<run_id>/status.json` 与内部持久账本唯一权威**（含阶段锁与下游失效链） |
| **3. 人工审批触发机制** | **软门禁（Skill 引导）**：对话澄清、先审大纲再写正文等节奏由 Skill 控制 | **软澄清 + 宿主“动作硬门禁（Action Gate）”双轨**：<br/>• 业务信息缺失由 Agent 追问；<br/>• **凡具外部写操作或副作用的工具/MCP 调用**，在 `workspace.toml` 声明为 `require_approval`，由**宿主在执行前强制拦截** | **业务里程碑硬门禁（Milestone & Hash Gate）**：<br/>阶段推进与所见即所批（`expected_sha256`）由状态机锁死；企业平台直接接管审批按钮并以真实登录身份执行 |
| **4. 模型犯错兜底边界** | **宿主沙箱物理隔离**：无外部写权限、仅可写 `runs/<run_id>/`，漏问零外部破坏半径 | **宿主权限网关 + Schema/CLI 校验**：未经人工点击批准，写接口在宿主层无法执行；格式错误由校验器打回 | **状态机 + 内容哈希锁 + 多层领域校验器**：未经合法批准无法进入下游或产出最终交付物 |

> [!IMPORTANT]
> **强制升级红线（定级判据）**：
> 1. 凡需要执行本地自定义代码工具或连接外部系统，**严禁（MUST NOT）**定为 `L1-Lite`，至少须定为 `L2-Tool`。
> 2. 凡业务流程存在“跨多阶段严格前置条件锁”、“上游决定修改必须自动使下游产物失效”、或“审计要求留存人类针对特定数据摘要签字放行的不可篡改记录”，**必须（MUST）**定为 `L3-Governed`，严禁用 `L2-Tool` 降级替代。

---

## 2. L1：标准目录拓扑与四区权限模型

### 2.1 交付态标准目录结构

所有交付态 `<name>-workspace/` **必须（MUST）**遵循以下目录命名与层级约定（标注为“可选”的目录在不使用时直接省略，不得自创同义异名目录，如用 `scripts/` 代替 `bin/` 或用 `output/` 代替 `runs/<id>/outputs/`）：

```text
<name>-workspace/
├── workspace.toml          # [Zone A · 必选 · 只读] Workspace 清单与宿主挂载契约
├── AGENTS.md               # [Zone A · 必选 · 只读] 通用宿主 / Codex / OpenClaw 根指令入口
├── CLAUDE.md               # [Zone A · 必选 · 只读] Claude Code 根指令入口（构建期同源生成）
├── .agents/
│   └── skills/             # [Zone A · 必选 · 只读] 运行态业务 Skills 唯一主源结构
│       └── <skill-name>/
│           ├── SKILL.md
│           └── references/ # [可选 · 只读] 仅归属该单一 Skill 的私有参考资料
├── .claude/
│   └── skills/             # [Zone A · 必选 · 只读] 构建期同步的实体文件副本（保障压缩包跨平台无软链失效）
│
├── bin/                    # [Zone B · L2/L3 必选 · 只读] 语言无关的黑盒 CLI 入口（POSIX + 可选 .cmd）
├── .runtime/               # [Zone B · 可选 · 只读*] 离线依赖轮子/二进制及预热环境（对 Agent 隐藏）
├── schemas/                # [Zone B · L3 必选/L2 推荐 · 只读] 结构化输入/输出/提案 JSON Schemas
│
├── policies/               # [Zone C · 可选 · 只读] 裁决性红线规则与准入策略资产
├── references/             # [Zone C · 可选 · 只读] 跨 Skill 共享的事实性查阅字典与背景手册
├── templates/              # [Zone C · 可选 · 只读] 最终交付物模板（Excel/Word/Markdown）与默认配置模板
│
├── shared/                 # [Zone D · 可选 · 受控读写] 跨运行复用的项目/租户级沉淀资产（如已批准 Profile）
└── runs/                   # [Zone D · 必选 · 受控读写] 单次运行隔离沙箱根目录（运行态生成 runs/<run_id>/）
```

### 2.2 四区权限与平台卷映射规范

| 分区 | 包含路径 | 本地 CLI 模式行为 | 企业平台托管模式行为 |
| --- | --- | --- | --- |
| **Zone A：控制与语义区** | `workspace.toml`, `AGENTS.md`, `CLAUDE.md`, `.agents/`, `.claude/` | 本地只读文件，Agent 严禁修改 | 挂载为 **OS 级只读共享镜像卷（Read-Only）**，多实例并发复用 |
| **Zone B：确定性工具区** | `bin/`, `.runtime/`, `schemas/` | 首次调用 `./bin/<cli>` 时允许在 `.runtime/` 内自动完成一次性本地环境引导，此后只读 | 平台上架注册期执行一次 `./bin/<cli> --bootstrap` 完成预热固化，运行期挂载为 **OS 级只读共享镜像卷** |
| **Zone C：领域基线区** | `policies/`, `references/`, `templates/` | 本地只读消费 | 挂载为 **OS 级只读共享镜像卷** |
| **Zone D：受控读写区** | `shared/`, `runs/` | 本地子目录读写 | `shared/` 按声明的 `scope`（`project` / `tenant` / `workspace`）挂载持久化资产卷；`runs/<run_id>/` 挂载为**单任务独占隔离读写卷** |

### 2.3 `policies/` 与 `references/` 单事实源与防冲突规范

为消除“规则提炼自参考文档”引发的上下文浪费与双事实源冲突，所有 Workspace **必须（MUST）**执行以下四条边界准则：

1. **构建期单事实源裁剪（禁止母本与提炼物并存）**：
   - 凡已被提炼/编译为 `policies/`（裁决规则）或固化进 `SKILL.md`（标准作业步骤）的上游自然语言文档，其原始母本属于开发态资产，**必须（MUST）**留在开发态源码仓（如 `policy-sources/`），**严禁（MUST NOT）**重复打入交付态 `references/`。
   - 若某份上游标准文档同时包含“准入规则”与“参数查阅表”，构建前必须拆解：裁决规则进入 `policies/`（如需保留原文溯源，作为结构化字段 `source_excerpt` 内嵌于规则条目中），纯查阅字典进入 `references/`。
2. **职责严格互斥**：
   - **`policies/`（管“对不对 / 准不准”）**：具有阻断或告警效力的规范性红线，每条规则应当具备稳定唯一编号（如 `POL-001`）与版本身份。
   - **`references/`（管“是什么 / 怎么查”）**：无准入裁决权的描述性事实字典（如错误码速查表、内部系统编码字典、术语表、接口字段字典）。仅当多于一个 Skill 共用时放入顶层 `references/`；**仅单一 Skill 使用的参考资料应当（SHOULD）下沉至 `.agents/skills/<skill>/references/`**。
3. **消费者分流与禁止目录盲扫**：
   - 在 `L2-Tool` / `L3-Governed` 中，`policies/` **应当（SHOULD）**优先编译为结构化数据由 `./bin/` 确定性代码直接读取校验，仅向 Agent 投影相关规则切片或违规 `rule_id`，Agent 默认不直接读取整包 `policies/`。
   - 根 `AGENTS.md` **必须（MUST）**禁止 Agent 在无明确指引时自主遍历扫描 `policies/` 或 `references/`。何时读取哪个文件，100% 由激活的 `SKILL.md` 通过显式上下文指针（触发条件 → 精确路径）指定。
4. **冲突裁决优先级铁律**：
   - 权威性由高到低固定为：**`./bin/` 确定性校验器 > `policies/` > `SKILL.md` > `references/`**。`references/` 中的任何描述永远无权豁免或推翻 `policies/`。

---

## 3. L2：清单契约 `workspace.toml` 规范

每个交付态 Workspace 根目录 **必须（MUST）**包含合法的 UTF-8 编码 `workspace.toml`，并通过 [`schemas/workspace-manifest.schema.json`](schemas/workspace-manifest.schema.json) 校验。

### 3.1 六大标准配置段

#### （1）`[workspace]` —— 身份与治理等级（必填）
- `id`（string, 必填）：全局唯一短横线标识（匹配 `^[a-z][a-z0-9-]{1,62}$`，如 `"uds-workspace"`）。
- `name`（string, 必填）：面向人类展示的名称。
- `version`（string, 必填）：Workspace 语义化版本号（如 `"1.0.0"`）。
- `spec_version`（string, 必填）：遵循的本规范版本，当前固定为 `"1.0"`。
- `profile`（string, 必填）：枚举值 `"L1-Lite"` | `"L2-Tool"` | `"L3-Governed"`。
- `domain` / `owners` / `description`：所属业务域、维护团队标识列表与功能简述。

#### （2）`[hosts]` —— 宿主兼容性与指令入口（必填）
- `supported`（string[], 必填）：声明验证通过的宿主类型，可选值 `"codex_app_server"`、`"codex_cli"`、`"claude_code"`、`"openclaw"`。
- `instructions`：固定声明 `{ default = "AGENTS.md", claude_code = "CLAUDE.md" }`。
- `skills_dirs`：固定声明 `[".agents/skills", ".claude/skills"]`。

#### （3）`[mounts]` —— 读写挂载边界声明（必填）
- `readonly`（string[], 必填）：该 Workspace 实际包含的所有只读顶层路径列表。
- `shared_rw`（object, 可选）：若启用跨运行沉淀目录，固定 `path = "shared"`，并显式声明隔离作用域 `scope = "project" | "tenant" | "workspace"` 及用途说明。
- `run_rw`（string, 必填）：固定为 `"runs"`。

#### （4）`[runtime]` —— 确定性工具运行时契约（`L2-Tool` 若含本地 CLI 及所有 `L3-Governed` 必填；`L1-Lite` 严禁配置）
- `entrypoint`（string）：主 CLI 相对路径（如 `"bin/uds-converter"`）。
- `windows_entrypoint`（string, 可选）：Windows 包装脚本路径（如 `"bin/uds-converter.cmd"`）。
- `kind`（string）：`"python_offline_wheels"` | `"native_binary"` | `"node_bundle"` | `"shell"`。
- `host_requirements`（object, 可选）：宿主需预装的基础运行时约束（如 `python = ">=3.12,<3.14"`；原生单文件二进制可为空对象）。
- `bootstrap_args`（string[], 必填）：平台预热或本地显式初始化参数，推荐 `["--bootstrap"]`。
- `doctor_args`（string[], 必填）：环境与依赖连通性预检参数，推荐 `["doctor"]`。

#### （5）`[capabilities]` 与 `[permissions]` —— 外部连接、凭据声明与动作门禁（`L2/L3` 必填，`L1` 可选）
- **零凭据与零内网地址硬编码原则**：Workspace 内严禁写入任何密钥值、Token 或环境强绑定的私有 IP/域名；所有外部依赖统一在此声明契约，由宿主注入：
  - `capabilities.network`：`mode = "none" | "allowlist"`；当为 `"allowlist"` 时必须列出逻辑出网目标或域名模式 `allowed_hosts`。`L1-Lite` 默认为 `"none"`。
  - `capabilities.secrets`：声明所需环境变量数组 `{ name, required, description }`（仅声明变量名如 `"JIRA_API_TOKEN"`，严禁出现默认值或真实密钥）。
  - `capabilities.mcp_servers`：声明依赖的 MCP 服务列表 `{ id, required, read_only_tools, mutating_tools, description }`。
  - `permissions.action_gates`（**`L2-Tool` 安全核心**）：
    - `auto_allow`：无外部写副作用的本地查询、解析、校验命令或只读 MCP 工具模式；
    - `require_approval`：**凡涉及外部系统变更（建单、写库、发消息、改远端状态）或不可逆动作的 CLI 子命令与 MCP 写工具模式，必须列入此数组**，由宿主 Harness 在执行前强制挂起并请求人类批准。

#### （6）`[governance]` —— 状态机与硬门禁协议声明（`L3-Governed` 必填，`L2-Tool` 可选）
- `status_file`（string）：固定为 `"status.json"`（位于 `runs/<run_id>/status.json`）。
- `hash_bound_approvals`（boolean）：`L3-Governed` **必须（MUST）**为 `true`，表示所有关键业务批准强制核验所审视图 `sha256`。
- `platform_enforced_gates`（boolean）：当设为 `true` 时，企业平台在托管模式下将禁止 Agent 模型在沙箱中自行调用 `restricted_subcommands` 所列的审批子命令，仅允许由平台后端在真实登录用户点击批准后代为调用。
- `restricted_subcommands`（string[], 可选）：仅允许人类/平台审批器执行的状态机子命令列表（例如 `["sources-approve", "joint-approve", "content-approve", "result-release"]`）。

---

## 4. L3：根指令与业务 Skills 规范

### 4.1 根指令（`AGENTS.md` / `CLAUDE.md`）薄路由准则

1. **职责限定**：`AGENTS.md` 是常驻上下文的顶层路由器，**应当（SHOULD）**控制在 **150 行以内**，仅包含：
   - Workspace 角色定位与治理等级声明；
   - 允许读写路径边界与安全红线（如禁止读取 `.runtime/`、禁止猜测缺失事实、禁止输出敏感客户原文等）；
   - “用户意图 / 当前阶段 → 对应运行态 Skill”的精确路由表；
   - 异常停止条件（如 `doctor` 返回码 `3` 或契约无法表达输入数据时的停机汇报要求）。
2. **禁止堆砌步骤细节**：具体 CLI 参数拼装、JSON Schema 字段说明、领域判断细则必须下沉至对应的 `.agents/skills/<skill>/SKILL.md` 或 `schemas/`，避免每轮对话白白消耗常驻上下文。
3. **跨宿主同源生成**：开发态仓库只维护一份根指令源模板；`workspace build` 构建期自动生成内容一致的 `AGENTS.md` 与 `CLAUDE.md`，**严禁（MUST NOT）**手工双份维护导致双端行为分叉。

### 4.2 业务 Skills 组织与编写规范

1. **单一主源与实体镜像**：开发态只在源目录维护运行态 Skills，构建期输出到 `.agents/skills/` 并以**普通实体文件复制**（非符号链接）同步至 `.claude/skills/`，确保在 Windows / macOS / Linux 下通过 `.zip` 分发时不会丢失软链。
2. **严禁混入开发态辅助 Skills**：开发期供程序员使用的辅助 Skills（如需求拷问 `grilling`、代码架构深化 `codebase-design`、提交审查等）**严禁（MUST NOT）**进入交付态 Workspace。
3. **高内聚切分原则**：
   - 在 `L3-Governed` 中，Skills 应当按业务里程碑或内聚职责切分（通常为 3～8 个运行态 Skills），且明确声明**“Skill 只负责生成结构化提案、向用户解释待确认项并调用确定性 CLI，不拥有状态迁移与门禁放行权”**。
   - 每个 `SKILL.md` 的 YAML Frontmatter `description` 必须将触发场景关键词前置（Front-loaded Context Pointer），准确描述何时加载该 Skill。

---

## 5. L4：确定性工具（`./bin/`）与状态治理契约

### 5.1 黑盒可执行与免手动安装引导

1. **统一调用路径**：Agent 与平台调用 Workspace 内置工具时，统一通过工作区相对路径 `./bin/<tool>`（Windows 下为 `.\bin\<tool>.cmd`）调用，不依赖宿主机全局 `PATH` 中预装该业务包。
2. **双模自引导契约（`--bootstrap`）**：
   - 对于 Python 技术栈（官方工具链优先支持），构建期将业务包 `.whl` 及全部纯运行时依赖离线轮子打包至 `.runtime/wheels/`，不包含 `src/` 源码。
   - **个人本地模式**：用户解压后首次由 Agent 执行 `./bin/<tool>` 任意命令时，入口脚本检测 `.runtime/venv` 未就绪，自动加文件锁并利用本地 `uv` 或 `python -m venv` 从 `.runtime/wheels/` 离线静默完成安装（零网络请求、对用户透明）。
   - **企业平台托管模式**：平台在首次注册/更新该 Workspace 镜像时，显式执行一次 `./bin/<tool> --bootstrap` 完成环境固化，随后即可将整个 `bin/` 与 `.runtime/` 作为 **100% OS 级只读卷**挂载给任意数量并发容器，彻底消除运行期并发初始化竞争与写权限需求。

### 5.2 必选内建子命令/旗标与退出码标准

所有 `./bin/<tool>` 主入口 **必须（MUST）**实现以下四个标准接口与统一退出码：

| 接口 | 作用与输出要求 |
| --- | --- |
| `--version` | 输出工具名与精确版本号（退出码 `0`） |
| `--help` | 输出可用子命令与参数说明（退出码 `0`） |
| `--bootstrap` | 幂等完成 `.runtime/` 本地运行时预热初始化（已就绪时秒级返回 `0`） |
| `doctor [--json]` | 检查本地基础运行时版本、`.runtime/` 完整性、`workspace.toml` 中 `required = true` 的环境变量是否已注入及必要的外部连通性；缺少配置时清晰列出缺失变量名但不打印任何敏感值 |

**统一退出码语义（Exit Codes）**：

| 退出码 | 语义分类 | Agent 与平台收到后的标准行为 |
| --- | --- | --- |
| `0` | **成功 / 校验通过** | 正常推进下一步或读取产出视图 |
| `1` | **业务规则或门禁阻断** | 属于预期的领域反馈（如草稿未通过多层校验、存在待人工确认项、`expected_sha256` 过期）；stdout/指定文件输出结构化 JSON 诊断（含错误码与字段定位），Agent 据此定向修复提案或向用户发起澄清 |
| `2` | **调用契约/格式错误** | CLI 参数错误或提交的 JSON 不符合 `schemas/` 定义；Agent 应核对 `--help` 与对应 Schema 修正调用格式，不得盲目重复同一错误命令 |
| `3` | **环境/连接不可用** | 运行时缺失、必需 Secret 未配置或外部依赖服务宕机；Agent **必须立即停止重试**，向用户或平台原样汇报缺失的环境前置条件 |

### 5.3 `L3-Governed` 状态机与所见即所批规则

1. **幂等与恢复**：每次改变状态的 CLI 调用应当携带唯一 `operation_id`，支持进程中断后安全重放或查询状态恢复，不产生重复副作用。
2. **所见即所批（What-You-See-Is-What-You-Approve）**：状态机生成待审视图（写入 `runs/<run_id>/views/`）时计算确定性 `sha256`；执行批准或基于该视图提交局部更正时，**必须（MUST）**传入 `--expected-sha256`，一旦底层源材料或候选已变更，状态机必须拒绝旧哈希批准（退出码 `1`）。
3. **自动失效传播**：当用户在后继阶段推翻或更正上游已批准决定时，状态机必须自动将受影响的下游阶段与产物标记为失效（Invalidated），要求重新通过相应校验与门禁后方可封存交付。

---

## 6. L5：运行沙箱 `runs/<run_id>/` 与平台交互协议

为使企业级 Agent 平台无需编写任何业务定制胶水代码即可为任意 Workspace 提供文件上传、进度展示、硬门禁审批卡片与结果下载能力，所有单次运行目录 `runs/<run_id>/` **必须（MUST）**遵循以下标准协议。

### 6.1 `runs/<run_id>/` 五槽位布局

```text
runs/<run_id>/
├── inputs/          # [只读输入槽] 用户上传或平台传入的原始输入文件（严禁原地修改或覆盖）
├── work/            # [内部工作槽] 中间转换产物、提案草稿、状态机事件账本（平台 UI 默认对终端用户折叠隐藏）
├── views/           # [人类审阅槽] 面向人类阅读或平台卡片渲染的结构化展示/待审视图（JSON / Markdown / HTML）
├── outputs/         # [正式交付槽] 最终合格可交付产物（平台监控该槽位自动生成交付物下载卡片）
└── status.json      # [状态协议槽] L3 必选、L2 可选的标准运行态与门禁描述符（原子写更新）
```

> **原子写入要求**：工具更新 `status.json` 时，**必须（MUST）**采用“先写同目录临时文件再原子替换（rename）”方式落盘，防止平台轮询或文件监听读到半截 JSON。

### 6.2 `status.json` 标准协议（对应 [`schemas/run-status.schema.json`](schemas/run-status.schema.json)）

```json
{
  "schema_version": "1.0",
  "workspace_id": "uds-workspace",
  "workspace_version": "1.0.0",
  "run_id": "run-20261130-001",
  "profile": "L3-Governed",
  "phase": "HC-02_JOINT_STRUCTURE_REVIEW",
  "state": "awaiting_approval",
  "updated_at": "2026-11-30T09:30:00Z",
  "summary": "DID 与 Service 联合结构映射候选已生成，共 2 个模块、3 项待确认说明，等待人工审核批准。",
  "pending_gate": {
    "gate_id": "HC-02",
    "gate_type": "milestone_approval",
    "title": "联合结构与字段归属审核",
    "description": "请核对 DID 与 Service 源表区域、行组层级及共享列归属摘要。",
    "view_path": "views/hc02-joint-review.json",
    "view_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "approval_action": {
      "argv": [
        "./bin/uds-converter",
        "extraction-workflow",
        "joint-approve",
        "--run-directory",
        "runs/run-20261130-001",
        "--expected-candidate-sha256",
        "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
        "--actor",
        "{platform.user_id}",
        "--decision-reference",
        "{platform.approval_id}",
        "--operation-id",
        "{platform.operation_id}"
      ]
    }
  },
  "deliverables": []
}
```

### 6.3 个人 CLI 与企业平台的双模协同机制

1. **个人本地 CLI 模式**：用户在终端聊天中阅读 Agent 对 `views/` 的汇总展示并明确回复确认后，由 Agent（或用户本人在终端）调用对应批准命令推进状态机。
2. **企业平台托管模式**：
   - 平台实时监听 `runs/<run_id>/status.json`；
   - 当 `state == "awaiting_approval"` 时，平台前端根据 `pending_gate.view_path` 渲染审核视图卡片与【批准 / 退回修改】按钮；
   - 若 `workspace.toml` 声明了 `platform_enforced_gates = true`，平台沙箱禁止大模型自身调用 `restricted_subcommands`，仅在真实登录用户点击【批准】后，由平台受信后端将 `{platform.user_id}`、`{platform.approval_id}`、`{platform.operation_id}` 替换为真实会话认证上下文并执行 `approval_action.argv`，随后唤醒 Agent 进入下一阶段。
   - 当 `state == "completed"`（或运行途中产出阶段正式交付物）时，平台依据 `deliverables` 数组（或 `L1-Lite` 下 `outputs/` 目录文件列表）直接向用户展示可下载产物并校验 `sha256`。

---

## 7. L6：构建、准入校验与版本生命周期

### 7.1 标准构建流程（`workspace build`）

每个 Agent 项目（`L2/L3` 及规范化的 `L1`）应当在开发态仓库提供确定性构建脚本或命令（如 `workspace build <target-dir>`），按白名单顺序执行：
1. 清空目标构建目录，拷贝或生成 `workspace.toml`；
2. 从单一指令源生成一致的 `AGENTS.md` 与 `CLAUDE.md`；
3. 将运行态 Skills 白名单拷贝至 `.agents/skills/`，并实体镜像复制至 `.claude/skills/`；
4. （`L2/L3`）编译业务工具 wheel / 二进制至 `.runtime/`、生成 `bin/` 包装器并拷贝运行态 `schemas/`；
5. 按单事实源规则拷入经裁剪的 `policies/`、`references/`、`templates/`；
6. 创建空的 `runs/`（及按需空的 `shared/`）槽位目录；
7. 自动串联执行 `workspace check <target-dir>`，任一门禁失败则构建报错退出。

### 7.2 版本兼容性与 `shared/` 演进约束

1. **双版本标识**：`workspace.toml` 同时携带 Workspace 自身业务版本 `workspace.version` 与规范协议版本 `workspace.spec_version`。平台挂载前先核对 `spec_version` 是否在平台支持矩阵内。
2. **`shared/` 沉淀资产不可变版本化**：写入 `shared/` 的跨运行复用资产（如已批准项目配置 Profile）**应当（SHOULD）**采用不可变版本号落盘，保留来源谱系，禁止静默原地覆盖历史已批准版本；Workspace 升级次版本时不得破坏既有 `shared/` 已批准资产的兼容读取或明确迁移提示。

---

## 附录 A：准入检查（`workspace check`）十项硬门禁核对表

任何交付态 Workspace 分发给同事或上架至企业 Agent 平台前，**必须（MUST）**全部通过以下 10 项自动化准入检查：

| 编号 | 检查项 | 适用等级 | 判定标准 |
| --- | --- | --- | --- |
| **CHK-01** | 清单 Schema 合规性 | 全部 | `workspace.toml` 存在且 100% 通过 `workspace-manifest.schema.json`（含等级条件约束）校验 |
| **CHK-02** | 零源码与开发制品泄漏 | 全部 | 不存在 `src/`、`tests/`、`.git/`、`__pycache__/`、`.pytest_cache/`、开发态 `policy-sources/` 等非运行态目录 |
| **CHK-03** | 零开发辅助 Skill 混入 | 全部 | `.agents/skills/` 中仅包含业务运行态 Skills，无开发期辅助 Skills 残留 |
| **CHK-04** | 零凭据与私密数据残留 | 全部 | 不存在 `.env`、私钥文件、硬编码 API Key/Token 特征串；`runs/` 初始为空（无测试遗留真实客户数据） |
| **CHK-05** | 跨宿主指令与 Skills 同源一致 | 全部 | `AGENTS.md` 与 `CLAUDE.md` 均存在且核心指令一致；`.agents/skills/` 与 `.claude/skills/` 文件树字节级一致且无符号链接 |
| **CHK-06** | 目录拓扑与挂载路径合法性 | 全部 | 顶层目录均属于标准白名单；`mounts.readonly` 声明路径真实存在且无越出根目录的相对路径或软链逃逸 |
| **CHK-07** | 单事实源与文档断链检查 | 全部 | Markdown 内部相对文件链接全部可达；`policies/` 与 `references/` 无同名重复母本拷贝 |
| **CHK-08** | 黑盒工具可执行与离线预热 | `L2` / `L3` | `runtime.entrypoint` 存在且有可执行权限；在禁网隔离环境下执行 `--bootstrap`、`<entrypoint> --version` 均返回退出码 `0` |
| **CHK-09** | 副作用动作门禁完整性 | `L2` / `L3` | 凡 `mcp_servers` 声明了非空 `mutating_tools` 或存在外部写能力，`permissions.action_gates.require_approval` 必须显式覆盖 |
| **CHK-10** | 强管控状态机契约完备性 | `L3` | `schemas/` 目录非空且 JSON Schema 语法合法；`governance.status_file == "status.json"` 且 `hash_bound_approvals == true` |
