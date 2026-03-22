# Gemini Bridge 研究笔记

调研时间：2026-03-22
目的：CC 作为 Leader 协调 Gemini 完成应用级 UI 设计

---

## 1. 社区对"CC 前端审美"的共识

### 核心判断
> "I love Claude Code when I use it for backend, but it's still **awful in the frontend side compared to Gemini**."
> — u/h4yfans, r/ClaudeCode

> "Opus 4.6 能 one-shot 80% 的复杂 UI，但最后 20% 还是要人调。"
> — r/ClaudeAI 社区共识 (1700 赞帖)

### AI Slop 问题
Claude 默认前端输出特征：Inter 字体、紫色渐变、四卡片布局、安全中性色。
原因：distributional convergence — 模型采样训练数据中高概率的"安全"设计选择。

---

## 2. 多 Agent 编排现状

### 社区态度
- 多 agent 编排帖子下高赞评论："how to produce extra sloppy AI factory"
- 社区对复杂编排持怀疑态度
- 真正在用的人方案都很简单：文件传上下文，bash 调 CLI

### 已验证的模式

#### 文件系统即协议（u/adigrazia80, 37 赞）
- 用 markdown 文件（CLAUDE.md, SESSION_LOG.md）在 agent 间传递上下文
- Claude 干主活，GPT/Codex 做 review
- 帖子: https://www.reddit.com/r/ChatGPTPro/comments/1rvx796/

#### 5 阶段流水线（u/gamgeethegreatest）
```
Claude 规划 → Codex 审查计划 → Codex 实现 → Claude review → Gemini 写日志
```
"Still probably needs work, but it's running."

#### VibeHQ 合约驱动（u/GGwithRabbit）
- 每个 agent 真实 CLI 实例，通过 WebSocket 通信
- 合约签字后才开始写代码
- 社区反应冷淡（42% upvote）
- 帖子: https://www.reddit.com/r/LocalLLaMA/comments/1rhcckv/

### 并发上限
- 笔记本上 5-7 个并发 agent 是实际上限
- 超过后 rate limit + merge conflict + review 瓶颈吃掉收益

---

## 3. 现有工具评估

### CC 调 Gemini 的方式

| 方案 | 优点 | 缺点 | 适合场景 |
|------|------|------|---------|
| **Gemini CLI** (`gemini -p`) | 用 Pro 订阅配额、零中间层、稳定 | 需本地安装 | 日常使用 |
| **Gemini MCP** (RLabs) | CC 内直接调用、37 个工具 | MCP 坑多、走 API 不是 Pro 配额 | API 场景 |
| **Custom Subagent** | 灵活、可定制 | 本质还是包装 CLI 调用 | 自动化场景 |
| **SSH 远程** | 不需要本地装 | 网络延迟、SSH 依赖 | 特殊环境 |

### Gemini MCP Server (RLabs)
- GitHub: https://github.com/RLabs-Inc/gemini-mcp
- 37 个工具，包括 gemini-query, gemini-generate-image, gemini-search
- 一行安装: `claude mcp add gemini -s user --env GEMINI_API_KEY=key -- npx -y @rlabs-inc/gemini-mcp`
- **注意**：走 API key，不是 Pro 订阅配额

### Claude Squad
- GitHub: https://github.com/smtg-ai/claude-squad
- tmux + git worktree 管理多 agent
- 支持 Claude Code, Codex, Gemini, Aider
- `brew install claude-squad`
- 适合并行分工，不适合串行创意协作

### AMUX
- GitHub: https://github.com/mixpeek/amux
- 大规模并行（几十个 agent）
- Web dashboard + SQLite kanban
- 太重，不适合当前需求

### AWS CLI Agent Orchestrator (CAO)
- 企业级层级编排
- 计划支持 Gemini CLI，但目前未实现
- https://aws.amazon.com/blogs/opensource/introducing-cli-agent-orchestrator-transforming-developer-cli-tools-into-a-multi-agent-powerhouse/

---

## 4. 前端设计 Skills 评估

### Anthropic 官方 frontend-design
- 27 万+ 安装量
- 解决 AI slop，建立设计方向后再编码
- 社区评价两极分化：有人说 magic，有人说 "looks like dog sh"
- GitHub: https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md
- Blog: https://claude.com/blog/improving-frontend-design-through-skills
- Reddit: https://www.reddit.com/r/ClaudeCode/comments/1p8qz7v/

### interface-design（社区最佳）
- 作者 Dammyjay93，8 年产品设计经验
- "Decisions compound. A spacing value chosen once becomes a pattern."
- 配合 Opus 4.6 效果显著
- GitHub: https://github.com/Dammyjay93/interface-design
- Reddit: https://www.reddit.com/r/ClaudeAI/comments/1r0ie1y/

### UI/UX Pro Max
- 50+ UI 风格、97 色板、57 字体配对
- 可搜索的设计数据库
- 官网: https://ui-ux-pro-max-skill.nextlevelbuilder.io/

### 推荐链式工作流
```
/frontend-design → 设计方向 + 代码
/baseline-ui     → 去 AI slop
/fixing-accessibility → 无障碍
/fixing-motion-performance → 动效性能
```

---

## 5. 翻译层设计

### Anthropic 官方推荐的意图提取模式

"Interview-then-spec" 工作流：
```
"我想做 [简述]。用 AskUserQuestion 工具详细采访我。
问技术实现、UI/UX、边界情况、取舍。别问显然的问题，
挖我没想到的难点。采访完写一份完整 spec 到 SPEC.md。"
```

来源: https://code.claude.com/docs/en/best-practices

### Brief 结构化格式（参考 Anthropic prompt 最佳实践）

