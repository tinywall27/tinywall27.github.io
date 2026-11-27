---
layout: post
title: "中文用户上手 Antigravity：实用配置、核心技巧与 Codex 协同工作流"
date: 2026-11-27
---

很多已经用惯 Codex 的开发者，第一次打开 Google Antigravity 时容易把它当成“换了个 Gemini 壳的编辑器”。实际上，Antigravity 和 Codex 都在往“多代理工作台”演进，但两者的产品重心、验证闭环、计费体系和日常强项并不一样：一个擅长在本地把多目录项目、内置浏览器和多种模型编排成实时工作台，另一个则依托深度推理模型与云端沙箱打通代码重构、GitHub 审查和跨设备持续跟进。

> **核验日期：北京时间 2026 年 11 月 27 日。** 本文依据 Google Antigravity 官方文档与更新日志（截至 v2.35.x 阶段）、OpenAI 官方文档及本站此前整理的 Codex 文章撰写；网络代理与中文界面经验属于公开社区实操汇总，不同账号地区、网络环境与订阅档位可能存在差异；协同工作流为作者结合双方能力整理的实践建议。

如果还没有搭好 Codex 这边的基础工作流，可以先参考本站此前的 [OpenAI DevDay 功能与套餐指南](/blog/2026/09/30/openai-devday-2026-plans-and-guide)、[Codex Dots 与 Space 玩法](/blog/2026/10/02/codex-dots-space-playbook) 和 [DevDay 后续更新与 Dot 指南](/blog/2026/10/11/openai-post-devday-updates-dot-guide)。

## 一、先认清 Antigravity 的四块入口与最新变化

