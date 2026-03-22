# Gemini Bridge Skill

CC 作为 Leader，驱动 Gemini 完成应用级 UI 设计的协作 skill。

## 架构

```
用户口喷 → CC 理解意图
         → CC 翻译为创意 brief（约束功能，释放形式）
         → CC 调 Gemini CLI / API 执行
         → CC 收集输出，写入文件，git diff 追踪变更
         → CC 截图验证（Playwright）
         → 不满意 → CC 组织下一轮 brief → Gemini
         → 满意 → 下一个任务
```

## 两种模式

### 自迭代模式（框架搭建阶段）
CC 自动循环：拆任务 → 生成 brief → 调 Gemini → 验证 → 下一个。
适用于：项目结构、路由、API、数据库、组件骨架、业务逻辑。

### 口喷模式（细节打磨阶段）
用户描述具体位置/组件的需求 → CC 翻译 → Gemini 改 → 用户确认。
适用于：视觉调整、布局微调、交互细节。

---

## 核心：翻译层

这是整个方案的灵魂。CC 不是简单传话，而是做"创意 brief"翻译。

### 翻译原则

1. **约束功能，释放形式**：锁定"保留哪些功能"，放开"怎么呈现"
2. **描述问题，不描述方案**："页面拥挤"而不是"padding 改成 24px"
3. **给参照物**：附上当前代码 + 截图描述 + 设计方向词
4. **限定输出格式**：要求 Gemini 只返回完整组件代码

### Brief 模板

```
## 上下文
- 项目类型：[应用类型，如"专业音频设备控制面板"]
- 技术栈：[React/Vue/etc + UI 框架]
- 设计语言：[如"专业工具感、深色主题、信息密度高但不拥挤"]

## 当前代码
[粘贴当前组件代码]

## 当前问题
[用户原话或 CC 的理解，描述性语言]

## 设计方向
- 整体感觉：[专业/简洁/科技感/etc]
- 参考风格：[如"类似 Ableton Live 的控制面板"]
- 绝对不要：[如"不要圆角卡片、不要渐变色"]

## 约束
- 必须保留的功能：[列出所有功能点]
- 技术限制：[如"必须用 Tailwind CSS"]
- 响应式要求：[如"仅桌面端"]

## 输出要求
只输出修改后的完整组件代码，不要解释。
```

### 翻译示例

| 用户说的 | CC 翻译给 Gemini 的 |
|---------|-------------------|
| "这个设置页太密了" | "重新设计布局和间距，目标：呼吸感、视觉层次清晰。保留所有字段。" |
| "感觉不够专业" | "调整视觉风格偏向专业工具。参考：DAW 软件界面。避免消费级产品的圆润风格。" |
| "这个导航不直觉" | "重新组织导航结构，目标：用户能在 2 秒内找到任何设置项。当前有 N 个一级分类。" |

---

## 调用 Gemini 的方式

### 方式 1：Gemini CLI（推荐，用 Pro 订阅配额）

```bash
# 安装
npm install -g @google/gemini-cli

# 登录 Google 账号（使用 Pro 订阅）
gemini auth login

# 单次调用
gemini -p "$(cat brief.md)"

# 带文件上下文
gemini -p "$(cat brief.md)" --files src/components/Settings.tsx
```

### 方式 2：Gemini MCP Server（备选，走 API）

```bash
# 安装 RLabs gemini-mcp
claude mcp add gemini -s user \
  --env GEMINI_API_KEY=你的key \
  -- npx -y @rlabs-inc/gemini-mcp

# CC 内直接调用 gemini-query 工具
```

### 方式 3：Custom Subagent

在 `.claude/agents/gemini-frontend.md` 创建：

```yaml
---
name: gemini-frontend
description: "前端 UI 创意实现。当需要创建或重设计应用界面时使用。"
tools: Bash, Read, Write
model: sonnet
---

你是 Gemini CLI 的代理。你的工作：

1. 接收 Claude 整理好的创意 brief
2. 将 brief 保存到临时文件
3. 用 `gemini -p "$(cat /tmp/gemini-brief.md)"` 发送给 Gemini
4. 收集 Gemini 的输出，原样返回给 Claude
5. 绝不自己做前端实现——只管理 Gemini CLI 的调用

关键 flags：
- `-p`：单次 prompt 执行
- `--files`：附加代码文件作为上下文
- `--yolo`：跳过确认（非破坏性操作时使用）
```

---

## 验证与迭代

### CC 自动验证（自迭代模式）

```
1. Gemini 返回代码 → CC 写入文件
2. CC 执行 git diff 查看变更范围
3. CC 启动 dev server（如果没运行）
4. CC 用 Playwright 截图
5. CC 检查：
   - 功能是否保留（按约束列表）
   - 布局是否合理（基本对齐、间距检查）
   - 是否有明显渲染错误
6. 如果有功能缺失或渲染错误 → 自动生成修正 brief → 再调 Gemini
7. 如果功能完整但审美需要人判断 → 截图展示给用户
```

### 人工验证（口喷模式）

CC 展示截图 + diff 摘要 → 用户说"左边再窄一点" → CC 翻译 → Gemini 改 → 再看。

---

## 前置 Skills（建议安装）

在 CC 端增强前端设计能力，即使不调 Gemini 也能提升输出质量：

### 1. interface-design（社区最佳实践）
```bash
npx skills add https://github.com/Dammyjay93/interface-design -y -g
```
- 8 年产品设计经验浓缩
- Design system 文件驱动
- 配合 Opus 4.6 可 one-shot 80% 的复杂 UI

### 2. frontend-design（Anthropic 官方）
```bash
npx skills add @anthropics/claude-code/frontend-design -y -g
```
- 27 万+ 安装量
- 解决 "AI slop" 问题（千篇一律的 Inter + 紫色渐变）
- 在编码前建立设计方向

### 3. ui-ux-pro-max（已安装）
- 50+ UI 风格、97 色板、57 字体配对
- 可搜索的设计数据库

### 4. 链式工作流（推荐顺序）
```
/frontend-design → 设计方向 + 代码
/baseline-ui → 去 AI slop
/fixing-accessibility → 无障碍
/fixing-motion-performance → 动效性能
```

---

## 适用场景

此 skill 专门针对**应用级 UI**，不是传统网页：

- 专业设备控制面板
- 设置/配置界面
- 单页工具应用
- 仪表板/监控界面

这类界面的特点：信息密度高、交互精确、功能驱动设计、通常深色主题。

---

## 实施路线

### Phase 1：验证 CC 自身上限
1. 装 `interface-design` + 官方 `frontend-design`
2. 用 Opus 4.6 跑一个实际应用页面
3. 评估：80% 满意度是否够用？

### Phase 2：搭建翻译层
4. 在 CLAUDE.md 或 custom command 中定义 brief 模板
5. 在目标电脑装 Gemini CLI，登录 Pro 账号
6. 创建 `.claude/agents/gemini-frontend.md`
7. 测试 CC → brief → Gemini → 代码 → 写入 → 截图 的完整链路

### Phase 3：打磨自迭代
8. 定义"自动通过"的检查规则（功能保留、无渲染错误）
9. 定义"需人工确认"的节点（审美判断）
10. 跑几个完整项目，迭代 brief 模板
