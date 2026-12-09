# 中心化全链路自动化研发工作流平台：建设指导手册

> **适用对象**：1~3 人研发组（全栈或前后端/客户端轻分工）、多项目并行交付的小型研发/产品/游戏团队  
> **核心目标**：建立一套**中心化管控、模板化起盘、契约化交接、自动化门禁**的研发工作流平台，将**策划、美术、开发、测试、部署**串成高复用、低返工的标准化流水线。

---

## 一、建设背景与核心定位

在“1~3 人研发组 + 多项目并行 + AI 深度参与开发”的模式下，团队往往面临四个系统性瓶颈：

1. **规范形同虚设**：文档和 Prompt 写了很多，但缺少强制校验手段，一赶进度就变形。
2. **跨角色交接失真**：策划需求口语化、美术资产散落、假设未确认就直接进开发，返工率极高。
3. **AI 幻觉交付与死循环**：AI 只改部分代码或跳过报错就宣称“已完成”，或在报错中反复试错改坏原有逻辑。
4. **重复造轮子与经验流失**：每个新项目从零搭脚手架、配 CI 和部署，踩过的坑留在旧项目里无法沉淀。

### 平台定位

本平台**不是**传统意义上重流程、重填表的 OA/工单系统，而是：

> **以“标准化全栈项目模板”为底盘、以“组织级治理底座（Rules / Skills / 脚本）”为内核、以“轻量 Web 协同门户”为入口的中心化自动化研发平台。**

### 四条不可妥协的底层原则

| 原则 | 核心要求 | 解决的问题 |
| :--- | :--- | :--- |
| **1. 单一真源（SSOT）** | 规范、模板、Skills 集中在组织底座仓；单项目的需求、资产清单、代码、事件日志全落盘版本库，平台 UI 只是编排与视图层 | 消灭“群聊记录/多份过时文档/平台与代码脱节” |
| **2. 三层规范强制落地** | **L1 指导规则**（`AGENTS.md` / Rules）→ **L2 模板与契约**（项目骨架 / Schema / Manifest）→ **L3 硬门禁**（`check.mjs` + CI） | **没有 L3 自动化检查的规范只能算建议** |
| **3. 契约驱动交接** | 上游产出必须结构化（Spec、假设清单、资产 Manifest、验收标准），下游与 AI 严格按契约消费 | 打通策划→美术→开发→测试的机器可读链路 |
| **4. CLI First, UI Second** | 平台所有动作底层必须对应确定性的 CLI 脚本与 Git 操作，**可脱离 Web UI 独立运行** | 降低平台研发与维护成本，避免自研平台成为新瓶颈 |

---

## 二、平台整体架构（四层模型 + 两层仓库体系）

### 2.1 四层系统架构

```mermaid
flowchart TB
    subgraph L1["1. 中心化协同门户与编排层 (Control Plane)"]
        UI["轻量 Web 控制台 (立项 / 表单 / 资产上传 / 门禁审批 / 看板)"]
        ORCH["工作流编排引擎 (状态机 / Webhook / IM 卡片通知)"]
    end

    subgraph L2["2. 组织治理与模板底座仓 (Central Registry)"]
        BP["全栈项目模板库 (Blueprints: 前后端 / DB / CI / Docker)"]
        GOV["统一规范与知识库 (Rules / Skills / INDEX.json)"]
        SCR["零依赖治理脚本 (check.mjs / sync-assets / log-event)"]
    end

    subgraph L3["3. 自动化执行与沙箱层 (Workers & CI)"]
        AGENT["角色化 AI Agent Workers (按阶段挂载对应 Skill 与 MCP)"]
        PIPE["资产与构建流水线 (转码压缩 / Lint / Test / Preview / Deploy)"]
    end

    subgraph L4["4. 单项目实例化空间 (Project Monorepo)"]
        SPEC["docs/specs (策划规格 / 假设清单 / 验收标准)"]
        ART["design & assets (PSD 布局 JSON / Manifest / 强类型资源索引)"]
        CODE["apps & packages/shared (业务代码 / 共享契约)"]
        AUDIT[".reports/events.jsonl (过程事件流与审计证据)"]
    end

    UI --> ORCH
    ORCH --> AGENT
    ORCH --> PIPE
    BP -- "一键实例化与版本同步" --> L4
    GOV -- "按需检索加载" --> AGENT
    SCR -- "硬门禁与资产同步" --> PIPE
    AGENT -- "提交工件与 PR" --> L4
    PIPE -- "校验 / 预览 / 部署" --> L4
    AUDIT -- "事件聚合渲染看板" --> UI
```

### 2.2 两层仓库设计（面向小团队的务实收敛）

不同于重度客户端项目拆成 3~4 个独立 Git 仓库的做法，面向 1~3 人研发团队推荐收敛为**两层仓库架构**：

1. **组织底座仓（全团队共享，1 个）**：存放全栈项目模板、全局 Rules、各角色 Skills、统一门禁脚本与轻量检索索引。**只存轻文本和脚本，不存任何具体项目业务代码**。
2. **业务项目仓（每项目 1 个 Monorepo）**：由平台基于模板一键实例化，内部用目录隔离策划文档、美术资产配置、前后端代码与共享类型。若美术源文件体积巨大（GB 级 PSD/音视频/3D 模型），源素材托管在对象存储（OSS/S3），仓库仅维护 `manifest.json` 与压缩后的线上产物。

### 2.3 标准目录结构

#### A. 组织底座仓（`org-platform-core/`）