Google Antigravity 并不是单一软件，而是一套面向代理优先（Agent-first）开发的四端体系。刚上手时先分清各自定位，能少装很多重复插件，也更容易决定日常主力用哪一端。[Antigravity 文档索引](https://antigravity.google/llms.txt) · [Getting Started](https://antigravity.google/docs/getting-started)

| 入口形态 | 核心定位 | 适合场景与关键细节 |
| --- | --- | --- |
| **Antigravity 2.0 桌面端** | 独立 Electron 代理指挥台 | 围绕 **Projects** 组织工作，可把前后端多个本地或远程目录打包成同一上下文；右侧辅助面板集中查看子代理、后台任务、Artifacts、改动文件、终端与内置浏览器。 |
| **Antigravity IDE / 扩展** | 基于 VS Code 的独立 IDE 及主流编辑器插件 | 提供 Tab / Supercomplete 补全、`⌘+I` / `Ctrl+I` 行内指令、侧边栏 Agent、Inline Code Lenses 与行内可视化 Diff；同时支持 VS Code、JetBrains 等扩展接入。 |
| **Antigravity CLI（`agy`）** | 轻量终端代理与无头脚本入口 | 适合键盘流、SSH 远程开发及 `-p` 无头模式；配置文件位于 `~/.gemini/antigravity-cli/settings.json`。 |
| **Antigravity Python SDK** | 面向工程化的程序化编排接口 | 用于代码级租用代理、批量编排任务与暴露自定义工具，适合内部自动化流水线。[Antigravity Python SDK](https://github.com/google-antigravity/antigravity-sdk-python) |

### 截至 v2.35.x 值得关注的几项近期更新

- **生成中途切换模型与 `/btw` 旁路提问**：任务还在跑的时候，模型选择器保持可交互，可以提前指定切换模型（页面会提示何时生效）；想顺手查一个相关细节又不想打断主线程时，可以直接发 `/btw` 旁路提问。[Changelog](https://antigravity.google/docs/changelog)
- **更稳的本地历史与中断续接**：本地对话历史默认不再按 500 条自动裁剪，应用重启或自动更新后会自动续接未完成会话，同时新增本地 Conversation Management API 便于脚本化管理会话。[Changelog](https://antigravity.google/docs/changelog)
- **多模型同台切换**：除 Google 自己的 Gemini 4 系列（例如 Argon、Neon、Carbon 等）外，付费 Pro 与 Ultra 套餐可在同一工作台内调用合作模型（如 Claude Sonnet / Opus）。[Pricing](https://antigravity.google/pricing)
- **计费与额度机制**：Antigravity 本身不单独收软件月费，个人版直接绑定 Google AI 套餐——**Free**（`$0/月`，按周刷新额度，主打基础执行模型如 Gemini 3.8 Flash）、**Google AI Plus**（`$4.99/月`，偏通用轻量场景）、**Google AI Pro**（`$19.99/月`，日常开发主力档，每 5 小时滚动刷新并受周上限约束）、**Google AI Ultra 5x**（`$99.99/月`）与 **20x**（`$199.99/月`）。Pro 与 Ultra 在基础额度耗尽后可购买并使用 AI Credits 兜底（CLI 中对应配置键 `"useG1Credits": true`）。团队与企业通过 Gemini Enterprise 或 Google Cloud 按量计费接入；**注意个人 Google One AI 套餐不会自动覆盖 Google Workspace 企业邮箱账号。**[Plans & Quotas](https://antigravity.google/docs/plans) · [CLI Reference](https://antigravity.google/docs/cli/reference)

## 二、中文使用者刚上手最值得关注的五项配置

### 1. 账号地区与代理模式（先过登录关）

官方规则明确要求个人 Google 账号持有者年满 18 周岁，且仅在受支持的国家或地区提供服务；网络出口 IP 与账号的服务条款地区均需落在支持范围内（中国大陆、香港等未开放地区会触发不可用或资格报错）。[Antigravity Support](https://antigravity.google/support)

根据国内开发者社区的普遍实操反馈，Antigravity 客户端和后台服务并不完全遵循系统普通 HTTP 代理：

- 如果卡在登录跳转转圈或报错，建议在代理客户端开启 **TUN（虚拟网卡）全局模式**，并固定到美国等官方支持的地区节点。
- 若使用公司 Google Workspace 邮箱登录遇到权限受限，确认所在组织未开通 Gemini Enterprise 时，可改用地区合规的个人 Google 账号验证体验。

### 2. 用 `AGENTS.md` / `GEMINI.md` 固定中文沟通与项目边界

Antigravity 支持从当前工作目录向上遍历至仓库根目录，自动发现并加载 `AGENTS.md`、`GEMINI.md` 和 `.agents/rules/*.md`；全局规则则放在 `~/.gemini/config/` 下。[Rules](https://antigravity.google/docs/rules)

写规则时有两个容易踩的硬限制必须提前知道：

- **容量上限与截断规则**：单个规则文件上限为 `24 KB`（`24,000` 字节，超限会按行截断）；所有全局规则与 `always_on` 规则共享 `20,000 tokens` 预算，超出预算后会降级为文件路径指针，不再全量内联。[Rules](https://antigravity.google/docs/rules)
- **规则与技能分离**：把“不能违反的约束”写进规则文件，把“多步骤操作流程”放进 `.agents/skills/<skill-name>/SKILL.md`。Skills 采用渐进式披露——平时只向模型注入 `name` 和 `description`，命中场景后再读取正文以及同目录下的 `scripts/` 与 `references/`，能大幅节省上下文。[Skills](https://antigravity.google/docs/skills)

在界面语言上，基于 VS Code 的 Antigravity IDE 可以直接安装 `Chinese (Simplified)` 扩展汉化菜单；而 Antigravity 2.0 桌面端与 `agy` CLI 的回复语言，最稳妥的做法是在项目根目录的 `AGENTS.md` 中直接写死中文约束：

```markdown
# 项目协作约定

## 1. 沟通与输出语言
- 默认使用简体中文回复、解释方案与汇报进度；代码标识符、命令与专有名词保留英文原名。

## 2. 修改边界
- 改动前先说明影响文件与修改意图；禁止顺手重构无关代码或修改未授权配置文件。
- 严禁未经确认引入大体积第三方依赖。

## 3. 验证与事实要求
- 修改完成后必须运行对应构建或测试命令，并如实报告运行范围与结果。
- 引用外部文档、版本或规则时必须先核实，不猜测、不编造链接。
```

### 3. 权限预设与原生终端沙箱

为了减少 Agent 每跑一条终端命令就弹窗询问的打断，Antigravity 默认开启了操作系统原生终端沙箱（macOS 使用 `sandbox-exec` Seatbelt，Linux 使用 namespaces，无需额外装 Docker）：沙箱内允许写项目目录和临时缓存，同时默认屏蔽 `~/.ssh`、敏感配置目录和未挂载路径。[Terminal Sandbox](https://antigravity.google/docs/sandbox)

| 权限预设 | 沙箱状态 | 交互与适用场景 |
| --- | --- | --- |
| `Request Review` | 关闭 | 所有关键动作均需人工确认，适合完全陌生的外部仓库审计。 |
| `Default` | 开启 | 沙箱内常规命令放行，涉及沙箱外访问或高风险操作询问，适合大多数主力项目。 |
| `Auto` | 开启 | 自动放行安全、可逆命令及非版本控制增量写入，适合个人项目或高频试错分支。 |
| `Turbo` | 关闭 | 无限制直接执行，风险极高，不建议日常开发开启。 |

实际使用建议配合 **Project-Level Settings（项目级设置）** 做覆盖：个人博客或实验仓库设为 `Auto` 提升流畅度，核心生产仓库保持 `Default` 或 `Request Review`。[Permissions](https://antigravity.google/docs/permissions)

如果你常用 `agy` CLI，它的全局配置位于 `~/.gemini/antigravity-cli/settings.json`，采用**稀疏持久化**机制（只把与默认值不同的键写入磁盘）。日常推荐直接用 `/config` 或 `/permissions` 交互修改，常见关注键包括 `model`、`allowNonWorkspaceAccess`、`useG1Credits` 和 `historySize`。[CLI Reference](https://antigravity.google/docs/cli/reference)

### 4. MCP 接入避坑：区分 Stdio 与 Streamable HTTP

Antigravity 支持在全局 `~/.gemini/config/mcp_config.json` 或插件目录 `plugins/<name>/mcp_config.json` 中挂载 MCP 服务，传输方式支持本地 **Stdio** 和远程 **Streamable HTTP**（通常为 `/mcp` 端点）。[MCP](https://antigravity.google/docs/mcp) · [MCP Streamable HTTP 规范](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#streamable-http)

需要注意一个常见报错点：**Antigravity 不支持旧版 HTTP+SSE 传输**（常见特征是端点以 `/sse` 结尾）。如果第三方服务只提供了旧版 SSE，官方建议在本地通过 `npx -y mcp-remote <url>` 启动一层 Stdio 桥接，再把桥接命令填进 `mcp_config.json`。

### 5. 从 Codex 平滑迁移现有配置（可逆插件法）

如果你在 `~/.codex/` 里已经攒了一批 MCP 服务、Skills 和 `AGENTS.md`，不需要手动复制粘贴散落到各处，也不必改动 Codex 原有文件——利用 Antigravity 的插件目录规范，把它们整理进 `~/.gemini/config/plugins/<plugin-name>/` 即可作为一个独立插件整体启停或卸载：[Plugins](https://antigravity.google/docs/plugins)

- `~/.codex/config.toml` 中的 `[mcp_servers.<name>]` → 转换为 `mcp_config.json`（其中 `bearer_token_env_var` 等凭据建议改为 `variables` 占位声明，避免明文硬编码）。
- `~/.codex/skills/*/SKILL.md` 与 `~/.codex/prompts/*.md` → 原样或补全 `name` / `description` frontmatter 后放入 `skills/`。
- `~/.codex/AGENTS.md` → 放入 `rules/AGENTS.md`。

## 三、最值得马上用起来的六个 Antigravity 实用技巧

1. **用斜杠命令按任务复杂度切档**：日常小改直接用 `/fast`；跨文件改造切 `/plan` 先看计划再动手；需求还没想透时用 `/grill-me` 让 Agent 反问你把边界聊清楚；复杂研究或重工程任务切 `/boost` 或 `/goal`；对话太长影响注意力时及时用 `/compact` 或 `/clear`。[Features](https://antigravity.google/docs/features)
2. **用 `/browser` 浏览器子代理完成“前端改完即验”**：起好本地预览服务后，不要自己反复切窗口截图再描述问题，直接通过 `/browser` 让浏览器子代理打开页面、模拟点击填表、检查控制台报错并截图核对布局；写需求时还可以直接把最长 20 MB 的 PDF、界面截图或录屏拖进输入框当作上下文。[Browser Automation](https://antigravity.google/docs/ide/browser)
3. **精准 `@` 引用配合 Artifacts 面板审阅**：在输入框用 `@` 显式点名文件、目录、历史会话、终端输出或特定 MCP 工具，能明显减少模型无效扫仓；把设计方案、重构清单和对比表格输出到 Artifacts 面板，比在长对话流里上下翻找更容易审阅。
4. **高低模型混用 + 生成中途切模型**：方案设计与硬骨头排查用高阶旗舰模型，确定方案后的批量样板代码、单元测试或文案微调切轻量快模型，既省 5 小时配额又提速；长任务中途发现模型偏保守或过重，可随时在面板预切下一轮模型，或用 `/btw` 单独补问。[Changelog](https://antigravity.google/docs/changelog) · [Plans & Quotas](https://antigravity.google/docs/plans)
5. **可拆任务上 `/swarm`，周期任务上 `/schedule` / `/automation`**：面对前后端接口联调、多模块测试补全这种能拆片的工作，可以用 `/swarm` 在隔离 Git worktree 中拉起多个并发 worker 并配 verifier 交叉核查；需要每天或每周跑的巡检，用 `/schedule` 或 `/automation` 交给底层 Sidecars 按 cron 定时执行。[Features](https://antigravity.google/docs/features) · [Sidecars](https://antigravity.google/docs/sidecars)
6. **把规范放进 `.agents/hooks.json` 做硬门禁**：纯靠自然语言提示词约束，模型偶尔还是会漏跑检查；把 Lint、格式化或高危命令拦截写进 `.agents/hooks.json` 的 `PreToolUse`、`PostToolUse` 或 `Stop` 钩子，就能在工具调用前后由脚本强制把关。[Hooks](https://antigravity.google/docs/hooks)

## 四、Antigravity 与 Codex 有哪些核心差异？

两者在形式上都拥有桌面端、CLI、IDE 扩展、Skills 和工作区规则文件，但底层工程哲学和最顺手的发力点明显不同。[Codex CLI 文档](https://learn.chatgpt.com/docs/codex/cli) · [Codex Cloud](https://learn.chatgpt.com/docs/cloud) · [Antigravity Getting Started](https://antigravity.google/docs/getting-started)

| 对比维度 | Google Antigravity | OpenAI Codex |
| --- | --- | --- |
| **核心产品重心** | **本地多代理 + 多模态指挥台**：强在把多目录 Project、独立 IDE、内置浏览器与可视化产物集成在桌面闭环里。 | **高推理任务执行引擎 + 云端协作网**：覆盖开源 Rust CLI（`@openai/codex`）、桌面 App、Codex Cloud 与 ChatGPT Dot / Space。 |
| **模型生态** | 以 **Gemini 4 系列**为主力，付费 Pro / Ultra 套餐支持同台切换 **Claude** 等合作模型。 | 原生绑定 OpenAI **GPT-6 系列**（Luna / Sol / Astra）及高配 **Ultrafast** 极速模式。 |
| **前端与视觉验证** | **极强**：桌面端内置浏览器面板（或 Chrome CDP 接管），支持直拖截图、录屏和 20 MB PDF 现场校验。 | **偏代码与终端**：聚焦代码仓分析、Shell 验证、Git diff 与结构化补丁输出。 |
| **云端与跨设备持续运行** | 强在本地多目录工作区、OS 原生沙箱与本地 Sidecars 定时任务。 | **极强**：具备 **Codex Cloud** 云端环境、**`codex exec --remote`** 远程会话、**Dot** 手机化跟进与 **Space / Pages** 持久化页面。 |
| **代码审查与工程流水线** | 强在 `/swarm` 多 worker 并行改造、verifier 交叉验收与本地 Hooks 门禁。 | 深度打通 GitHub **Code Review**、**Codex Security Cloud** 持续扫描与原生 Worktrees 审查队列。 |
| **配置与扩展体系** | 通用 `AGENTS.md` / `SKILL.md`，配置偏 JSON 与独立 Plugin 插件包（支持 Marketplace）。 | 通用 `AGENTS.md` / `SKILL.md`（标准化推动者之一），配置偏 TOML（`config.toml`）。[AGENTS.md 规范](https://agents.md/) |
| **计费与账号绑定** | 绑定 **Google AI Pro**（`$19.99/月`）或 **Ultra**（`$99.99` / `$199.99/月`）+ AI Credits；捆绑 Google One 存储。 | 绑定 **ChatGPT Plus**（`$20/月`）或 **Pro**（`$100–$500/月`），且 CLI 支持 API Key 按量直连。[OpenAI 官方定价](https://learn.chatgpt.com/docs/pricing) |
| **中文环境接入摩擦** | 对网络地区与代理模式要求较严（常需 TUN 全局 + 支持地区个人账号），Workspace 企业号不直接共享个人套餐。 | 同样有地区网络要求，但 CLI 支持 API Key 与多种终端环境，自动化脚本接入更灵活。 |

## 五、如何配合使用，分别发挥两者的长处？

对个人开发者和小团队来说，最划算的不是在两个工具之间二选一，而是**共用同一套项目规范，按任务性质分派给最顺手的引擎**。

### 1. 底层先统一“单一事实来源”

- **每个仓库只维护一份根目录 `AGENTS.md`**：Antigravity 和 Codex 都原生自动读取 `AGENTS.md`。[Rules](https://antigravity.google/docs/rules) · [AGENTS.md 规范](https://agents.md/) 把构建命令、目录边界、中文回复要求和测试标准写在这份文件里，避免同时维护 `GEMINI.md` 造成两边指令漂移。
- **把可复用流程写成标准 `SKILL.md`**：发布脚本、数据库迁移、接口生成等流程按通用 Skill 格式沉淀，两边都能复用。
- **守住一条并发红线**：**永远不要让 Antigravity 和 Codex 在同一时刻写同一个本地工作目录或同一个 Git 分支。** 如果确实要双线并行，务必各自开独立的 Git worktree 或功能分支，最后统一在终端用 `git diff` 与测试命令验收合并。

### 2. 四个高频场景的分工建议

| 任务类型 | 主力推荐 | 分工理由与配合方式 |
| --- | --- | --- |
| **复杂核心逻辑、疑难排错与大规模重构** | **Codex** | 让 GPT-6 Sol / Astra 处理深链路逻辑、状态机设计、并发问题和 PR 审查，给出干净可验证的补丁。 |
| **前端页面打磨、多仓全栈联调与视觉验收** | **Antigravity** | 用 Antigravity 2.0 把前后端目录放进同一个 Project，联调后直接用 `/browser` 截图核对样式、响应状态和控制台日志。 |
| **资料调研与跨设备长线项目推进** | **协同分工** | 本地仓库检索、生成报告文件并直接提交发布交给 Antigravity；需要电脑关机后继续在云端盯更新、在手机上随时补指令或维护共享页面时，交给 Codex + Dot + Space。[ChatGPT dots](https://learn.chatgpt.com/docs/dots) · [ChatGPT Space](https://learn.chatgpt.com/docs/space) |
| **高风险上线前双检与额度互补** | **交叉互审** | 一方遇到 5 小时配额触顶时随时切到另一方接力；更重要的是，让 Codex 写完核心后端代码后，用 Antigravity 里的 Gemini 或 Claude 模型做独立 Review 与端到端浏览器回归测试，能有效避开单一模型家族的思维盲区。 |

### 3. 给中文新手的 30 分钟最小可行起步清单

1. **先打通基础环境**：确认个人 Google 账号所在地区与 TUN 全局代理稳定，能正常登录 Antigravity 桌面端或 `agy` CLI；如果常用 VS Code 界面，顺手装好中文语言包。
2. **写好第一份通用 `AGENTS.md`**：在最常改的一个仓库根目录放上包含“简体中文回复 + 禁改范围 + 必跑测试命令”的精简版 `AGENTS.md`，同时让 Codex 与 Antigravity 读取生效。
3. **跑通一次“规划 → 执行 → 浏览器验收”闭环**：在 Antigravity 中用 `/plan` 做一个小页面改动，再用 `/browser` 让它自启动预览并截图自查；体验一次多模态闭环与 Artifacts 面板。
4. **建立双工具路由习惯**：遇到纯后台重逻辑或云端 PR 清理就丢给 Codex；遇到全栈联调、UI 走查或需要同台切模型对拍时切到 Antigravity，并在各自单独的 Git 分支上合流。

真正拉开人效差距的，从来不是电脑里多装了几个 AI 客户端，而是你有没有把项目规范沉淀成双方通用的 `AGENTS.md` 与 `SKILL.md`，再把“深推理重构”和“多模态联调验收”分别交给最擅长的那一半。
