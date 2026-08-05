# eelForce 画布创作平台：Agent Skills 技术选型调研

> 背景：导演团队目前在 Codex 上以本地 skill 目录沉淀工作流（例：`vertical-shotlist-codex-skill`），协作与分发效率不足。目标是把同类能力集成进自有平台 agent（eelForce），并完成主流方案调研与选型建议。
>
> 调研日期：2026-08-05  
> 范围：内容标准、运行时框架、存储分发、与画布 Agent 的集成形态  
> 限制说明：调研环境未能直接读取本机路径 `C:\Users\tin.ko\Desktop\vertical-shotlist-codex-skill`；下文以 Codex/Agent Skills 开放标准，以及同类公开「分镜/导演 skill」（如 DirectorSKILL、fiction-to-ai-video-production）作为工作流参照。

---

## 1. 结论（先看这个）

**推荐技术路线：内容层对齐 Agent Skills 开放标准（`SKILL.md`），运行时自建轻量 Skills Runtime，能力层用平台工具/MCP 暴露画布与生图生视频能力。**

| 决策点 | 推荐 | 原因 |
|--------|------|------|
| Skill 内容格式 | **Agent Skills 开放标准**（[agentskills.io](https://agentskills.io)） | 导演现有 Codex skill 几乎零迁移；Claude / Codex / Cursor / Copilot / Genkit / Dify 等已收敛到同一格式 |
| 运行时 | **自建 Skills Runtime**（list → load → read_resource → 可选 run_script） | 画布平台需要把 skill 产出映射为节点/边/版本，框架内置方案控制力不足 |
| 可选加速 | Microsoft Agent Framework `SkillsProvider` / Google Genkit Skills middleware | 若团队已选对应 SDK，可复用 progressive disclosure 实现，再包一层画布适配 |
| 能力边界 | **Skill = 流程知识；Tool/MCP = 可调用能力** | 业界共识：Skills 管「怎么做」，MCP/工具管「能做什么」 |
| 存储分发 | **Git 权威源 + 平台 Skill Registry（DB/对象存储）** | 导演可继续用 Markdown/Git 迭代；平台负责版本、权限、按项目启用 |
| 首个落地 skill | 竖屏分镜 / shotlist（从现有 Codex skill 迁入） | 路径清晰：脚本 → beats → shotlist → 关键帧/视频 prompt → 画布节点 |

不建议：把整条导演工作流硬编码成单一 system prompt；也不建议用「一 skill 一子 agent」替代 progressive disclosure（上下文与运维成本都会失控）。

---

## 2. 问题拆解：为什么 Codex 本地 skill「不好用」

导演侧痛点通常不是「skill 写不出来」，而是宿主形态不匹配创作平台：

1. **分发成本高**：skill 落在本机 `~/.agents/skills` / 仓库 `.agents/skills`，难以及时同步给全组。
2. **与画布脱节**：Codex 产出 Markdown/文件；eelForce 需要的是画布节点、版本、引用关系、可再编辑资产。
3. **触发不可见**：隐式匹配依赖 `description`，失败时导演不知道 agent「有没有用上 skill」。
4. **长程创作状态弱**：分镜是多阶段流水线（分析 → 分镜 → 生图 → QC），需要项目级状态，而不是单次聊天上下文。
5. **工具链断裂**：shotlist 之后还要接模型适配（即梦 / Seedance / Kling / Runway 等）与画布写回，Codex 不是创作终态。

因此选型目标不是「再找一个存 Markdown 的地方」，而是：**保留 skill 作为可版本化的流程资产，同时让平台 Agent 能按需加载，并把结构化结果写回画布。**

---

## 3. 市场主流方案全景

### 3.1 内容标准层：Agent Skills（事实上的跨平台标准）

Anthropic 提出、2025-12 起作为开放标准发布；OpenAI Codex / ChatGPT Skills、Claude、Cursor、GitHub Copilot、Google Genkit、Dify Agent、Microsoft Agent Framework 等均已支持或兼容。

**包结构：**

```text
skill-name/
├── SKILL.md            # 必填：YAML frontmatter + 指令正文
├── scripts/            # 可选：可执行脚本（确定性步骤）
├── references/         # 可选：按需加载的参考文档
└── assets/             # 可选：模板、样例、静态资源
```

**Frontmatter 核心字段：** `name`、`description`（必填）；可选 `license`、`compatibility`、`metadata`、`allowed-tools`。

**核心机制 — Progressive Disclosure（三级加载）：**

| 层级 | 内容 | 何时进上下文 | 体量建议 |
|------|------|--------------|----------|
| L1 Metadata | name + description | 会话启动即注入 | ~100 tokens / skill |
| L2 Instructions | `SKILL.md` 正文 | skill 被选中/激活时 | 建议 < 5k tokens，正文 < 500 行 |
| L3 Resources | `references/`、`assets/`、`scripts/` | 执行中按需读取/执行 | 近似无上限（不一次性塞进 prompt） |

这对导演类 skill 特别合适：主流程留在 `SKILL.md`，导演风格、模型适配表、模板放进 `references/` / `assets/`，避免一上来吃满 context。

**Codex 侧现状（与迁移直接相关）：**

- 扫描路径：repo `.agents/skills`、用户 `~/.agents/skills`、admin/system 等
- 调用：显式 `$skill` / `/skills`，或按 description 隐式匹配
- 可选 `agents/openai.yaml`：UI 元数据、禁止隐式调用、声明 MCP 依赖
- 分发升级路径：单 skill 目录 → **plugin**（可捆绑多个 skill + connector）

→ **导演现有 Codex skill 应直接作为 eelForce 的权威内容源，不要另造私有 DSL。**

### 3.2 运行时 / 框架层对比

| 方案 | Skills 支持 | 画布/创作平台适配 | 团队成本 | 建议 |
|------|-------------|-------------------|----------|------|
| **自建 Skills Runtime** | 自己实现 list/load/read/run，格式跟标准走 | 最高：可直接对接画布 Tool、结构化输出 schema | 中（核心其实很小） | **首选** |
| **Microsoft Agent Framework `SkillsProvider`** | 官方：File / Inline / Class / MCP skills；`load_skill` / `read_skill_resource` / `run_skill_script`；默认可要求审批 | 中：需再做画布 adapter | 中低（若已用 MAF） | 已选 .NET/Python MAF 时采用 |
| **Google Genkit Skills middleware** | 扫描 SkillPaths，`use_skill` 激活 | 中 | 中低（若已用 Genkit/Go） | Go 栈可考虑 |
| **Pydantic AI / LangGraph + 自研 loader** | 社区已有 progressive disclosure 范例 | 中高（图编排强） | 中 | 已有 LangGraph 编排时可复用 |
| **Dify Agent Skills** | 原生支持 `.zip` / `.skill` 包（标准格式） | 低–中：偏通用 Agent 产品，画布一等公民弱 | 低（若接受 Dify 宿主） | 适合快速验证内容，不适合作为画布终态 |
| **n8n 自建 Skills** | 社区用 Postgres + `load_skill` 工具复刻 | 低 | 中高（胶水多） | 仅作自动化旁路，不作主 runtime |
| **把 skill 写成 MCP server** | 可行但语义错位 | 中 | 高 | **不推荐**：MCP 适合能力面，不适合大段流程说明书 |
| **Coze / 纯工作流节点编排** | 偏可视化流程，非 SKILL.md 生态 | 中（若重做） | 高（迁移导演资产） | 不作为 skill 主线 |

### 3.3 同类画布创作平台的启发（产品形态，非必须照搬技术栈）

| 产品/项目 | 可借鉴点 |
|-----------|----------|
| **RunningHub RHTV** | 画布原生 Agent + 行业 Skills（TVC、漫剧等）；Agent 规划工作流，底层接模型/节点生态 |
| **JarvisHub** | 画布 = 人机共享项目状态（素材、版本、依赖、否决记录）；Agent 读写画布而非只聊 |
| **OmniCanvas** | 画布 JSON 状态感知 + Tool Calling（布局/生图/修图）+ SSE 流式 |
| **Xpert Canvas** | 明确区分 Workbench（人）与 Agent middleware tools（机）；并附带可安装 Canvas Agent Skill |
| **TapNow Canvas** | 多 Agent 产线（脚本→分镜→生成→后制）模板化、可复制 |

共同模式：**Skill/模板提供行业流程，画布工具提供执行面，项目图提供长程记忆。**

### 3.4 导演/分镜类 skill 工作流参照

公开同类 skill（DirectorSKILL、fiction-to-ai-video-production、video-skills）普遍呈现同一流水线：

```text
脚本/概念
  → Visible Beats / 节拍图
  → Director's Book / Visual Bible（人物、场景、光影锁定）
  → Shot List（景别、运镜、blocking、连续性锚点、时长）
  → Keyframe / Reference Still prompts
  → AI Video motion prompts（按模型 adapter）
  → QC & Repair（slideshow / 换脸 / 缺终点等）
```

架构习惯也高度一致：

- **一个入口 skill**（`SKILL.md`），风格与模型适配放 `references/`，避免注册成十几个互相抢触发的 skill
- **模板在 `assets/`**（shot-plan、keyframe、QC checklist）
- **输出应结构化**（表格 / JSON），否则很难写回画布

eelForce 集成时，建议把上述阶段映射为画布节点类型或阶段泳道，而不是只生成一篇长 Markdown。

---

## 4. 推荐架构（面向 eelForce）

```text
┌─────────────────────────────────────────────────────────────┐
│  eelForce Canvas（项目状态：节点 / 边 / 版本 / 选区）          │
└───────────────────────────┬─────────────────────────────────┘
                            │ Canvas Tools (MCP 或内部 RPC)
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Agent Runtime                                              │
│  - System: 角色 + 画布摘要 + Skill Manifest (L1)             │
│  - Tools: load_skill / read_skill_resource / canvas_* / gen_*│
│  - Orchestration: 单 agent + 按需 skill（默认）               │
│                 或 阶段子 agent（后期可选）                   │
└───────────────┬─────────────────────────────┬───────────────┘
                │                             │
                ▼                             ▼
┌───────────────────────────┐   ┌─────────────────────────────┐
│  Skill Registry           │   │  Capability Layer           │
│  - Git 权威源（导演编辑）  │   │  - 生图 / 生视频模型网关     │
│  - 版本、标签、权限        │   │  - 素材库 / 品牌库           │
│  - 项目启用集              │   │  - 导出 / QC 服务            │
└───────────────────────────┘   └─────────────────────────────┘
```

### 4.1 必须实现的 4 个 Runtime 原语

与 Microsoft / Genkit / n8n 社区实现收敛：

1. **`list_skills` / Manifest 注入** — 只暴露 name + description（+ 可选 trigger 关键词、UI 图标）
2. **`load_skill(name)`** — 返回 `SKILL.md` 正文，并标记会话内已激活
3. **`read_skill_resource(name, path)`** — 读取 `references/`、`assets/` 下相对路径
4. **`run_skill_script`（可选，二期）** — 跑确定性脚本；默认需审批/沙箱

再加画布侧工具（与 skill 正交）：

- `get_canvas_selection` / `get_project_bible`
- `upsert_shot_nodes` / `link_continuity`
- `generate_image` / `generate_video`
- `write_qc_notes`

### 4.2 调用策略（产品体验关键）

| 模式 | 行为 | 适用 |
|------|------|------|
| 显式 | UI 选 skill / `@vertical-shotlist` | 导演明确「走分镜流程」——应作为默认入口 |
| 隐式 | 模型按 description 匹配后 `load_skill` | 辅助；需 eval 防误触发 |
| 强制绑定 | 项目模板预挂 skill，不允许跳过阶段 | 竖屏短剧等标准化产线 |

Codex 的 `allow_implicit_invocation: false` 值得直接借鉴：创作平台里**显式优先**，减少「用了错流程却不自知」。

### 4.3 内容迁移策略（针对现有 Codex skill）

1. 保持目录与 `SKILL.md` 兼容标准（必要时补齐 frontmatter）
2. 把「最终只写 Markdown」改成「**先写结构化 JSON schema，再渲染可读视图**」
3. 在 skill 正文增加 eelForce 专属一节：何时调用哪些 canvas tools、节点字段约定
4. 模型 adapter（即梦/Seedance/…）继续放 `references/`，不要拆成多个顶层 skill
5. Git 仍给导演编辑；CI 用 [`skills-ref validate`](https://github.com/agentskills/agentskills) 做格式校验，通过后发布到 Registry

建议的平台扩展 metadata（仍合法，因标准允许自定义 `metadata`）：

```yaml
---
name: vertical-shotlist
description: >
  将脚本/概念转为竖屏分镜 shotlist、关键帧与视频提示词。
  在用户提到分镜、shotlist、竖屏短剧分镜、镜头表时使用。
metadata:
  eelforce.domain: directing
  eelforce.output_schema: shotlist.v1
  eelforce.canvas_tools: upsert_shot_nodes,link_continuity,generate_image
  eelforce.stage: preproduction
---
```

---

## 5. 选型决策矩阵（按你们的约束打分）

评分：5 = 很契合，1 = 不契合。

| 维度 | 自建 Runtime + 标准 Skill | MAF SkillsProvider | Genkit Skills | Dify 宿主 | 全量 MCP 化 |
|------|---------------------------|--------------------|---------------|-----------|-------------|
| 复用现有 Codex skill | 5 | 5 | 5 | 5 | 2 |
| 画布写回控制力 | 5 | 3 | 3 | 2 | 3 |
| 实现/运维复杂度 | 3 | 4 | 4 | 5 | 2 |
| 多模型/多供应商 | 5 | 4 | 4 | 3 | 4 |
| 导演可独立迭代内容 | 5 | 5 | 5 | 4 | 2 |
| 长程项目状态 | 4（配合画布状态） | 3 | 3 | 2 | 3 |
| **综合（创作平台）** | **首选** | 备选 | 备选 | 验证用 | 不选 |

---

## 6. 分阶段落地建议

### Phase 0 — 对齐与盘点（技术 + 导演）

- 拿到 `vertical-shotlist-codex-skill` 完整目录，对照标准做 validate
- 抽出：阶段步骤、输入输出、模板、references、隐式触发词
- 定义 `shotlist.v1` JSON schema（镜头 ID、景别、运镜、对白/动作、时长、连续性锚点、prompt 字段）

### Phase 1 — MVP Runtime（建议直接做）

- Skill Registry：从 Git 同步，支持按项目启用
- Agent 注入 L1 manifest；提供 `load_skill` / `read_skill_resource`
- UI：技能选择器 +「当前已加载 skill」指示
- 输出：shotlist 结构化结果 → 批量创建画布镜头节点
- 成功标准：导演用平台跑通「脚本 → 分镜节点」，且与 Codex 产出质量可对照

### Phase 2 — 产线闭环

- 关键帧/视频生成工具接入；skill 内指导按 shot 调用
- Continuity Bible 持久化为项目资产（可被后续 skill 读取）
- QC skill 或同一 skill 的 QC 模式
- 显式阶段门禁（未锁定 visual bible 不得批量生视频）

### Phase 3 — 平台化

- 技能市场（团队/官方/项目私有）、版本回滚、diff
- 可选：从成功轨迹「沉淀」新 skill（Anthropic 也在推这个方向）
- 评估是否引入 MAF/Genkit 仅作为编排内核（内容格式不变）

---

## 7. 风险与对策

| 风险 | 对策 |
|------|------|
| 隐式触发不准 | 创作入口默认显式选择；description 写清 trigger/边界；建立评测集 |
| Skill 过大撑爆上下文 | 强制 L2/L3 拆分；监控 `load_skill` token；正文行数门禁 |
| 脚本执行安全 | 二期再开 `run_skill_script`；沙箱 + 审批；只信内部 Git 源 |
| 格式漂移（平台私有字段过多） | 核心遵守 agentskills；平台字段只放 `metadata.*` |
| 导演仍回流 Codex | 保证 Git 双向：平台导出的 skill 目录仍可在 Codex 打开调试 |
| 「技能」与「工具」混淆 | 文档与 API 命名隔离：Skills Registry vs Tools/MCP Catalog |

---

## 8. 对技术侧的明确建议

1. **内容标准锁定 Agent Skills（`SKILL.md`）**，不要为 eelForce 发明第二套 skill DSL。  
2. **运行时优先自建小模块**（manifest + 3 个 load 工具 + 画布 tools），而不是先绑死某个重型 Agent 框架。  
3. **Skills 与 MCP/Tools 分层**：分镜流程进 skill；画布 CRUD、模型生成进 tools。  
4. **Git 给导演，Registry 给平台**：解决 Codex 本地分发效率问题的关键是发布与项目绑定，不是换编辑器。  
5. **第一个垂直场景用竖屏 shotlist 打穿**，用结构化输出证明「skill → 画布」比「skill → Markdown 文件」更高效。  
6. 若后端已定为 Microsoft Agent Framework 或 Genkit，再把自建 Runtime 替换/委托给其 SkillsProvider/middleware，**内容资产无需返工**。

---

## 9. 参考资料

### 标准与官方

- [Agent Skills 开放标准](https://agentskills.io/) / [Specification](https://agentskills.io/specification)
- [Anthropic Engineering: Equipping agents with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [OpenAI Codex: Build skills](https://developers.openai.com/codex/skills)
- [Claude Agent Skills Overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [Microsoft Agent Framework: Skills](https://learn.microsoft.com/en-us/agent-framework/agents/skills)
- [Google Genkit: Agent Skills in Go](https://developers.googleblog.com/enable-on-demand-expertise-with-agent-skills-in-genkit-go/)
- [Dify: Agent Skills 包格式](https://docs.dify.ai/en/self-host/use-dify/build/new-agent/build)

### 对比与实践

- [MCP Servers vs Agent Skills (2026)](https://www.developersdigest.tech/blog/mcp-servers-vs-agent-skills-2026)
- [MCPs vs Agent Skills](https://www.damiangalarza.com/posts/2026-02-05-mcps-vs-agent-skills/)
- [n8n: Anthropic-style Skills + Postgres progressive disclosure](https://community.n8n.io/t/implementing-anthropic-style-agent-skills-in-n8n-a-deep-technical-walkthrough-with-postgres-progressive-disclosure/293285)

### 导演/分镜 skill 与画布形态参照

- [DirectorSKILL](https://github.com/difyz9/DirectorSKILL)（分镜流水线 + references 拆分）
- [fiction-to-ai-video-production](https://github.com/FuFicFac/fiction-to-ai-video-production)（Codex skill，散文→制作包）
- [NatiDvir/video-skills](https://github.com/NatiDvir/video-skills)
- RunningHub RHTV、JarvisHub、OmniCanvas、Xpert Canvas、TapNow（画布原生 Agent 产品形态）

---

## 10. 下一步需要导演/产品补充的输入

1. 提供 `vertical-shotlist-codex-skill` 完整目录（或推到 Git），以便做字段级迁移清单与 `shotlist.v1` schema 草案。  
2. 确认 eelForce Agent 现有技术栈（自研 / LangGraph / MAF / 其它）与画布数据模型。  
3. 确认首期是否只要「分镜规划写回画布」，还是必须连到具体生视频模型。  

有上述输入后，可在本文基础上输出：**接口草案（Registry API + Agent Tools）+ shotlist schema + Phase 1 任务拆解**。
