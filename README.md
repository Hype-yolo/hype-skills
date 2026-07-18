# hype-skills

16 岁，不会代码，用 AI 造东西。这个仓库放我做的 Claude Code skills。

## benchmark · 对标改写审查器

把「仿写像不像」拆成 16 个可检查的维度：内容、结构、语气、风格、受众、核心信息、数据、用词、情感逻辑、视角、修辞、词汇难度、句式节奏、立场、语体、场景。

两种模式：

- **诊断模式**：给它原文稿 + 你的仿写稿，16 项逐项对照。每项输出原文特征、仿写表现、匹配度、具体偏差、修改方向，最后按「必须先改 / 可以后改 / 不用改」排优先级。
- **产出模式**：给它一篇原文稿，它先拆 16 项，逐项问你这次要保留什么、改变什么，确认需求后才动笔仿写。

内置口播稿铁律：删预告式废话、9 成事实少评价、引用必须带人名机构年份数字、一个类比从头用到尾。

### 安装（三选一）

**方式一 · 让 AI 自己装（不用懂命令行）**

打开 Claude Code，把这句话发给它：

```
帮我安装这个 skill：https://github.com/Hype-yolo/hype-skills/tree/main/skills/benchmark
下载后放进 ~/.claude/skills/benchmark/
```

**方式二 · 一行命令**

```bash
npx skills add Hype-yolo/hype-skills
```

**方式三 · 手动**

下载 `skills/benchmark` 文件夹，放进 `~/.claude/skills/`，重启 Claude Code。

### 使用

输入 `/benchmark`，或直接说「对标诊断」「对标产出」。它会先问你用哪个模式。

### 致谢

对标方法论框架受 dontbesilent（东哥）启发；口播铁律部分来自我自己的创作实践。
