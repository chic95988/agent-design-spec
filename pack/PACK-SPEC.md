# 企业级业务能力包设计规范（Capability Pack Specification v2.0）

> **规范编号**：`AGENT-PACK-SPEC-2.0`
>
> **状态**：正式基线（Active）
>
> **规范版本**：`2.0.0`（对应 `pack.toml` 中 `spec_version = "2.0"`）
>
> **适用范围**：企业内所有上架至企业级 Agent 平台（基于 `codex app-server` 内核）及分发至个人本地 Agent 客户端（`Codex CLI` / `Claude Code` / `OpenClaw`）的业务领域能力包（Capability Pack）。

---

## 目录

- [1. 设计目标、术语与三级治理模型](#1-设计目标术语与三级治理模型)
- [2. P1：纯只读目录拓扑与单事实源规范](#2-p1纯只读目录拓扑与单事实源规范)
- [3. P2：清单契约 `pack.toml` 规范](#3-p2清单契约-packtoml-规范)
- [4. P3：渐进式 Skills、专家子智能体与命名空间规范](#4-p3渐进式-skills专家子智能体与命名空间规范)
- [5. P4：确定性黑盒工具（`${PACK_ROOT}/bin/`）与状态治理契约](#5-p4确定性黑盒工具pack_rootbin与状态治理契约)
- [6. P5：构建流水线、十项准入硬门禁与版本演进](#6-p5构建流水线十项准入硬门禁与版本演进)

---

## 1. 设计目标、术语与三级治理模型

### 1.1 规范关键词约定

本文档中的规范性约束词采用 RFC 2119 语义：
- **必须（MUST） / 严禁（MUST NOT）**：绝对强制要求，违反即无法通过准入校验或平台拒绝上架。
- **应当（SHOULD） / 不应（SHOULD NOT）**：强烈推荐的标准做法；仅在有明确架构依据并在文档登记后方可豁免。
- **可选（MAY）**：按业务复杂度按需启用的能力槽位。

### 1.2 核心术语定义

- **业务能力包（Capability Pack，简称 Pack）**：业务团队向企业级 Agent 平台“能力商店”交付的**100% 纯只读、无状态**领域能力单元（`<id>-pack/` 或打包归档），封装领域技能、专家子智能体、确定性校验工具、规则基线与交互入口契约。
- **宿主运行底座（Host Harness）**：挂载并执行 Capability Pack 的外层运行环境，主力为**企业级 Agent 平台**（托管 `codex app-server` 长连接内核），同时兼容**个人级本地客户端**（`Codex CLI`、`Claude Code` 等）。
- **平台工作区与运行目录（Platform Workspace & Run Directory）**：由平台侧（或本地客户端当前工作目录）为单次任务动态开辟的可读写执行空间（通过环境变量 `${AGENT_RUN_DIR}` 注入，详见 [`../platform/PLATFORM-SPEC.md`](../platform/PLATFORM-SPEC.md)）。**能力包自身内部严禁包含任何运行态可写目录**。
- **动作门禁（Action Gate）**：由宿主在执行具有外部副作用的 CLI 子命令或 MCP 写工具前实施的实时拦截与人工授权机制。
- **里程碑哈希门禁（Milestone & Hash Gate）**：由 `L3-Governed` 确定性状态机实施的阶段推进锁，强制绑定人类所审阅视图的 `sha256` 摘要与真实审批人身份。

### 1.3 四条全局架构铁律（Global Invariants）

所有企业级 Capability Pack **必须（MUST）**遵守以下四条核心不变量：

1. **纯只读无状态包铁律**：交付态 Pack 是静态只读镜像，**严禁（MUST NOT）**在包内假设相对当前工作目录（`./`）或写入运行数据；所有工具定位统一通过 `${PACK_ROOT}` 寻址，所有单次运行读写统一指向宿主注入的 `${AGENT_RUN_DIR}`（及可选的跨运行共享卷 `${AGENT_SHARED_DIR}`）。
2. **开发态与交付态物理剥离（零业务明文源码）**：交付态 Pack **严禁（MUST NOT）**包含业务明文源码树（`src/`）、单元测试（`tests/`）、Git 历史（`.git/`）、开发辅助型 Skills 及已被提炼为结构化规则的自然语言母本。业务自身工具代码须编译为构建产物（如剥离 `.py` 源文件的字节码包或二进制）置于对 Agent 隐藏的 `.runtime/` 下，既防止 Agent 报错时盲翻业务源码浪费上下文 Token，也杜绝其窥探校验器内部实现。
3. **单层宿主推理原则**：交付态 Pack 内部代码与确定性工具 **严禁（MUST NOT）**私自直连任何外部 LLM API（不维护私有模型密钥与计费），也 **严禁（MUST NOT）**在工具内嵌套启动子 Agent 服务。一切语义推理统一由外层宿主承担。
4. **双宿主同源兼容（Platform ↔ Local CLI）**：同一份开发源经 `pack build` 产出的交付包，无需改动任何业务文件即可同时上架企业 Agent 平台商店，并在本地通过客户端插件机制（如 `Codex` 本地插件或 `claude --plugin-dir`）直接加载调试。

### 1.4 三级治理模型（Governance Profiles）

规范按业务风险与确定性要求定义三个标准治理等级，并与平台的**分级隔离执行模型**直接绑定：

| 治理维度 | `L1-Lite`（知识与 SOP 型） | `L2-Tool`（工具增强任务型） | `L3-Governed`（强状态机管控型） |
| --- | --- | --- | --- |
| **典型场景** | 需求澄清、技术方案评审、制度问答、标准文档撰写 | 故障日志诊断、跨系统工单处理、数据分析、配置生成与语法校验 | 车规/工程规范提取与用例生成、合规审计签核、财务核算、生产变更发布 |
| **平台执行模式** | **`inline_skill`（顶层内联）**：仅在顶层会话按需展开 `SKILL.md` | **默认 `delegated_agent`（隔离委托子线程）**：独立 `cwd`、独立沙箱与网络边界 | **强制 `delegated_agent`（隔离委托子线程）**：独立专家人设 + OS 级网络与命令封锁 |
| **流程编排权** | **Agent 决定**（按 Skill SOP 引导） | **Agent 决定**（动态组合调用本地工具或 MCP） | **`${PACK_ROOT}/bin/` 状态机独占**（Agent 仅在当前阶段槽位生成提案或解释） |
| **运行状态事实源** | 宿主会话状态 + `${AGENT_RUN_DIR}/outputs/` | 宿主会话日志 + 确定性校验器退出码（`0`） | **`${AGENT_RUN_DIR}/status.json` 与内部持久账本唯一权威** |
| **人工审批机制** | **软门禁**（Skill 对话确认） | **动作硬门禁（Action Gate）**：副作用命令/MCP 由宿主按 `require_approval` 实时挂起拦截 | **里程碑哈希硬门禁（Milestone & Hash Gate）**：`view_sha256` 所见即所批 + 平台按只读模板代执行 |

> [!IMPORTANT]
> **强制升级红线（定级判据）**：
> 1. 凡包含 `bin/` 本地可执行工具、声明 `secrets` 或连接 `mcp_servers`，**严禁（MUST NOT）**定为 `L1-Lite`，至少须定为 `L2-Tool`。
> 2. 凡业务存在“跨多阶段严格前置锁”、“上游修订须自动作废下游产物”或“合规要求留存人类对特定数据哈希的签批记录”，**必须（MUST）**定为 `L3-Governed`。

---

## 2. P1：纯只读目录拓扑与单事实源规范

### 2.1 交付态标准目录结构

所有交付态 `<id>-pack/` **必须（MUST）**遵循以下纯只读目录约定（标注“可选”的目录不使用时直接省略，严禁自创同义目录）：

```text
<id>-pack/
├── pack.toml                   # [必选] 能力包主契约清单（通过 pack-manifest.schema.json 校验）
├── README.md                   # [可选] 面向商店展示与人类阅读的说明文档（Agent 运行时不默认加载）
│
├── skills/                     # [必选] 标准 AAIF 业务技能目录（自动挂载于 <id>:<skill-name> 命名空间）
│   └── <skill-name>/
│       ├── SKILL.md            # YAML frontmatter (name, description) + 按需披露作业指令
│       └── references/         # [可选] 仅归属该单一 Skill 的私有参考资料
│
├── agents/                     # [delegated_agent 必选 / 可选] 领域专家子智能体指令与角色红线定义
│   └── <specialist>.md         # 替代原根目录常驻 AGENTS.md，仅在委托子线程内加载，零顶层上下文污染
│
├── commands/                   # [可选] 显式快捷命令提示模板（映射为 /<id>:<command>）
│   └── <command-name>.md
│
├── bin/                        # [L2 可选 / L3 必选] 语言无关的黑盒确定性 CLI 入口（POSIX + 可选 .cmd）
├── .runtime/                   # [L2/L3 可选] 离线依赖轮子/二进制及 --bootstrap 预热固化环境（对 Agent 隐藏）
├── schemas/                    # [L3 必选 / L2 推荐] 任务入口参数 Schema 与结构化提案/输出 JSON Schemas
│
├── policies/                   # [可选] 经单事实源裁剪的裁决性红线规则资产（含稳定编号如 POL-001）
├── references/                 # [可选] 跨多个 Skill 共享的纯事实查阅字典
├── templates/                  # [可选] 最终交付物模板（Excel/Word/Markdown）与默认配置样板
│
├── .codex-plugin/              # [构建期自动生成] 供本地 Codex 插件体系原生识别的薄适配清单
│   └── plugin.json
└── .claude-plugin/             # [构建期自动生成] 供本地 claude --plugin-dir 原生加载的薄适配清单
    └── plugin.json
```

### 2.2 `policies/` 与 `references/` 单事实源防冲突准则

1. **构建期单事实源裁剪**：凡已被提炼为 `policies/`（结构化规则）或固化进 `SKILL.md` 的上游原始制度/标准母本，**必须（MUST）**留在开发态源码仓（如 `policy-sources/`），**严禁（MUST NOT）**重复打入交付包。
2. **职责严格互斥**：
   - `policies/` 管“准不准/过不过”（具阻断或告警效力的裁决规则）；
   - `references/` 管“是什么/怎么查”（无裁决权的编码字典、术语表；仅单一 Skill 使用的资料须下沉至 `skills/<skill>/references/`）。
3. **禁止盲扫**：专家子智能体（`agents/*.md`）与 `SKILL.md` 必须通过显式路径指针（如 `${PACK_ROOT}/references/xxx.md`）按条件引导读取，严禁 Agent 无差别遍历整个目录。
4. **权威裁决优先级**：固定为 **`${PACK_ROOT}/bin/` 确定性校验器 > `policies/` > `SKILL.md` > `references/`**。

---

## 3. P2：清单契约 `pack.toml` 规范

每个交付态 Pack 根目录 **必须（MUST）**包含合法的 UTF-8 `pack.toml`，并通过 [`schemas/pack-manifest.schema.json`](schemas/pack-manifest.schema.json) 校验。

### 3.1 七大配置段说明

1. **`[pack]`（必填）**：声明全局唯一短横线 `id`（同时作为平台命名空间前缀 `<id>:`）、展示 `name`、语义化 `version`、`spec_version = "2.0"`、治理等级 `profile`、所属业务域 `domain`、`owners`、`tags` 与 `description`。
2. **`[hosts]`（必填）**：
   - `supported`：支持的宿主枚举列表（如 `["codex_app_server", "codex_cli", "claude_code"]`）；
   - `execution_mode`：`"inline_skill"`（`L1-Lite` 强制使用，顶层内联按需加载）或 `"delegated_agent"`（`L3-Governed` 强制使用，`L2-Tool` 默认推荐，平台拉起隔离委托子线程执行）；
   - `default_agent`：当 `execution_mode = "delegated_agent"` 时必填，指向如 `"agents/uds-specialist.md"`。
3. **`[[entrypoints]]`（可选，强烈推荐 `L2/L3` 配置）**：支撑“顶层自然语言对话 + 能力商店卡片表单 / `/命令`”双入口同源：
   - 声明业务动作 `id`、`name`、`description`、可选 `slash_command`（映射为 `/<pack.id>:<slash_command>`）；
   - `input_schema`：指向 `schemas/*.schema.json`，商店自动渲染参数表单，顶层 Agent 对话触发时亦按同一份 Schema 校验追问缺失字段，最终统一落盘至 `${AGENT_RUN_DIR}/inputs/params.json`；
   - `file_slots`：声明所需输入文件槽位（`slot`、`label`、`required`、`accept` 扩展名白名单、`multiple`）。
4. **`[storage]`（可选）**：若需跨单次运行沉淀复用资产（如已批准项目级基线配置），配置 `[storage.shared]` 声明 `enabled = true` 与隔离域 `scope = "project" | "tenant" | "pack"`，由平台在运行期分配并注入 `${AGENT_SHARED_DIR}`。
5. **`[runtime]`（`L3` 必填，`L2` 含本地工具时必填，`L1` 严禁配置）**：
   - 声明相对于 `${PACK_ROOT}` 的 `entrypoint`（如 `"bin/uds-converter"`）、`kind`：
     - **`"python_uv"`（推荐默认，适用于平台服务器可访问公网或企业镜像源）**：业务自身代码编译打包至 `.runtime/pkg/`（无 `src/` 明文），第三方开源依赖仅携带锁死版本与哈希的 `pyproject.toml` + `uv.lock`，由平台在上架原位 `--bootstrap` 阶段联网按服务器自身架构自动拉取固化（包体积仅几十 KB 且天然无跨 OS 二进制兼容问题），运行期沙箱仍严格按 `capabilities.network` 断网；
     - **`"python_offline_wheels"`（物理断网涉密机房可选模式）**：将全部第三方离线 `.whl` 一并打入 `.runtime/wheels/`，上架期亦全程禁网预热；
     - 以及 `"native_binary" | "node_bundle" | "shell"`；
   - `host_requirements`、`bootstrap_args` 与 `doctor_args`。
6. **`[capabilities]` 与 `[permissions]`（`L2/L3` 必填）**：
   - **零硬编码凭据与地址**：`capabilities.network`（`"none"` 或 `"allowlist"` + `allowed_hosts`）、`capabilities.secrets`（仅声明环境变量名与是否必填）、`capabilities.mcp_servers`（区分 `read_only_tools` 与 `mutating_tools`）；
   - `permissions.action_gates`：通过 `auto_allow` 与 `require_approval` 声明命令模式（统一使用 `${PACK_ROOT}/bin/...` 前缀）与 MCP 工具模式（`mcp:<server>:<tool>`）。
7. **`[governance]`（`L3-Governed` 必填）**：
   - 固定 `status_file = "status.json"`、`hash_bound_approvals = true`、`platform_enforced_gates = true`；
   - `restricted_subcommands`：列出沙箱内禁止大模型直接调用的审批/封存子命令；
   - **`[governance.gates.<gate_id>]`（声明式门禁动作模板）**：预先定义每个门禁的 `title`、`approve_argv`（及可选 `reject_argv`）参数数组模板，仅允许引用平台安全占位符（`${PACK_ROOT}`、`{run_dir}`、`{view_sha256}`、`{platform.user_id}`、`{platform.approval_id}`、`{platform.operation_id}`、`{platform.comment}`）。

---

## 4. P3：渐进式 Skills、专家子智能体与命名空间规范

### 4.1 彻底告别根目录常驻指令污染

在“单一顶层 Agent 挂载数十个业务能力包”的架构下，**交付包根目录严禁放置全局常驻的 `AGENTS.md` 或 `CLAUDE.md`**：
- **对于 `L1-Lite`（`inline_skill`）**：平台仅将 `skills/*/SKILL.md` 的 YAML Frontmatter（`name` + `description`）注册进顶层会话技能索引；仅当用户意图命中该技能时，才按需加载正文。
- **对于 `L2-Tool` / `L3-Governed`（`delegated_agent`）**：包专属的严密角色红线（如禁止猜测缺失事实、异常停机规则、状态机阶段路由表）统一写入 `agents/<specialist>.md`（控制在 150 行以内）。当顶层 Agent 或商店入口触发该包时，平台拉起独立的 `codex app-server` 委托子线程，将该文件作为子线程的 `developerInstructions` 精准注入。

### 4.2 自动命名空间隔离（Namespacing）

包作者在包内编写简短直观的目录名（如 `skills/extract/SKILL.md`、`commands/start.md`）；上架平台或导出本地插件时，宿主自动冠以 `<pack.id>:` 命名空间前缀（如技能标识 `uds:extract`、快捷指令 `/uds:start`），从机制上杜绝跨业务团队能力包命名冲突。

### 4.3 位置无关寻址铁律

在所有 `SKILL.md`、`agents/*.md` 与 `commands/*.md` 中，凡指引 Agent 调用包内工具或查阅包内静态资产，**必须（MUST）**使用环境变量 `${PACK_ROOT}`（本地 Claude 插件模式下等价映射 `${CLAUDE_PLUGIN_ROOT}`）：
- 正确示例：`调用 "${PACK_ROOT}/bin/uds-converter" status --run-dir "${AGENT_RUN_DIR}"`
- 错误示例（严禁）：`调用 ./bin/uds-converter --run-directory runs/run-001`

---

## 5. P4：确定性黑盒工具（`${PACK_ROOT}/bin/`）与状态治理契约

### 5.1 必选标准接口与运行目录解耦

所有 `runtime.entrypoint` 指定的可执行入口 **必须（MUST）**实现以下标准接口：

| 接口 / 参数 | 规范要求 |
| --- | --- |
| `--version` | 输出工具名与精确版本号，退出码 `0` |
| `--help` | 输出子命令与参数说明，退出码 `0` |
| `--bootstrap` | 幂等完成 `${PACK_ROOT}/.runtime/` 运行时环境预热（`python_uv` 模式下在平台上架期根据锁死哈希的 `uv.lock` 拉取第三方依赖并安装 `.runtime/pkg/` 业务产物；`python_offline_wheels` 模式下纯离线安装；已就绪时秒级返回 `0`）。**防移位要求**：`bin/<cli>` 外壳脚本必须通过自身相对路径动态定位解释器并以 `exec "$PACK_DIR/.runtime/venv/bin/python" -m <module> "$@"` 启动，严禁依赖 `venv/bin/` 下硬编码绝对路径 Shebang 的生成脚本 |
| `doctor [--json]` | 校验基础运行时版本、`.runtime/` 完整性、必填 `secrets` 环境变量是否就绪及必要连通性（严禁打印敏感值） |
| `--run-dir <path>` | 所有读写运行态数据的业务子命令必须支持 `--run-dir`（未显式传参时默认回退读取环境变量 `AGENT_RUN_DIR`） |

### 5.2 统一退出码语义（Exit Codes）

- **`0`（成功 / 校验通过）**：正常推进下一步或读取 `${AGENT_RUN_DIR}/views/` 视图。
- **`1`（业务规则或门禁阻断）**：预期的领域阻断（如多层校验未过、存在待确认项、`expected_sha256` 过期），输出结构化 JSON 诊断，Agent 据此修正提案或向用户发起澄清。
- **`2`（调用契约或 Schema 错误）**：命令行参数错误或输入 JSON 不符合 `schemas/`，Agent 须核对 `--help` 与 Schema 修正，严禁盲目原样重试。
- **`3`（环境或依赖不可用）**：基础运行时缺失、必填凭据未注入或外部服务不可达；Agent **必须立即停止重试**并向用户/平台原样汇报缺失前置条件。

### 5.3 `L3-Governed` 状态机三原则

1. **幂等与可恢复**：状态变更子命令支持传入 `--operation-id`，中断重放不产生重复副作用。
2. **所见即所批（What-You-See-Is-What-You-Approve）**：待审视图写入 `${AGENT_RUN_DIR}/views/` 时计算确定性 `view_sha256` 并同步更新 `${AGENT_RUN_DIR}/status.json`；门禁放行命令强制核验 `--expected-sha256`（或包定义的等效哈希参数），数据一经变动旧哈希立即失效（返回退出码 `1`）。
3. **自动失效传播**：上游阶段决定被推翻或修订时，状态机自动将受影响的下游阶段及已生成产物标记为失效（Invalidated），未经重审严禁封存交付。

---

## 6. P5：构建流水线、十项准入硬门禁与版本演进

### 6.1 标准构建流程（`pack build`）

业务团队在开发态源码仓执行 `pack build <output-dir>` 产出纯净交付包：
1. 校验并拷入 `pack.toml`；
2. 白名单拷入运行态 `skills/`、`agents/`、`commands/`（剔除一切开发期辅助 Skills）；
3. （`L2/L3`）将业务自身代码编译打包至 `.runtime/pkg/`（可选剥离 `.py` 仅留 `.pyc` 字节码，不留 `src/` 明文源码），生成 `bin/` 启动器与运行态 `schemas/`：
   - 默认 `python_uv` 模式：拷入 `pyproject.toml` 与锁死哈希的 `uv.lock`，免打包庞大第三方二进制轮子；
   - 可选 `python_offline_wheels`（纯离线机房）模式：按 `runtime.host_requirements.os` 将各目标平台架构的离线轮子一并打入 `.runtime/wheels/`；
4. 按单事实源规则拷入裁剪后的 `policies/`、`references/`、`templates/`；
5. 根据 `pack.toml` 自动生成 `.codex-plugin/plugin.json` 与 `.claude-plugin/plugin.json` 本地兼容清单（包含变量回退包装）；
6. 自动串联执行 `pack check <output-dir>`，全部通过后可打包为 `<id>-pack-<version>.zip`（或推送为 OCI Artifact）。

### 6.2 准入检查（`pack check`）十项硬门禁核对表

任何 Capability Pack 分发或上架企业 Agent 平台商店前，**必须（MUST）** 100% 通过以下自动化检查：

| 编号 | 检查项 | 适用等级 | 判定标准 |
| --- | --- | --- | --- |
| **CHK-01** | 清单 Schema 合规性 | 全部 | `pack.toml` 存在且通过 `pack-manifest.schema.json`（含等级条件约束）校验 |
| **CHK-02** | 纯只读无状态拓扑合规 | 全部 | 顶层目录均属标准白名单；包内**不存在** `runs/`、`shared/`、`AGENTS.md`、`CLAUDE.md` 或 `.agents/` 遗留目录 |
| **CHK-03** | 零源码与开发制品泄漏 | 全部 | 不存在 `src/`、`tests/`、`.git/`、`__pycache__/`、`node_modules/`（非 bundle）、`policy-sources/` 等开发态文件 |
| **CHK-04** | 零开发辅助 Skill 混入 | 全部 | `skills/` 下每个子目录均含合法 `SKILL.md` YAML 头，且无开发期辅助 Skills 混入 |
| **CHK-05** | 零凭据与私密数据残留 | 全部 | 不存在 `.env`、私钥文件、硬编码 API Key/Token 或内网私有 IP 硬编码 |
| **CHK-06** | 位置无关寻址与断链检查 | 全部 | `skills/`、`agents/`、`commands/` 内部文档链接可达，且无写死 `./bin/` 或 `./runs/` 的违规路径引用 |
| **CHK-07** | 入口与 Schema 完备性 | 全部 | `hosts.default_agent` 及 `entrypoints` 引用的 `skill`、`agent`、`input_schema` 文件均真实存在且 JSON Schema 语法合法 |
| **CHK-08** | 黑盒工具预热与环境可用性 | `L2` / `L3` | `runtime.entrypoint` 具可执行权限；`python_uv` 模式下存在合法 `uv.lock` 且原位执行 `--bootstrap`、`--version` 返回 `0`（若为 `python_offline_wheels` 模式，额外校验禁网预热与目标 OS `.whl` 覆盖） |
| **CHK-09** | 副作用动作门禁全覆盖 | `L2` / `L3` | 凡声明 `mutating_tools` 或受限写子命令，`permissions.action_gates.require_approval` 必须显式覆盖 |
| **CHK-10** | 声明式门禁模板安全性 | `L3` | `governance.gates` 非空，所有 `approve_argv` 首元素指向 `${PACK_ROOT}/bin/`，且仅使用规范白名单占位符 |
