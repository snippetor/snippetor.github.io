# 中心化研发工作流平台（一期 MVP）实施计划

> **项目目录**：`noya-arcflow/`  
> **技术栈**：全栈 TypeScript Monorepo（`pnpm` + React 19 / Vite / Tailwind + Fastify 5 / WebSocket + Drizzle ORM / PostgreSQL 16 + Zod）  
> **一期边界**：纯后台 Web 门禁审批（预留 IM 通知插槽）、优先适配**本地闲置主力机**执行池（含 `agy` / `gemini` / `cursor-agent` 统一适配与本地 `mock` 联调模式）、对接腾讯云 CNB（支持真实 Token 与本地 `mock` 双模式）。

---

## 一、轻量前后端技术选型

| 层级 | 选型 | 说明 |
| :--- | :--- | :--- |
| **Monorepo** | `pnpm` Workspace | 统一管理 `packages/shared`、`apps/api`、`apps/web`、`apps/worker` |
| **前端 (`apps/web`)** | React 19 + Vite 6 + TypeScript + Tailwind CSS v4 + React Router + TanStack Query + `@monaco-editor/react` | 零重型 UI 框架包袱，打包为纯静态资源；内置轻量在线文件编辑器与实时日志流面板 |
| **后端 (`apps/api`)** | Node.js 22 + Fastify 5 + `@fastify/websocket` + `@fastify/cookie` + Drizzle ORM + PostgreSQL 16 | 单进程极轻（`<200MB` 内存），原生双路 WebSocket，一库同时支撑业务数据与 `FOR UPDATE SKIP LOCKED` 原子任务调度 |
| **共享契约 (`packages/shared`)** | Zod + TypeScript | API DTO、WS 协议、工作流/插件 YAML Schema、RBAC 角色矩阵、`master` + `channel/*` Git 分支校验规则四端唯一真源 |
| **执行探针 (`apps/worker`)** | Node.js 22 + TypeScript | 主动出向连云端 `/ws/worker` 注册/心跳/续租、轻重双槽位、`git worktree` 隔离、`AgentAdapter`（`agy`/`gemini`/`cursor`/`mock`）与插件运行器 |
| **自身规范与门禁** | `AGENTS.md` + `scripts/check.mjs` | 平台自身即作为全栈规范模板样板工程，交付必跑 `pnpm check` |

---

## 二、项目目录规划

```text
noya-arcflow/
├── AGENTS.md                        # 平台自身开发宪章（<150行）
├── package.json                     # 根脚本：dev / build / check / test / db:migrate
├── pnpm-workspace.yaml
├── packages/
│   └── shared/                      # 【四端共享契约与校验器】
│       └── src/
│           ├── schemas/             # 项目、工作流、节点、任务、门禁、插件、WS 协议 Zod Schema
│           ├── constants/           # 5 大角色 RBAC 权限矩阵、状态枚举、默认渠道代号
│           └── validators/          # Git 分支正则 (master/feat/fix/art/channel/hotfix)、Commit 与渠道隔离校验
├── apps/
│   ├── api/                         # 【云端中心管理后台】Fastify + Drizzle + Postgres
│   │   └── src/
│   │       ├── config/              # 环境变量 Zod 启动期强校验
│   │       ├── db/                  # Drizzle Schema（核心表）+ 时间戳 SQL 迁移 + Seed 初始化
│   │       ├── middlewares/         # JWT Cookie 鉴权 + 项目级 RBAC 角色守卫
│   │       ├── routes/              # auth / projects / workflows / gates / nodes / plugins / files / audit
│   │       ├── services/
│   │       │   ├── cnb.service.ts           # CNB OpenAPI 封装（real / mock 双模式）
│   │       │   ├── workflow.service.ts      # 多工作流状态机、并发互斥、分支接力锁、纯后台门禁审批
│   │       │   ├── scheduler.service.ts     # 节点心跳、双槽位、原子抢单、60s 租约回收、2 次失败熔断
│   │       │   ├── plugin.service.ts        # 插件注册表、工作流管道编排与权限检查
│   │       │   └── audit.service.ts         # 审计事件写入与聚合统计
│   │       └── ws/
│   │           └── hub.ts                   # 双通道 WS：/ws/worker (节点通信) & /ws/ui (前端实时推送)
│   ├── web/                         # 【前端管理门户】React + Vite + Tailwind + Monaco
│   │   └── src/
│   │       ├── pages/
│   │       │   ├── LoginPage.tsx            # 账号登录（预置默认管理员以便一期直接上手）
│   │       │   ├── ProjectsPage.tsx         # ① 项目列表 + 一键立项（选模板、配渠道、自动调 CNB 建仓）
│   │       │   ├── WorkflowsPage.tsx        # ② 多工作流看板 + 实时流式日志 + 纯后台门禁审批/豁免弹窗
│   │       │   ├── WorkspacePage.tsx        # ③ Monaco 在线轻编辑 + PSD 美术资产上传预览与 final 确认
│   │       │   ├── NodesPage.tsx            # ④ 执行节点调度台（心跳/双槽位/一键 Drain 排空/调权重）
│   │       │   └── GovernancePage.tsx       # ⑤ 成员 RBAC 权限分配 + 插件注册表 + 审计日志
│   │       └── components/                  # 侧边栏布局、实时日志终端面板、审批弹窗、状态标签
│   └── worker/                      # 【本地主力机执行探针】
│       └── src/
│           ├── client.ts                    # 主动连 /ws/worker，15s 心跳、拉任务、续租、实时上报事件流
│           ├── agent-adapter.ts             # 统一适配 agy / gemini / cursor-agent 无头流式调用（含 mock）
│           ├── worktree.ts                  # 裸仓库缓存 + 独立 git worktree 隔离与清理
│           ├── plugin-runner.ts             # 工作流插件执行器 + Plugin-to-MCP Bridge 骨架
│           └── mcp-bridge.ts                # 将 ai_tool:true 的公共插件暴露为标准 MCP Server
├── templates/
│   └── project-starter/             # 随平台内置的示范模板（含 .workflows/*.yaml、config/channels/、AGENTS.md）
├── deploy/
│   ├── cloud/docker-compose.yml     # 云端一键部署（Caddy/Nginx + API + Postgres）
│   └── worker/docker-compose.yml    # 本地闲置主力机一键部署（Worker + 可选 AI Gateway）
└── scripts/
    └── check.mjs                    # 零依赖 L3 统一门禁脚本（骨架、分支、文件体积、构建与单测）
```