```text
org-platform-core/
├── blueprints/                      # 标准化全栈项目模板（可按业务类型维护 1~3 套）
│   └── fullstack-web/               # 主力全栈模板（开箱即用，含 CI/Docker/Preview）
├── rules/                           # 跨项目通用红线（安全、代码边界、API 约定、反幻觉规则）
├── skills/                          # 中央可复用 Skill 库（按角色分类）
│   ├── pm-spec-writer/SKILL.md      # 需求结构化 + 假设提取
│   ├── art-asset-sync/SKILL.md      # 资产校验、转码、生成强类型常量表
│   ├── dev-add-feature/SKILL.md     # 全栈功能标准实现流
│   ├── dev-db-migration/SKILL.md    # 数据库变更与回滚检查
│   ├── dev-self-review/SKILL.md     # 合并前 AI 自审 Checklist
│   ├── qa-e2e-verify/SKILL.md       # 基于验收标准的 E2E 测试执行
│   └── ops-pre-release/SKILL.md     # 发布前自检清单
├── knowledge/                       # 跨项目踩坑记录与最佳实践（强制带 YAML Frontmatter）
│   ├── _drafts/                     # 半自动沉淀草稿区（需人工审核后转正）
│   └── INDEX.json                   # 轻量元数据索引（供 AI 先查后读）
└── scripts/                         # 零依赖 Node.js 治理脚本（所有项目共用）
    ├── bootstrap-project.mjs        # 从模板实例化新项目
    ├── sync-blueprint.mjs           # 同步底座新规范/新 Skill 到老项目
    ├── check.mjs                    # 统一 L3 硬门禁校验入口
    ├── sync-assets.mjs              # 按 manifest.json 同步 final 资产并生成常量表
    ├── log-event.mjs                # 强校验写入事件日志（JSONL）
    ├── search-kb.mjs                # 轻量索引检索
    └── promote-skill.mjs            # 扫描复现模式，生成技能沉淀草稿
```

#### B. 实例化后的单项目仓（`project-<name>/`）

```text
project-<name>/
├── AGENTS.md                        # 本项目总宪章（<150行：技术栈、分支红线、验证命令、熔断规则）
├── .workflows/                      # 多工作流声明（按角色权限与并发策略隔离）
│   ├── feature-dev.yaml             # 功能开发流（master -> feat/* -> PR 回 master）
│   ├── asset-sync.yaml              # 美术资产同步流（art/* -> manifest -> 强类型索引）
│   ├── prod-release.yaml            # 正式发布流（master 单向合入 channel/<code> -> 打 Tag 发布）
│   └── hotfix-rollback.yaml         # 紧急热修与回滚流（hotfix/* -> 发版后强制回流 master）
├── config/
│   └── channels/                    # 多渠道差异配置收口区（wx.json / dy.json / ios.json / android.json）
├── docs/
│   ├── specs/<feature>/             # 【策划区】
│   │   ├── 01-source-facts.md       # 客观输入事实
│   │   ├── 02-prd-and-flows.md      # 业务规格、状态机、异常流
│   │   ├── 03-data-model.yaml       # 数据模型 / 配置表结构
│   │   ├── 04-assumptions.md        # 推断假设清单（标置信度，必须人工裁决）
│   │   └── 05-acceptance.md         # 可执行验收标准（Given / When / Then）
│   └── adr/                         # 轻量架构决策记录
├── design/                          # 【美术区】PSD 解析出的 UI 布局 JSON (layouts/) 与整页视觉预览图（原稿 .psd 存 OSS/CNB 对象存储，不入 Git）
├── assets/
│   ├── manifest.json                # 资产契约清单（id / path / hash / status: draft|final）
│   └── processed/                   # 管线处理后的成品资源（禁止手动修改）
├── .agents/                         # 本项目本地覆盖的 Rules 与 Skills（默认继承底座）
├── packages/shared/                 # 前后端共享类型、Zod/Schema、自动生成的 asset-ids.generated.ts
├── apps/
│   ├── client/ (或 web/)            # 前端 / Cocos 客户端工程骨架
│   └── api/                         # 后端工程骨架
├── tests/e2e/                       # 基于 05-acceptance.md 生成的端到端测试
├── .reports/
│   └── events/YYYY-MM-DD.jsonl      # 只追加的过程事件日志（驱动平台看板与日报）
├── .cnb.yml                         # CNB 云原生构建（后端打包、制品推送与生产部署）
└── Makefile (或 package.json)       # 统一入口：dev / check / test / build / deploy
```

---

## 三、端到端工作流与三道质量门

为了防止小团队被繁琐流程拖垮，平台将全生命周期收拢为 **5 段主链 + 2 条横切流 + 3 道核心质量门**。

```mermaid
flowchart LR
    S0["0. 模板立项实例化"] --> S1["1. 策划 Spec 与假设隔离"]
    S1 --> G1{"Gate 1: 需求与假设裁决"}
    G1 -- "PASS" --> S2["2. 美术 PSD 自动切图与布局管线"]
    G1 -- "PASS" --> S3["3. 全栈模板化开发与自检"]
    S2 -- "layout.json + manifest + 强类型索引" --> S3
    S3 --> G2{"Gate 2: 工程硬门禁与核心 CR"}
    G2 -- "PASS" --> S4["4. Preview 环境与自动验收"]
    S4 -- "失败自动回抛" --> S3
    S4 --> G3{"Gate 3: 体验验收与发布门"}
    G3 -- "PASS" --> S5["5. 灰度发布与冒烟探活"]

    X1["横切流 A: JSONL 事件溯源与看板"] -. "全程采集" .-> S1
    X2["横切流 B: 踩坑沉淀与 Skill 进化"] -. "闭环沉淀" .-> S3
```

> [!TIP]
> **并行提速设计**：一旦通过 **Gate 1（需求与假设裁决）**，美术 PSD 制作与后端 Schema/API 开发即可并行推进；前端/客户端先用灰模占位与共享契约开发，待美术上传 PSD 并标记为 `final` 后一键自动切图并同步布局与资源常量，编译期自动校验无遗漏。

### 3.1 各阶段详细规范表