```
## INSTRUCTIONS — 做什么、怎么表现
## CONTEXT — 背景信息、当前代码
## TASK — 具体请求
## OUTPUT FORMAT — 期望的输出结构
```

来源: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

### 关键原则
- 每个 agent prompt 必须自包含（没有共享上下文）
- 约束功能，释放形式
- 描述问题而非方案

---

## 6. 自迭代 Loop

### CC 已有能力
- `webapp-testing` skill：Playwright 驱动浏览器
- 截图 → CC 视觉分析 → 判断 → 继续改
- 可用 `/loop` skill 做定时轮询

### 实际限制
- CC 能判断功能性问题（按钮不能点、布局错乱）
- CC 不能可靠判断审美问题
- 建议：功能验证自动化，审美判断留给人

---

## 7. 费用结构

| 服务 | 费用 | 配额 |
|------|------|------|
| Gemini CLI (Pro 订阅) | 已包含在 Google One AI Premium ($19.99/月) | Pro 级配额 |
| Gemini API (AI Studio) | 免费层有限额 | 60 RPM / 1000 RPD (免费) |
| Claude Code (Pro) | $20/月 | 有使用限制 |
| Claude Code (Max) | $100-200/月 | 更高限额 |

---

## 8. 关键结论

1. **没有现成的 CC→Gemini 串行创意协作方案**——社区做的都是并行分工
2. **零件都有**：Gemini CLI、custom subagent、brief 模板、Playwright 截图、git diff
3. **CC 前端审美确实不如 Gemini**——社区共识，不是主观偏见
4. **但 CC + 好的 design skill + Opus 4.6 能到 80%**——先试上限再加复杂度
5. **翻译层是核心价值**——这东西没法通用化，需要按项目特性打磨
6. **MCP 现阶段坑多**——社区普遍反馈不稳定，简单 bash 调用更可靠
7. **Pro 订阅用 Gemini CLI 走 Google 账号登录**——不需要 API key

---

## 9. 所有 Sources

### 文章 & 教程
- [How I Orchestrate Claude Code, Codex, and Gemini CLI as a Swarm](https://dev.to/elophanto/how-i-orchestrate-claude-code-codex-and-gemini-cli-as-a-swarm-4p3c)
- [How to Orchestrate AI CLI Agents with Claude Code](https://www.365iwebdesign.co.uk/news/2026/01/29/orchestrate-ai-agents-claude-code/)
- [Agentmaxxing: Run Multiple AI Agents in Parallel](https://vibecoding.app/blog/agentmaxxing)
- [Agentic Coding 2026 Guide](https://halallens.no/en/blog/agentic-coding-in-2026-the-complete-guide-to-plugins-multi-model-orchestration-and-ai-agent-teams)
- [The Dual-Agent Workflow: Gemini CLI + Claude Code](https://medium.com/@slayerfifahamburg/the-dual-agent-workflow-how-to-pair-gemini-cli-and-claude-code-for-autonomous-code-evolution-f8f94900b6fc)
- [Anthropic Blog: Improving frontend design through Skills](https://claude.com/blog/improving-frontend-design-through-skills)
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices)
- [Create a Gemini CLI Powered Subagent - egghead.io](https://egghead.io/create-a-gemini-cli-powered-subagent-in-claude-code~adkge)
- [AI Coding Tools: Gemini as Subagent](https://aicodingtools.blog/en/claude-code/gemini-cli-as-subagent-of-claude-code)
- [Claude & Gemini Collaboration Experiment Guide](https://smartscope.blog/en/generative-ai/claude/claude-gemini-collaboration-guide/)

### GitHub 项目
- [RLabs Gemini MCP Server](https://github.com/RLabs-Inc/gemini-mcp)
- [Claude Squad](https://github.com/smtg-ai/claude-squad)
- [Claude Octopus](https://github.com/nyldn/claude-octopus)
- [interface-design skill](https://github.com/Dammyjay93/interface-design)
- [Official frontend-design SKILL.md](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)
- [Using Gemini as MCP Sub-Agent (Gist)](https://gist.github.com/lance0/3a855cdacb9168eaef214ce879b3b5d3)
- [Claude Code Bridge](https://github.com/bfly123/claude_code_bridge)

### Reddit 讨论
- [Opus 4.6 one-shotting complex UI (1700 赞)](https://www.reddit.com/r/ClaudeAI/comments/1r0ie1y/)
- [frontend-design plugin magic (633 赞)](https://www.reddit.com/r/ClaudeCode/comments/1p8qz7v/)
- [Multi-agent workflow with GPT+Claude+Gemini](https://www.reddit.com/r/ChatGPTPro/comments/1rvx796/)
- [VibeHQ multi-agent platform](https://www.reddit.com/r/LocalLLaMA/comments/1rhcckv/)
- [Open-source AI coding agent orchestrator](https://www.reddit.com/r/ClaudeAI/comments/1q21k3t/)
- [25 Claude Code Tips](https://www.reddit.com/r/ClaudeAI/comments/1qgccgs/)
- [Claude Code is a Beast (6 months)](https://www.reddit.com/r/ClaudeAI/comments/1oivjvm/)

### 其他
- [AWS CLI Agent Orchestrator](https://aws.amazon.com/blogs/opensource/introducing-cli-agent-orchestrator-transforming-developer-cli-tools-into-a-multi-agent-powerhouse/)
- [Claude-Gemini Collaborative MCP](https://lobehub.com/mcp/jamiewonderchild-claude-gemini-mcp)
- [Gemini MCP via Composio](https://composio.dev/toolkits/gemini/framework/claude-code)
- [UI/UX Pro Max](https://ui-ux-pro-max-skill.nextlevelbuilder.io/)
- [Claude Code Custom Subagents Docs](https://code.claude.com/docs/en/sub-agents)
