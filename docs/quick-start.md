# 5 分钟快速上手

## 前提条件

1. **安装 Claude Code**：参考 [官方文档](https://docs.anthropic.com/en/docs/claude-code/overview)
2. **有 API Key**：Anthropic 官方 API Key，或 DeepSeek 等兼容代理
3. **（可选）Node.js 环境**：Claude Code 本身需要

## 第一步：复制本仓库

```bash
git clone https://github.com/YOUR_USERNAME/claude-code-blog-factory.git
cd claude-code-blog-factory
```

## 第二步：配置 API Key

创建 `.claude/settings.local.json`（不会被 git 追踪）：

```json
{
  "permissions": {
    "allow": [
      "Glob(**/*)",
      "Read(**/*)",
      "Grep(**/*)",
      "WebSearch(**/*)",
      "WebFetch(**/*)"
    ]
  },
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.anthropic.com",
    "ANTHROPIC_API_KEY": "sk-ant-xxx",
    "ANTHROPIC_MODEL": "claude-sonnet-4-6"
  }
}
```

> 如果用 DeepSeek 代理，Base URL 改为 `https://api.deepseek.com/anthropic`，API Key 用 DeepSeek 的。

## 第三步：开始写第一篇文章

在项目目录下启动 Claude Code：

```bash
claude
```

然后输入：

```
我要写一篇关于 [你的主题] 的文章，帮我做选题判断
```

Claude 会自动按照 CLAUDE.md 中定义的 7 步流程开始工作。

## 第四步：跟着流程走

1. **选题判断** → Claude 输出 5 项标准评估表
2. 选题通过后说 `"生成文章骨架到 articles/[文章名]/01_structure.md"`
3. 骨架确认后说 `"写初稿到 articles/[文章名]/02_draft.md"`
4. 初稿完成后说 `"启动三轮并行审核"`
5. 审核通过后说 `"汇总修改意见并修改初稿"`
6. 修改后说 `"生成面试专栏 + 标题候选"`
7. 人工终审 → 你通读定稿

## 第五步：查看产出

每篇文章在 `articles/[文章名]/` 下生成四个文件：

```
articles/your-topic/
├── 01_structure.md    # 骨架设计
├── 02_draft.md        # 完整初稿
├── 03_interview.md    # 面试追问专栏
└── 04_titles.md       # 标题候选 5 个 + 推荐逻辑
```

## 实际案例

查看 `examples/example-article/` 目录，这是一篇关于 RAG（检索增强生成）的技术长文的完整产出。

## 常见问题

- **"我应该选哪个模型？"** → 推荐 Claude Sonnet 4.6，性价比最高。写初稿和审核都可以用 Sonnet。
- **"写一篇文章花多少钱？"** → 取决于文章长度和审核轮数。一篇 4000 字文章（含三轮审核）大约消耗 200K-500K tokens。
- **"能写中文吗？"** → 可以，本工作流针对中文技术长文设计。
- **"只能写技术文章吗？"** → 风格特征可定制。见 `docs/customization.md`。