| 阶段 | 操作入口 | 自动化动作（脚本 / Skill） | 标准产出工件 | 卡点 / 门禁 |
| :--- | :--- | :--- | :--- | :--- |
| **0. 立项** | 平台 Web 向导 | 调用 `bootstrap-project.mjs` 选模板建仓、初始化 DB/域名/CI/密钥与环境变量 | 完整可运行的 Monorepo + 初始测试环境 | 确认项目基础参数 |
| **1. 策划** | Web 需求表单 / 文档上传 | `pm-spec-writer` 拆解需求，强制分离“客观事实”与“推断假设”，输出数据模型与验收用例 | `docs/specs/<feat>/01~05` 五件套 | **Gate 1**：策划/负责人逐条裁决 `04-assumptions.md` 并确认验收标准 |
| **2. 美术** | Web 资产工作台（上传 `.psd` / 散图） | PSD 原稿归档至 OSS/CNB 对象存储；`sync-assets.mjs` 解析 PSD 图层规范、校验色彩(RGB)/尺寸、自动切图压缩并导出 UI 布局 JSON 与强类型常量表 | `design/layouts/*.layout.json`、预览图、`assets/processed/*`、`asset-ids.generated.ts` | 资产 `status` 必须由美术/策划在平台预览后标记为 `final` 方可同步进工程 |
| **3. 开发** | IDE / 平台任务派发 | 按模板 Skills 依次执行：`dev-db-migration` → 共享契约 → 后端 API → 前端/客户端页面（消费 `layout.json` + 强类型资源）→ 单测 → `dev-self-review` → 跑 `check.mjs` | 代码 PR + 单测报告 + AI 自审结论 + `check.mjs` 证据日志 | **Gate 2**：CI + `check.mjs` 全绿（机器硬门禁）+ 研发互审 CR |
| **4. 测试** | 自动触发 + Web 预览台 | 为 PR/Feature 自动拉起独立 **Preview 临时环境**并灌入测试数据；依据 `05-acceptance.md` 跑接口/E2E 测试与视觉截图对比（对照 PSD 预览图）；失败自动生成带日志和录屏的 Bug 单 | Preview URL + 测试报告 + 视觉 Diff | 自动化用例全过 + 策划/测试在 Preview 环境做探索性体验确认 |
| **5. 部署** | 平台发布控制台 / IM 审批 | `ops-pre-release` 检查环境变量与迁移兼容性 → CNB 云构建后端 + 本地打渠道包 → 执行 DB 迁移 → 灰度发布 → 自动冒烟探活（异常自动回滚） | 线上版本 + Changelog + 发布审计报告 | **Gate 3**：人工确认发布窗口与回滚预案（支持一键放行） |

### 3.2 质量门判定与豁免铁律

每道质量门统一采用三档判定：

* **`PASS`**：所有必过项通过，无阻断风险 → 自动推进下一阶段。
* **`CONCERNS`**：无必过项失败，但存在 1~3 条非阻断告警 → 挂起等待修复或人工评估。
* **`FAIL`**：任一必过项失败（或告警 ≥ 4 条）→ **强制拦截，禁止流转**。

> [!IMPORTANT]
> **特批豁免规则**：在紧急上线等特殊情况下，允许负责人手动放行 `CONCERNS` / `FAIL`，但平台强制要求填写**豁免理由**与**补救期限**，并以 `status: "waived"` 写入不可篡改的审计事件日志，确保责任可追溯、技术债不隐身。

### 3.3 单项目多工作流拆分（`.workflows/`）

单个项目禁止把“日常开发”和“正式发布”揉成一条线性流程，统一在仓库 `.workflows/` 目录下声明 **4 条独立工作流**（由全栈模板内置，开箱即用）：

| 工作流 ID | 并发策略 | 触发角色 | 核心链路与目标 |
| :--- | :--- | :--- | :--- |
| **`feature-dev`**（功能开发流） | **多实例并发**（按分支隔离） | 策划 / 开发 / 负责人 | 从 `master` 拉 `feat/*` → G1 假设裁决 → AI/全栈开发 + `check.mjs` → G2 核心 CR → Preview 验收 → 合入 `master` |
| **`asset-sync`**（美术资产流） | **多实例并发**（独立分支） | 美术 / 策划 | 拉 `art/*` → 上传 `.psd` 原稿（归档对象存储）→ 自动解析图层规范、切图压缩并导出 `layout.json` → 标 `final` → 生成 `asset-ids.generated.ts` 提 PR 合入 `master` |
| **`prod-release`**（正式发布流） | **按渠道单实例互斥** | 开发 / 测试 / 负责人 | `master` 单向合入目标 `channel/<code>` → `ops-pre-release` 检查 → CNB 云构建后端 + 本地节点打 Cocos 渠道包 → 预发冒烟 → **G3 放行** → 打渠道 Tag 灰度发布 |
| **`hotfix-rollback`**（热修/回滚流） | **高优抢占队列** | 开发 / 负责人 | 从线上渠道 Tag 拉 `hotfix/<channel>-*` 急救（或选历史制品一键回滚）→ 极速门禁 → 负责人审批发版 → **强制自动发起回流 PR 合回 `master`** |

---

## 四、核心治理机制与项目规范（把“防失控”写进平台基因）

### 4.1 模板版本化与跨项目升级
* 每个项目在 `workflow.yaml` 中记录所基于的模板版本（如 `blueprint: fullstack-web@1.4.0`）。
* 当组织底座修复了通用安全漏洞、升级了 CI 门禁或新增了高质量 Skill 时，通过平台运行 `sync-blueprint.mjs`，自动向关联项目发起**模板升级 PR**，经 CI 验证通过即可一键合入，彻底告别“新旧项目规范两张皮”。

### 4.2 反“AI 幻觉交付”硬门禁（`check.mjs`）
所有交付（无论是人写还是 AI 写）在进入 Gate 2 前，必须通过统一的 `check.mjs` 校验，并强制遵守三条纪律：