---

## 三、数据库核心表设计（PostgreSQL + Drizzle）

| 表名 | 核心职责与关键字段 |
| :--- | :--- |
| **`users`** | 平台用户（`id`、`username`、`password_hash`、`display_name`、`is_super_admin`） |
| **`blueprints`** | 全栈项目模板（`id`、`name`、`version`、`cnb_repo_url`、`default_workflows`、`default_channels`） |
| **`projects`** | 项目实例（`id`、`slug`、`name`、`blueprint_id`、`cnb_repo_path`、`channels[]`、`default_engine`、`default_node_labels`） |
| **`project_members`** | 项目级 RBAC 权限（`project_id`、`user_id`、`roles[]`：`pm/art/dev/qa/admin`） |
| **`worker_nodes`** | 执行节点池（`node_id`、`name`、`token_hash`、`status: online\|draining\|offline`、`priority`、`labels[]`、`light_max/used`、`heavy_max/used`、`last_heartbeat`） |
| **`workflow_runs`** | 工作流实例（`id`、`project_id`、`workflow_id: feature-dev\|asset-sync\|prod-release\|hotfix-rollback`、`channel`、`branch`、`concurrency_key`、`branch_lock`、`current_stage`、`status`） |
| **`stage_tasks`** | 阶段执行任务（`id`、`run_id`、`stage_id`、`required_labels[]`、`slot_type: light\|heavy`、`mutex_key`、`affinity_node`、`assigned_node_id`、`engine`、`conversation_id`、`lease_expires_at`、`retry_count`、`status`、`logs_summary`） |
| **`gate_decisions`** | 纯后台门禁审批记录（`id`、`run_id`、`gate: G1\|G2\|G3`、`decision: pass\|concerns\|fail\|waived`、`approver_id`、`waive_reason`、`evidence_path`、`created_at`） |
| **`plugins`** | 插件注册表（`id`、`version`、`runtime`、`modes`：`workflow_step/ai_tool`、`slot_type`、`required_labels`、`permissions`、`input_schema`、`enabled`） |
| **`audit_events`** | 全链路只追加审计事件（`ts`、`project_id`、`run_id`、`actor`、`action`、`status`、`payload`） |

---

## 四、分步实施计划

### Step 1：初始化 Monorepo、共享契约与规范底座
* 初始化根目录 `pnpm-workspace.yaml`、`tsconfig.base.json`、`AGENTS.md` 与 `scripts/check.mjs`。
* 实现 `packages/shared`：
  * 所有核心 Zod Schema（项目、工作流、节点、任务、门禁、插件、WS 消息）；
  * 5 大角色 RBAC 权限矩阵与权限检查工具函数；
  * Git 分支命名校验器（`master`、`feat/*`、`fix/*`、`art/*`、`chore/*`、`channel/*`、`hotfix/*`）、渠道代号与单文件体积门禁规则。
* 生成 `templates/project-starter/` 标准模板（含 `.workflows/` 四条示范工作流 YAML 与 `config/channels/` 示例）。

