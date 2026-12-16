# 企业级 Agent 平台挂载与运行态交互规范（Platform Specification v2.0）

> **规范编号**：`AGENT-PLATFORM-SPEC-2.0`
>
> **状态**：正式基线（Active）
>
> **规范版本**：`2.0.0`
>
> **适用范围**：定义企业级 Agent 平台（`agent-platform`，基于 `codex app-server` 长连接内核）如何托管、隔离挂载并协同执行遵循 [`AGENT-PACK-SPEC-2.0`](../pack/PACK-SPEC.md) 的业务能力包。

---

## 目录

- [1. R1：顶层体验合一与分级隔离执行模型](#1-r1顶层体验合一与分级隔离执行模型)
- [2. R2：运行态文件系统、卷挂载与环境变量契约](#2-r2运行态文件系统卷挂载与环境变量契约)
- [3. R3：受控 `status.json` 协议与通用视图卡片渲染](#3-r3受控-statusjson-协议与通用视图卡片渲染)
- [4. R4：双轨门禁拦截与受信代执行引擎](#4-r4双轨门禁拦截与受信代执行引擎)
- [5. R5：能力包商店生命周期、凭据注入与多租户治理](#5-r5能力包商店生命周期凭据注入与多租户治理)

---

## 1. R1：顶层体验合一与分级隔离执行模型

平台的核心设计哲学是 **“面向用户交互合一，面向底层执行隔离”**——终端员工无需关心底层有多少个容器或线程，平台根据能力包的 `hosts.execution_mode` 自动实施两级调度：

```mermaid
flowchart LR
    U["企业员工<br/>(统一对话窗 / 商店快捷表单)"] --> ORCH["顶层入口会话 (Root Thread)<br/>codex app-server"]
    ORCH -->|"命中 L1-Lite (inline_skill)"| L1["当前会话渐进展开 SKILL.md<br/>零切换开销"]
    ORCH -->|"触发 L2-Tool / L3-Governed"| DEL["隔离委托子线程 (Delegated Thread)<br/>关联 parentTurnId / rootTurnId"]
    STORE["商店卡片 / /pack:cmd 填参"] --> DEL
    DEL --> RUN["独占运行沙箱 ${AGENT_RUN_DIR}<br/>加载 agents/<specialist>.md + 专属 SandboxPolicy"]
    RUN -->|"流式事件 / 门禁卡片 / 交付物"| U
```

### 1.1 双入口同源触发协议

1. **统一顶层对话触发**：
   - 顶层入口会话（Root Thread）常驻上下文**仅注入当前租户/用户已启用能力包的轻量目录索引**（`pack.id`、`name`、`description`、`entrypoints` 摘要）及 `L1-Lite` 技能摘要，绝不全量拼接各包的专家指令或详细规则。
   - 当用户自然语言请求匹配某 `L2/L3` 能力包的 `entrypoint` 时，顶层 Agent 对照其 `input_schema` 与 `file_slots` 检查必填项；若有缺失则在对话中追问补齐，齐备后调用平台内置编排工具创建受控 Run 并启动委托子线程。
2. **能力商店卡片 / `/<pack_id>:<cmd>` 快捷触发**：
   - 前端直接读取 `pack.toml` 的 `[[entrypoints]]`、`input_schema` 与 `file_slots` 动态渲染结构化任务发起抽屉；
   - 用户提交参数与文件后，平台直接创建受控 Run 并启动委托子线程，同时将该任务卡片同步锚定至用户当前对话流与任务看板。

### 1.2 `codex app-server` 委托子线程（Delegated Thread）映射契约

当平台为 `L2-Tool` 或 `L3-Governed` 能力包启动委托执行时，通过 `codex app-server` JSON-RPC v2 协议精确注入以下边界：
- **`ThreadStartParams`**：
  - `cwd`：设为平台分配的 `${AGENT_RUN_DIR}` 绝对路径；
  - `developerInstructions`：注入 `${PACK_ROOT}/<hosts.default_agent>` 内容及运行环境变量提示；
  - `config`：仅挂载该能力包声明的受控 `mcp_servers` 代理端点，不继承其他能力包的连接器；
- **`TurnStartParams`**：
  - `parentTurnId` / `rootTurnId`：绑定发起本次委托的顶层对话轮次 ID，实现全链路审计与成本归集；
  - `disabledPluginIds`：屏蔽当前任务无关的其他插件，确保最小权限面；
  - `sandboxPolicy`：映射为 `{ type: "workspaceWrite", writableRoots: [AGENT_RUN_DIR, ...(AGENT_SHARED_DIR ? [AGENT_SHARED_DIR] : [])], networkAccess: capabilities.network.mode !== "none" }`（Linux 生产部署叠加 OS 级 `bwrap` / 容器挂载与域名白名单网关）。

---

## 2. R2：运行态文件系统、卷挂载与环境变量契约

### 2.1 平台多租户存储与卷挂载拓扑

所有运行态与沉淀态数据 100% 归属平台管理，按租户（`tenant_id`）物理隔离：

```text
/var/lib/agent-platform/
├── packs/<pack_id>/<version>/              # [OS 级只读共享镜像卷] -> 注入为 ${PACK_ROOT}
│   ├── pack.toml
│   ├── skills/ · agents/ · schemas/ · policies/ · references/ · templates/
│   └── bin/ · .runtime/                    # 上架期已完成 --bootstrap 预热固化，运行期 100% 只读
│
└── tenants/<tenant_id>/
    ├── shared/<scope_key>/<pack_id>/       # [按需受控读写卷] 当 storage.shared.enabled = true 时直接挂入 writableRoots -> ${AGENT_SHARED_DIR}
    │                                       #   并发契约：平台不介入运行期锁，由能力包工具按不可变版本号命名 + 原子 rename/文件锁保证多任务并发写安全
    └── runs/<run_id>/                      # [单任务独占工作目录 CWD] -> ${AGENT_RUN_DIR}
        ├── inputs/                         # [OS 级只读子挂载] 用户上传文件与结构化参数
        │   ├── params.json                 # 符合 entrypoint.input_schema 的校验后参数
        │   ├── manifest.json               # 输入文件槽位映射与原始文件名、sha256 清单
        │   └── <slot_name>/...             # 按 file_slots 归档的原始输入文件（防 Agent 原地篡改）
        ├── work/                           # [读写] 中间转换产物、提案草稿、状态机持久账本（前端默认折叠）
        ├── views/                          # [读写] 供前端审批卡片与阶段摘要直接渲染的视图（JSON / MD / HTML）
        ├── outputs/                        # [读写] 最终合格交付物（完成后校验 sha256 并归入企业文件资产库）
        └── status.json                     # [读写 · 原子替换] 符合 run-status.schema.json 的运行态描述符
```

### 2.2 标准运行期环境变量注入表

平台启动委托子线程及执行门禁命令时，**必须（MUST）**清空宿主机敏感环境变量（如平台数据库密码、主密钥），仅按白名单注入：

| 环境变量名 | 注入值说明 |
| --- | --- |
| `PACK_ROOT` | 当前激活能力包只读镜像目录的绝对路径（同时兼容注入同值 `CLAUDE_PLUGIN_ROOT`） |
| `AGENT_RUN_DIR` | 当前单次运行沙箱 `runs/<run_id>` 的绝对路径（与子线程 `cwd` 一致） |
| `AGENT_SHARED_DIR` | 若 `storage.shared.enabled == true`，按 `project`/`tenant`/`pack` 作用域解析后的持久化目录绝对路径 |
| `AGENT_RUN_ID` | 全局唯一运行标识 `run_id` |
| `AGENT_TENANT_ID` | 当前多租户标识 `tenant_id`（强制数据库与存储层 `TenantContext` 过滤） |
| `<SECRET_NAME>` | 管理员在平台安全凭据库中为当前租户配置的、该包 `capabilities.secrets` 声明的密钥或网关令牌 |

---

## 3. R3：受控 `status.json` 协议与通用视图卡片渲染

### 3.1 零裸命令注入的 `status.json` 标准实例

工具更新 `${AGENT_RUN_DIR}/status.json` 时 **必须（MUST）**采用同目录临时文件 + `rename` 原子替换写入，并严格遵循 [`schemas/run-status.schema.json`](schemas/run-status.schema.json)：

```json
{
  "schema_version": "2.0",
  "pack_id": "uds",
  "pack_version": "2.0.0",
  "run_id": "run-20261206-001",
  "profile": "L3-Governed",
  "phase": "HC-02_JOINT_STRUCTURE_REVIEW",
  "state": "awaiting_approval",
  "updated_at": "2026-12-06T12:00:00Z",
  "summary": "DID 与 Service 联合结构映射候选已生成，共 2 个模块、3 项待确认说明，等待人工审核批准。",
  "pending_gate": {
    "gate_id": "HC-02",
    "gate_type": "milestone_approval",
    "title": "联合结构与字段归属审核",
    "description": "请核对 DID 与 Service 源表区域、行组层级及共享列归属摘要。",
    "view_path": "views/hc02-joint-review.json",
    "view_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
  },
  "deliverables": []
}
```

### 3.2 平台通用 UI 卡片零定制渲染规则

平台前端无需为任何特定业务能力包编写专用页面代码，统一按以下协议渲染：
1. **阶段进度条与摘要**：实时监听 `status.json`（文件监听 `fs.watch`），展示 `phase`、`state` 与 `summary`，若存在 `diagnostics` 则按 `info/warning/error` 分级高亮。
2. **待审视图渲染（`pending_gate.view_path`）**：
   - `.md`：安全渲染 GFM Markdown 与表格；
   - `.json`：优先匹配通用结构化对比/表格视图，支持展开原始字段定位；
   - `.html`：在无同源权限的隔离 `sandbox=""` iframe 中只读渲染。
3. **正式交付物归档（`deliverables`）**：当 `deliverables` 非空或 `state == "completed"` 时，平台后端逐一核对 `${AGENT_RUN_DIR}/outputs/...` 实际文件的 `sha256` 与声明值一致后，自动归档至租户资产库并生成可下载交付物卡片。

---

## 4. R4：双轨门禁拦截与受信代执行引擎

平台同时运行两套互补的确定性安全门禁，全部记录进不可篡改的企业审计账本（含 `tenant_id`、`user_id`、`run_id`、`pack_id`、命令/视图摘要与时间戳）：

### 4.1 轨道 A：实时动作门禁（Action Gate — 面向 `L2-Tool` 与 `L3-Governed`）

对接 `codex app-server` 的 `item/commandExecution/requestApproval` 与 MCP 写工具网关：
1. **第一优先级：受限子命令硬阻断（防模型越权自批）**
   若 `pack.toml` 声明了 `platform_enforced_gates = true`，且待执行命令命中 `restricted_subcommands`，平台直接向 `codex app-server` 返回拒绝（Deny），告知 Agent：“该里程碑门禁仅允许人类审批人在平台界面点击放行，请等待用户审批。”
2. **第二优先级：`auto_allow` 白名单秒级放行**
   若命令/MCP 工具匹配 `permissions.action_gates.auto_allow` 且未越出路径边界，平台毫秒级自动批准继续执行。
3. **第三优先级：`require_approval` 及未声明副作用操作挂起**
   其余写操作或高危命令一律挂起当前 JSON-RPC 回调，向前端对话流推送【动作授权确认卡】；待具备权限的用户点击【允许】或【拒绝】后，再回调 `codex app-server` 恢复执行。

### 4.2 轨道 B：里程碑哈希门禁（Milestone & Hash Gate — 面向 `L3-Governed`）

当平台监听到 `status.json` 进入 `state == "awaiting_approval"` 时：
1. **前置合法性校验**：验证 `pending_gate.gate_id` 存在于只读 `pack.toml` 的 `[governance.gates]` 中，且 `pending_gate.view_path` 文件真实存在（防止路径穿越逃逸）。
2. **人类审阅点击【批准】或【退回修改】**：前端将当前用户所见视图的 `view_sha256` 连同审批意见提交给平台后端。
3. **受信后端拼装执行**：
   - 平台后端读取**只读镜像区** `pack.toml` 中 `governance.gates.<gate_id>.approve_argv`（或 `reject_argv`）模板；
   - 安全替换受控占位符（`${PACK_ROOT}`、`{run_dir}` → `${AGENT_RUN_DIR}`、`{view_sha256}` → 前端确认哈希、`{platform.user_id}` → SSO 认证真实用户 ID、`{platform.approval_id}`、`{platform.operation_id}`、`{platform.comment}`）；
   - 由平台受信执行器直接以子进程（不经 shell 字符串拼接，直接 `execFile` 传参防注入）调用该 CLI 命令；
   - 若退出码为 `0`，写入企业审批审计表，并调用 `codex app-server` 的 `turn/start` 唤醒该委托子线程进入下一阶段；若退出码为 `1`（如底层数据已被改动导致哈希不匹配），向前端提示视图已过期需刷新重审。

---

## 5. R5：能力包商店生命周期、凭据注入与多租户治理

1. **静态预检与两阶段网络隔离的原位预热上架（In-Place Bootstrap）**：
   - 管理员上传 `<id>-pack-<version>.zip` 后，平台先在不执行任何包内代码的前提下静态校验 `pack.toml` 与 CHK-01～CHK-07（包括确认无 `src/` 明文业务源码泄漏）；
   - 为彻底规避虚拟环境创建后因目录 `mv` 移动导致的绝对路径失效，平台直接将包解压至**最终目标路径** `/var/lib/agent-platform/packs/<id>/<version>/`（数据库版本状态先标记为 `bootstrapping`，对用户不可见），原位执行一次 `${PACK_ROOT}/<entrypoint> --bootstrap` 与 `--version`（CHK-08）：
     - **阶段 A（上架安装期网络策略）**：当 `runtime.kind == "python_uv"` 时，允许预热子进程访问公网包源（或企业指定 PyPI 镜像源）按 `uv.lock` 锁死的 `sha256` 拉取匹配当前服务器架构的第三方二进制依赖（可共享宿主机只读 `UV_CACHE_DIR` 加速），并安装 `.runtime/pkg/` 下的本地业务构建包；当 `runtime.kind == "python_offline_wheels"` 时全程禁网预热；
     - **阶段 B（日常任务运行期网络策略）**：一旦预热成功，平台**递归锁死该包目录为 OS 只读权限**并将状态原子切换为 `ready`；此后任何员工运行该能力包时，沙箱网络严格按 `capabilities.network.mode`（如 `"none"` 完全断网）执行，确保客户数据零外泄。若预热失败则直接清理该目标目录并返回详细诊断。
2. **租户级启用、凭据绑定与环境体检（`doctor`）**：
   - 每个租户可按团队/角色独立启用特定版本的 Capability Pack；
   - 若包声明了 `capabilities.secrets` 或 `mcp_servers`，平台管理后台自动根据清单生成配置表单，加密存储凭据，并在启用前自动运行 `${PACK_ROOT}/<entrypoint> doctor --json` 验证就绪状态。
3. **灰度升级与历史 Run 版本钉死（Version Pinning）**：
   - 新建 Run 默认使用当前租户激活的 Pack 版本，并在数据库记录 `pack_version`；
   - 正在运行或处于 `awaiting_approval` 挂起态的历史 Run **必须（MUST）**继续挂载其创建时的原 `pack_version` 只读镜像直至完结，确保长周期审批流程不因商店发布新版本而发生状态机兼容性断裂。