1. **`SKIP ≠ PASS`**：缺少配置文件、测试集为空、依赖未安装、构建工具不可用一律判定 `FAIL`，绝不允许静默跳过。
2. **声称即举证（`--evidence`）**：任何状态流转或门禁通过记录，必须绑定真实存在的构建日志、测试报告路径或 PR Commit Hash；禁止凭静态读代码宣称“运行正常 / 样式美观”。
3. **默认必检项**：
   * 仓库骨架、`.workflows/*.yaml` 与 **Git 分支命名 / 渠道隔离合规性**
   * 前后端共享契约同步一致性（Schema / OpenAPI / 生成代码无漂移）
   * 美术资产 `manifest.json` 校验（无 `draft` 资源泄露、无死引用、常量表已更新、单文件禁止超过 `20MB`、禁止 `.psd` 原稿入 Git）
   * 代码门禁全通（Format + Lint + TypeScript Strict / 静态类型检查 + 单元测试 + 生产构建 + 密钥扫描 `gitleaks`）
   * 规范索引与事件日志格式合法性

### 4.3 “2 次失败”强制熔断机制
* **触发条件**：AI 或自动化修复流程针对同一门禁错误连续尝试 **2 次** 仍未通过，或命中高危标签（如数据库破坏性变更、鉴权绕过、内存泄漏、死锁/并发竞态）。
* **执行动作**：立刻停止自动重试 → 写入 `blocked` 事件（自动汇总错误日志、已尝试的 2 种方案、怀疑根因）→ 平台推送告警通知人工开发介入或切换高阶诊断模式。
* **价值**：防止 AI 在报错死循环里不断打补丁把整块业务代码改崩。

### 4.4 PSD 美术资产自动化切图与强类型契约
1. **原稿与成品分离（`.psd` 绝不入 Git）**：美术在平台 Web 工作台上传 `.psd` 源文件后，平台将其按版本归档至 **国内 OSS / CNB 对象存储（100 GiB 免费）**，仓库内 `assets/manifest.json` 仅记录原稿地址、版本哈希与切图清单。
2. **PSD 图层命名规范（自动化前提）**：统一约定图层前缀——`btn_`（按钮）、`img_`（图片）、`9s_`（九宫格切片）、`icon_`（图标）、`txt_`（动态文本，不切图只提字号/色值/坐标）、`ignore_`（参考线/标注层，自动忽略）。
3. **自动校验、切图与布局提取**：本地主力机脚本（如 Node `ag-psd` / Python `psd-tools` + `sharp`）自动执行：
   * 拦截 CMYK 色彩模式（强制 RGB）、拦截超限单图与非法中文/空格图层名；
   * 自动裁白边（Trim）、按渠道规则压缩转 WebP / PNG 量化；
   * 导出整页合成预览图 + 结构化 UI 布局 **`design/layouts/<page>.layout.json`**（含每个元素的坐标、宽高、层级、字号色值），AI 和客户端/前端脚本可直接按坐标精准还原页面。
4. **`draft` → `final` 强类型闭环**：新上传 PSD 默认为 `draft` 供平台在线预览；美术/策划点击「确认 `final`」后，才同步成品切图到 `assets/processed/` 并自动生成 `packages/shared/asset-ids.generated.ts`。前端/客户端代码禁止手写裸路径字符串，**只要美术删图或改名，编译期立刻报错拦截**。

### 4.5 上下文节能与半自动技能沉淀
* **先查索引再读文件**：底座知识库与 Skills 全部强制带 YAML Frontmatter（`id / role / tags / summary / updated`），由脚本维护轻量 `INDEX.json`。AI 执行任务前先检索索引，只精读命中的 1~3 篇文档，避免全目录盲读撑爆上下文。
* **半自动进化（`_drafts/` 审核制）**：平台定期扫描 `.reports/events/*.jsonl`，当发现某类 `blocked` 问题复现 ≥ 2 次或跨项目出现重复解法时，自动生成新 Rule / Skill 草稿放入 `knowledge/_drafts/`；**必须经人工审阅补充适用边界后，才允许合并入正式库并刷新索引**，防止垃圾经验污染体系。

### 4.6 事件溯源驱动的平台看板
平台不依赖人工手写周报或手动拖拽状态卡片，所有关键动作统一通过 `log-event.mjs` 追加写入 `.reports/events/YYYY-MM-DD.jsonl`：

```json
{
  "ts": "2026-12-09T10:15:30Z",
  "project": "shop-admin",
  "feature": "order-refund",
  "stage": "dev",
  "actor": "agent:dev",
  "action": "gate_check",
  "gate": "G2",
  "status": "pass",
  "evidence": ".reports/ci/run-4821-check.log",
  "note": "check.mjs 全部 8 项通过，单测覆盖率 82%"
}
```

平台看板、项目甘特进度、返工率统计、周报总结均直接由该事件流自动聚合生成。

### 4.7 项目工程规范与多渠道 Git 分支规范

#### A. Git 分支体系与命名规范（`master` 开发主干 + `channel/*` 多渠道）

```mermaid
flowchart LR
    F["feat/102-refund / fix/* / art/*"] -- "PR + Gate 2" --> M["master (开发主干分支)"]
    M -- "单向合入发布" --> WX["channel/wx (微信小游戏)"]
    M -- "单向合入发布" --> DY["channel/dy (抖音小游戏)"]
    M -- "单向合入发布" --> IOS["channel/ios (iOS 官包)"]
    M -- "单向合入发布" --> AND["channel/android (安卓渠道)"]
    WX --> T1["Tag: v1.2.0-wx"]
    DY --> T2["Tag: v1.2.0-dy"]
    WX -. "线上急救" .-> HF["hotfix/wx-301-pay"]
    HF -- "发版后强制回流 PR" --> M
```