### Step 2：搭建云端中心后台（`apps/api`）
* 完成 Drizzle Schema、时间戳迁移脚本与默认初始化 Seed（自动建默认管理员、默认全栈模板、6 个常用内置插件定义）。
* 实现核心 REST 接口与中间件：
  * 账号登录（JWT + HttpOnly Cookie）与项目级 RBAC 权限校验；
  * 项目管理 + `CnbService`（支持配置 `CNB_TOKEN` 调真实 `api.cnb.cool`，未配置时自动降级 `mock` 模式便于本地直接体验）；
  * 多工作流引擎（`feature-dev` / `asset-sync` / `prod-release` / `hotfix-rollback` 并发控制 + 分支接力锁）与**纯后台门禁审批**（G1/G2/G3 审批、2~3 人互审校验、`waived` 强制填写豁免理由并写审计）；
  * 调度引擎（`worker_nodes` 注册/心跳、轻重双槽位、Postgres `FOR UPDATE SKIP LOCKED` 原子抢单、`mutex_key` 互斥、60s 租约超时自动回收、2 次失败自动熔断）；
  * 在线轻编辑文件读写接口 & PSD 资产清单管理接口；
  * 插件注册表 CRUD 与工作流步骤编排。
* 实现双通道 WebSocket Hub（`/ws/worker` 接本地节点长连接与流式日志；`/ws/ui` 向前端实时广播看板与终端日志）。

### Step 3：搭建轻量前端管理门户（`apps/web`）
* 初始化 React 19 + Vite + Tailwind CSS v4 极简清爽后台（支持深浅色自适应）。
* 实现 5 大核心页面：
  1. **项目中心**：项目卡片、渠道标签、一键立项弹窗（选模板/渠道/默认引擎）。
  2. **工作流与审批台**：多工作流实例列表、阶段进度条、**纯后台门禁审批卡片（通过 / 关注 / 打回 / 豁免并填理由）**、点击任务打开**实时 WebSocket 日志流面板**。
  3. **轻编辑与美术台**：文件树 + **Monaco Editor** 在线改配置/Spec 一键提交；PSD 美术资产上传列表与 `draft → final` 一键确认。
  4. **执行节点池**：实时展示各节点心跳状态、`light/heavy` 槽位进度条、支持一键切换 `online / draining / offline` 与调整优先级权重。
  5. **权限与插件中心**：成员多角色分配（1~3 人兼岗灵活配）、公共插件启用/禁用（展示 `workflow_step` 与 `ai_tool` 挂载标签）、全链路审计日志查询。

### Step 4：搭建本地执行探针（`apps/worker`）与部署编排
* 实现 `apps/worker`：
  * 主动出向连 `/ws/worker`，每 15 秒报心跳与槽位，自动拉单、续租与日志流上报；
  * 实现 `AgentAdapter`：统一封装 `agy -p`、`gemini -p`、`cursor-agent -p` 无头 `--output-format stream-json` 调用，同时内置 `mock` 演示引擎（方便本地无外网 Key 时完整跑通端到端流式演示）；
  * 实现 `git worktree` 隔离管理、基础插件执行器及 `Plugin-to-MCP Bridge` 骨架。
* 编写 `deploy/cloud/docker-compose.yml`（Postgres + API + 前端静态托管）与 `deploy/worker/docker-compose.yml`。

---

## 五、验证与交付标准

执行完毕后将自动跑通以下验证，全部通过才算一期交付完成：

1. **静态与门禁验证**：运行 `pnpm check`（全仓 TypeScript `tsc --noEmit` + `packages/shared` 单元测试 + `scripts/check.mjs` 门禁全绿）。
2. **构建验证**：`apps/web`、`apps/api`、`apps/worker` 全部生产构建通过。
3. **端到端联调实测**（启动本地 Postgres + API + Web + Worker）：
   * 登录后台 → 一键新建项目（带 `master` + `channel/wx`、`channel/dy`）；
   * 启动本地 Worker 探针 → 节点池页面实时显示 `online` 心跳与双槽位；
   * 发起一条 `feature-dev` 工作流 → 纯后台完成 G1 审批 → Worker 自动抢单并实时推送流式日志到前端 → 测试后台一键 `draining` 排空与恢复；
   * 发起一条 `prod-release` 渠道发布流 → 验证同渠道单实例互斥 + G3 纯后台审批与 `waived` 豁免审计落盘；
   * 在 Monaco 在线编辑页修改配置文件并保存提交。

---

> [!NOTE]
> 请审阅以上计划。如有任何想调整的地方（例如数据库想先用 SQLite 零依赖启动还是直接上 PostgreSQL、或者默认预置的渠道代号清单），告诉我即可；确认没问题就可以直接点击开始执行！