| 分支类型 | 强制命名正则 / 示例 | 源分支 → 目标分支 | 保护与清理策略 |
| :--- | :--- | :--- | :--- |
| **开发主干** | `master` | 全项目唯一开发集成主干 | **CNB 保护分支**：禁直接 push / force-push，必过 PR + `check.mjs` |
| **功能开发** | `feat/<id>-<kebab-slug>`<br>例：`feat/102-order-refund` | `master` → PR 回 `master` | 合并后自动删除 |
| **常规修复** | `fix/<id>-<kebab-slug>`<br>例：`fix/205-login-timeout` | `master` → PR 回 `master` | 合并后自动删除 |
| **美术资产** | `art/<id>-<kebab-slug>`<br>例：`art/088-ui-icons` | `master` → PR 回 `master` | 合并后自动删除 |
| **工程杂项** | `chore/<kebab-slug>`<br>例：`chore/sync-blueprint-1.4` | `master` → PR 回 `master` | 合并后自动删除 |
| **多渠道发布分支** | `channel/<channel-code>`<br>例：`channel/wx`、`channel/dy`、`channel/ios`、`channel/android`、`channel/taptap`、`channel/web` | 长期常驻；由 `master` 单向合入 | **CNB 保护分支**：仅正式发布流与负责人可合入；禁止直接在渠道分支开发通用业务 |
| **紧急热修** | `hotfix/<channel>-<id>-<slug>`<br>例：`hotfix/wx-301-pay-crash` | 目标渠道 Tag → 目标 `channel/*` + **强制回流 `master`** | 回流合入后删除 |
| **在线编辑暂存** | `wip/<user>/<branch>` | 平台编辑器闲置自动备份 | 仅作防丢暂存，禁止直接合入 `master` / `channel/*` |

#### B. 多渠道分支防分裂 4 条铁律
1. **单向同步（`master` → `channel/*`）**：所有公共业务逻辑、接口、UI 必须在 `master` 完成开发与验收，再通过 `prod-release` 工作流单向合入目标渠道分支，严禁各渠道分支反向污染 `master`。
2. **渠道差异严格收口**：`channel/<code>` 上只允许存在渠道专属差异（如 `config/channels/<code>.json`、AppID/包名、渠道 SDK 适配层、合规审核开关），**`check.mjs` 自动拦截在渠道分支擅自修改公共核心目录的普通提交**。
3. **热修必须回流**：任何渠道走 `hotfix/*` 紧急上线后，平台自动创建回流 PR 合回 `master`（并提示同步其他受影响渠道），避免下次发版把热修冲掉。
4. **版本 Tag 与渠道绑定**：统一采用 **`v<major>.<minor>.<patch>-<channel>`**（如 `v1.2.0-wx`、`v1.2.0-ios`、`v1.2.0-backend`），打 Tag 自动归档对应渠道成品包至 CNB 制品库，支持按 Tag 一键回滚。

#### C. Commit 与基础工程规范（全纳入 `check.mjs` + CI 强校验）
* **Commit Message（Conventional Commits）**：强制 `<type>(<scope>): <subject>`（如 `feat(refund): 支持部分退款校验`、`fix(wx): 修复小游戏支付回调丢失`），允许类型：`feat` / `fix` / `art` / `refactor` / `perf` / `test` / `docs` / `chore` / `release`，自动生成各渠道 Changelog。
* **命名与分层红线**：
  * 文件与目录统一 `kebab-case`（组件文件可按框架约定 `PascalCase`），配置/环境变量统一 `UPPER_SNAKE_CASE`；
  * 后端严守 `Router/Controller → Service → Repository/DB` 分层，禁止路由层直接写 SQL；所有外部 HTTP 调用必须显式设超时；写接口涉及资金/状态流转必须支持幂等；
  * 环境变量必须在启动期通过 Schema（Zod / Pydantic）强校验并维护 `.env.example`；
  * **多人并行防撞车（适配 2~3 人开发组）**：数据库迁移文件统一使用**时间戳前缀**（`YYYYMMDDHHMMSS_<desc>.sql`）禁止手工自增编号；所有 PR 合入 `master` 前强制同步最新 `master` 并重跑 `check.mjs`；
  * 禁止提交密钥、生产凭据与 `>20MB` 裸文件进 Git；日志强制脱敏（手机号/Token/密码）。

### 4.8 在线编辑与代码一致性（`git worktree` + 分支接力锁）
* **两级在线编辑**：轻编辑（改 Spec/数值配置/单文件）在平台内嵌 **Monaco Editor** 直连 CNB API 秒开提交；完整开发一键唤起 **CNB 云原生开发**（1,600 核时/月免费）或在本地主力机拉起隔离的 **`code-server` 容器**。
* **严禁人机共享同一工作目录**：主力机上只维护一份只读裸仓库缓存，每个 AI 任务和每个人的在线编辑会话均通过 `git worktree` 隔离到独立目录。
* **分支接力棒互斥锁**：同一条分支同一时刻只能由 **AI** 或 **某位开发者** 独占写入（AI 跑完 Push 解锁 → 人接管编辑加锁 → 人 Push 解锁 → 触发门禁/打包）；存在未推送 `dirty` 改动时禁止触发流水线，闲置 30 分钟自动推 `wip/` 临时分支防丢代码。

---

## 五、角色分工、权限矩阵与人机边界（1~3 人研发组精简模式）

### 5.1 角色交互入口与人机边界

平台针对非研发与研发提供差异化入口，避免让策划和美术直接面对 Git 命令行：

| 角色 | 平台交互入口 | 核心职责（人负责的部分） | 平台/AI 自动承担的部分 |
| :--- | :--- | :--- | :--- |
| **策划 / 产品** | Web 需求表单 + Monaco 轻编 + IM 审批卡片 | 明确业务目标、**裁决 `04-assumptions.md` 假设**、验收核心体验 | 将草稿转为标准 Spec/数据模型/验收用例、自动追踪需求进度 |
| **美术 / 设计** | Web 资产工作台（上传 `.psd` / 预览确认） | 视觉风格定调、按图层前缀规范出 PSD、标记资产 `final` | PSD 原稿归档对象存储、图层/RGB/尺寸校验、自动切图压缩、导出 UI 布局 JSON 与强类型资源常量 |
| **研发组（1~3人：全栈或前后端/客户端轻分工）** | 客户端 IDE / `code-server` / CNB 云开发 | 架构决策、关键业务逻辑与安全互审（CR）、处理熔断疑难问题、维护底座模板 | 脚手架初始化、按 Skill 生成常规 CRUD/迁移/单测、AI 自审、跑全套硬门禁 |
| **测试 / QA** | Preview 预览台 + 制品扫码下载 | 探索性体验测试、复杂交互/手感把关、签发提测准出 | 自动拉起独立 Preview 环境、执行 E2E 与视觉回归、生成 Bug 单 |
| **项目负责人 / Admin** | 控制台看板 + 发布审批台 | 生产渠道发布放行（G3）、紧急回滚、特批豁免、节点调度与权限管理 | 自动化构建、渠道打包、迁移、灰度探活与审计落盘 |

> [!WARNING]
> **清晰的人机边界**：以下 5 类决策**严禁交由 AI 全自动放行**——① 模糊需求下的产品假设裁决；② 视觉审美与交互手感判断；③ 涉及资金/权限/隐私的核心安全变更；④ 数据库不可逆结构变更；⑤ 门禁 `CONCERNS` / `FAIL` 的特批豁免。

### 5.2 工作流角色权限矩阵（RBAC）

> **1~3 人研发组弹性协作规则**：
> * **单人项目（1 人兼岗）**：同一成员可同时挂多个角色标签（权限取并集），Gate 2 依赖 `check.mjs` + AI 自审兜底；
> * **2~3 人并行项目**：推荐主程负责架构与 `packages/shared` 契约把关，Gate 2 启用 **“非本人至少 1 人互审 Approve”**（禁止自己给自己直接合入 `master` 与 `channel/*`），大幅降低多人并行踩坑率。

| 角色 | `feature-dev` 开发流 | `asset-sync` 美术流 | `prod-release` 正式发布流 | `hotfix-rollback` 热修流 | 节点与模板治理 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **策划 / PM** | **发起需求、裁决 G1**、体验验收 | 确认视觉效果 | 提出发版申请、查看进度 | 查看 | 只读 |
| **美术 / 设计** | 查看 Spec 与 Preview | **发起同步、上传素材、标 `final`** | 查看 | 查看 | 只读 |
| **研发（1~3人）** | **派发 AI、接管编辑、G2 互审 CR & 合并 PR** | 审代码侧引用 PR | 触发构建、排查预发问题 | **发起热修、修 Bug** | 维护模板与 Skills |
| **测试 / QA** | 验收、提 Bug 回抛 | 验收表现 | **签发测试准出结论** | 冒烟回归验证 | 只读 |
| **项目负责人 / Admin** | 全权限 | 全权限 | **独占 G3 生产放行权 & 豁免权（`waived`）** | **独占紧急发布/回滚放行权** | **节点切/排空、成员赋权** |

---

## 六、中心化平台技术实现方案（薄自研、重集成）

为了避免“1~3 人研发组还没做业务，先陷在平台开发里半年”，平台自身必须**用你们自己的主力全栈模板来开发（自举/吃自己的狗粮）**，底层最大程度复用现有生态。

### 6.1 核心技术组件选型

| 模块 | 推荐轻量选型 | 说明 |
| :--- | :--- | :--- |
| **Web 门户与轻编辑** | 主力全栈模板（Next.js / React + Node/TS + Postgres）+ **Monaco Editor** | 5 个核心页面：CNB 立项向导、需求/资产与轻编辑台、多工作流看板与门禁审批、执行节点调度台、模板与 Skill 注册表 |
| **状态编排与节点调度** | **Postgres（`FOR UPDATE SKIP LOCKED` + Lease 租约）** + WebSocket 实时日志 | 无需 K8s/重型 MQ，300 行代码实现能力标签路由、轻/重双槽位、`mutex_key` 互斥锁、缓存亲和性与超时自动回收 |
| **代码、制品与后端构建** | **腾讯云 CNB（`cnb.cool`）** + 国内 OSS/COS（超大源素材/异地冷备） | 免费 100 GiB Git + 100 GiB LFS/制品 + 160 核时/月后端云构建 + 1,600 核时/月云原生开发，免自建 GitLab 运维 |
| **执行沙箱与 AI 引擎** | Docker 容器化 Runner + 统一 `AgentAdapter` | 统一封装 `agy` / `gemini` / `cursor-agent` 无头 `-p --output-format stream-json`，按任务自由切换引擎，底层由脚本确定性执行 `check.mjs` 与提 PR |
| **通知与审批** | 飞书 / 钉钉 / 企业微信 Bot 交互卡片 | Gate 1~3 直接在 IM 群卡片 `@对应角色审批人` 点击放行/打回/填豁免理由 |

### 6.2 平台核心数据模型（最小可用 8 张表）

* `blueprints`：全栈模板定义（CNB 仓库地址、当前版本、支持技术栈、默认 `.workflows/` 与渠道配置）
* `projects`：已实例化项目（关联模板版本、CNB 仓库路径、启用渠道列表 `channels[]`、默认执行节点/标签、默认 CLI 引擎）
* `project_members`：项目角色权限表（`project_id`、`user_id`、`roles[]` — 驱动页面权限、接口校验与 IM 审批通知人）
* `worker_nodes`：执行节点注册表（`node_id`、名称、`status: online|draining|offline`、能力标签 `labels`、权重 `priority`、`light/heavy` 双槽位容量、心跳 `last_heartbeat`）
* `workflow_runs`：工作流运行实例（`workflow_id` 如 `feature-dev`/`prod-release`、目标 `channel`、分支名、`concurrency_key`、分支写入锁 `branch_lock`、当前阶段与状态）
* `stage_tasks`：阶段任务与调度记录（`required_labels`、`slot_type`、`mutex_key`、`affinity_node`、调度到的 `node_id`、CLI 引擎与 `conversation_id`、租约 `lease_expires_at`、失败次数与熔断状态）
* `gate_decisions`：质量门判定记录（G1/G2/G3、`pass|concerns|fail|waived`、证据路径、审批人与豁免理由）
* `audit_events`：从各项目 `.jsonl` 同步汇聚的只读事件索引（支撑跨项目看板与效能统计）

---

## 七、硬件与网络拓扑（云端中心后台 + CNB 代码托管 + 可切换本地执行节点）

结合**国内团队、免自建 GitLab（直选腾讯云 CNB）、不部署本地 GPU 推理算力、全面使用 Gemini / GPT 等云端 AI Agent CLI、且不额外购入海外主机**的最终约束，平台采用 **Control Plane（云端常驻控制面）+ CNB 托管底座 + Execution Plane（可插拔多节点执行池）** 的极简高可靠拓扑。

### 7.1 拓扑架构图

```mermaid
flowchart TB
    subgraph CLOUD["云端中心控制面 (国内已有云主机, 24h 稳定在线)"]
        PORTAL["平台 Web 管理后台 & 看板 (已备案域名)"]
        SCHED["编排状态机 & 节点调度器 (支持一键切换/排空)"]
        DB["Postgres (任务队列 / 节点表 / 门禁审计)"]
        IM["飞书/钉钉 Webhook & CNB Webhook 入口"]
        PROD["正式对外生产环境"]
    end

    CNB["腾讯云 CNB (cnb.cool): 主代码库 + 制品/LFS (100G+100G) + 云原生构建 (160核时/月)"]

    subgraph POOL["可插拔执行节点池 (主动出向连云端, 零本地公网端口暴露)"]
        subgraph N1["节点 A: 公司本地主力机 (一期默认主力, 16C/32~64G, 无 GPU)"]
            W1["Worker Agent + Docker 沙箱 (agy / gemini / cursor-agent + 高频 check / E2E / Preview)"]
            GW1["单点 AI Gateway 容器 (LiteLLM/NewAPI, 统一走本地合规出口)"]
            BAK["每日凌晨镜像冷备任务 (git mirror 拉取 CNB 全仓到本地盘)"]
            W1 -- "仅内网 HTTP" --> GW1
        end

        subgraph N2["节点 B: 备用本地机 / Mac mini / 后续个人机 (按需上线)"]
            W2["Worker Agent + 同构 Docker / iOS 构建环境"]
        end

        subgraph N3["节点 C: 云端兜底节点 (平时关机0成本, 故障时一键切入)"]
            W3["按量云 Worker 容器"]
        end
    end

    AI["Gemini / GPT / Cursor 云端模型 API"]

    IM --> SCHED
    PORTAL --> SCHED
    SCHED --> DB
    SCHED -- "OpenAPI 自动建仓" --> CNB
    W1 -- "主动长连接注册 / 心跳 / 拉任务" --> SCHED
    W2 -- "主动长连接注册 / 心跳 / 拉任务" --> SCHED
    W3 -- "主动长连接注册 / 心跳 / 拉任务" --> SCHED
    W1 -- "拉代码 / 推 PR" --> CNB
    BAK -. "每日定时增量镜像备份" .-> CNB
    GW1 -- "统一托管 Key / 限流 / 计费" --> AI
    CNB -- "云原生构建独立打包并发布" --> PROD
```

### 7.2 为什么这是最优分工？

* **腾讯云 CNB（主代码与制品托管）**：省去自建 GitLab 4~6 GB 内存占用与安全运维成本；自带 100 GiB Git + 100 GiB 对象/LFS 免费额度、多级子组织（如 `org/platform-core`、`org/projects/<name>`）与 `api.cnb.cool` 自动建仓，国内访问满速。
* **云端中心后台（极轻，4C8G 即可）**：24 小时稳定在线，随时接收飞书/钉钉审批回调、CNB Webhook、供全员居家/出差打开 Web 看板与切换执行节点，**不承接重构建与 AI 执行**。
* **本地主力执行机（一期主力：普通 CPU + 大内存 + NVMe，无需显卡）**：承担 95% 的日常重活——统一 `AgentAdapter` 调度 `agy` / `gemini` / `cursor-agent` 无头执行、CI 构建、`check.mjs`、Playwright E2E、Preview 预览容器、美术素材转码。**零新增云算力月租**。
* **个人电脑（二期按需扩展）**：一期先专注把闲置主力机跑稳；二期再通过“一键绑定脚本 + 闲时接单 + 强制 `--sandbox`”按需接入个人电脑做弹性扩容。

### 7.3 实现“随时无缝切换执行节点”的 4 项硬约束

要做到在后台点一下就能把任务从本地主力机切到备用机或云端兜底节点、且不报错不丢进度，必须满足 4 条设计铁律：

1. **执行节点彻底无状态（Stateless Worker）**
   * 节点本地只放**可随时丢弃的加速缓存**（Docker 镜像层、npm/pip 缓存）。
   * 每个阶段任务启动时从 CNB 拉分支 + 拉所需工件；执行完成立即 Push Commit/PR 到 CNB、上传日志和构建产物、向云端汇报事件。即使节点 A 执行中途断电，切到节点 B 重试当前阶段也能完全续上。
2. **主动注册 + 心跳 + 优雅排空（Drain）与三级路由**
   * 所有节点均**主动出向**（WebSocket / TLS 长轮询）连接云端调度器，本地无需公网 IP，绝不暴露内网端口。
   * 节点每 15 秒上报心跳、可用 CLI 标签与当前并发数；云端支持三态切换：`online`（正常接单）、`draining`（跑完手头任务不再接新单，用于无痛维护）、`offline`（下线）。
   * 支持三级调度规则：**全局默认节点**（指向本地主力机）→ **按项目/阶段覆盖**（如 iOS 打包路由到 `[macos]` 标签、生产发版可路由到云端节点）→ **单次任务手动指定节点/CLI 引擎**。
3. **统一容器镜像（Docker Parity）**
   * 所有执行节点统一运行相同版本的 Runner 镜像（封装好 Node/Python/Playwright/`check.mjs` 与 CLI 工具），杜绝“主力机能跑，切到备用机就缺依赖”。
4. **AI Gateway 单点出口隔离与可替换注入**
   * 在本地主力机上，**仅 `ai-gateway` 容器走本地合规网络/VPN 出口**（配好 `NO_PROXY` 排除所有内网网段，npm/Docker/CNB 流量全走国内直连与本地缓存），其他 Agent 容器只连内网 `http://ai-gateway:4000`，业务代码完全不感知 VPN。
   * 当切换到其他节点时，只需注入该节点对应的 AI Gateway 端点与凭据，Skill 与脚本无需任何修改。

### 7.4 低成本容灾与自主备份兜底

* **自主离线热备（反平台锁死）**：在本地主力机配一条每日凌晨定时任务，通过 `api.cnb.cool` 遍历组织下全部仓库并增量 `git remote update --prune` 镜像到本地独立数据盘（同时定期加密归档一份到国内云 OSS）。即使公有云服务波动，团队手里永远握有一份完整的本地离线全量代码副本。
* **防跳闸**：给本地主力机配一台 300~500 元的小型 UPS 电源。
* **防失联**：云端控制面检测到主力机心跳超时（如 60 秒）立刻发飞书/钉钉告警，负责人可一键将全局默认节点切至备用机或按量云节点。
* **外网看本地 Preview**：直接复用云端控制面主机挂轻量 FRP，仅映射带登录鉴权的 `*.preview.yourdomain.cn` 泛域名，外出也能用手机打开本地跑起的预览环境。
* **限流防刷爆**：在编排层和 AI Gateway 限制单节点最大并发 Agent 数（如 2~3 个）及单任务 Token 预算上限，配合“跨阶段清空上下文、同阶段 `--conversation` 续跑 + 2 次失败熔断”，防死循环刷爆账单。

---

## 八、分阶段建设路线图与验收标准

强烈建议按 **3 个阶段渐进落地**，确保每一阶段都能立即产生业务收益，而不是漫长的黑盒研发：

### Phase 1（第 1~2 周）：底座先行——CNB + 本地闲置主力机跑通闭环
* **建设内容**：
  1. 在 **腾讯云 CNB** 下建立顶级组织与 `org/platform-core` 底座仓，沉淀 **1 套主力全栈模板**（含前后端、共享类型、Lint/TypeCheck/Test、Dockerfile、CI）。
  2. 编写精简版 `AGENTS.md`、核心 4 个 Skills（`pm-spec-writer`、`dev-add-feature`、`dev-self-review`、`ops-pre-release`）与零依赖 `check.mjs`、`sync-assets.mjs`、`log-event.mjs`。
  3. 在本地闲置主力机起好 `ai-gateway` + Runner 容器（封装 `agy` / `gemini` / `cursor-agent` 适配）+ CNB 每日定时镜像备份脚本。
* **阶段验收标准**：新开 1 个真实业务项目，30 分钟内完成 CNB 建仓与模板初始化，并完整走通 `Spec → 开发 → check.mjs 门禁 → Preview → 部署`。

### Phase 2（第 3~6 周）：云端中心后台上线——打通策划、美术与多节点切换
* **建设内容**：
  1. 在国内云主机上基于自己的全栈模板部署轻量中心管理后台，上线 5 个核心页面（一键立项调 `api.cnb.cool` 建仓、需求与假设审批、美术资产上传与 `final` 确认、项目看板、**执行节点管理与一键切换**）。
  2. 接入 CNB Webhook 与飞书/钉钉交互审批卡片，本地主力机作为默认节点接入，配好备用节点切换验证。
* **阶段验收标准**：**策划与美术无需接触任何 Git 命令或 JSON 文件**即可完成全流程协同；后台手动将主力机设为 `draining` 并切换到备用节点，任务无缝流转不中断。

### Phase 3（持续演进）：自动化闭环与组织级复利
* **建设内容**：
  1. 接入基于 `05-acceptance.md` 的自动化 E2E 与视觉截图回归，打通“测试失败 → 带日志/截图回抛 → 触发修复 PR（受 2 次熔断约束）”闭环。
  2. 上线 `sync-blueprint.mjs`（老项目一键同步新规范）与 `promote-skill.mjs`（`_drafts/` 人工审核沉淀机制）。
  3. 按需扩展多业务模板矩阵（如 Web SaaS、管理后台、H5/小游戏），沉淀跨项目效能大盘（需求交付周期、一次通过率、Token 成本、门禁拦截统计）。

---

## 九、落地避坑清单（5 条高发反模式）

1. **切忌“先做大平台，再做模板和规范”**：如果底层模板和 `check.mjs` 没在真实项目跑顺，做出来的平台只会把混乱流程电子化。
2. **切忌同时维护多套技术栈模板**：1~3 人研发组先把 **1 套黄金全栈模板** 打磨到极致，有明确新业务形态后再开第 2 套。
3. **切忌把 `AGENTS.md` 写成万字百科**：常驻规则严格控制在 150 行内，只写红线和目录边界；多步骤操作下沉到按需加载的 `SKILL.md`，历史经验放 `INDEX.json` 按需检索。
4. **切忌让执行节点存唯一状态**：节点本地一旦存了没同步的数据库、配置文件或原稿资产，“随时切换节点”就会沦为空话——务必坚持无状态 Worker。
5. **切忌取消人工卡点追求“端到端全无人”**：把自动化集中在确定性高的环节（校验、转码、模板代码、测试运行、部署、审计），把人的精力留给高价值决策（需求假设、视觉体验、架构安全、发布拍板），才是 ROI 最高的形态。
