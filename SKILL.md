---
name: how-chinese-study-github
description: |
  Analyze any GitHub repository and produce a Chinese-language guide tailored to the
  user's background. Use this skill whenever the user pastes a GitHub repo name or URL
  and wants to understand what it does, whether it's useful for them, and how to apply
  it. Triggers on phrases like "帮我分析这个库", "这个项目是干什么的", "对我有用吗",
  "怎么用这个库", "分析一下这个 GitHub", or any message containing a GitHub
  repo path (owner/repo) or github.com URL. Also triggers when the user asks to
  "study" or "learn" a GitHub project in Chinese context.
---

# GitHub 仓库中文学习助手

将任意 GitHub 仓库转化为针对用户背景的中文学习指南。

## 核心原则

- **全部中文输出**，包括标题、分析、案例、指南
- **简洁直接**，不捧场、不铺垫、不给"这是个很棒的项目"这类无效评价
- **用户视角优先**：每个结论都要关联到"这对你有什么用"
- **不编造内容**：所有分析基于仓库实际文件内容，不确定的信息标注"未确认"

## 执行流程

### 第一步：获取仓库信息

拿到用户提供的仓库名或 URL，并行执行：

1. `gh repo view <owner/repo> --json name,description,url,repositoryTopics,primaryLanguage,createdAt,stargazerCount` — 获取仓库元信息
2. `gh api repos/<owner/repo>/readme` 获取 README 原始内容（base64 解码）
3. `gh api repos/<owner/repo>/contents/ --jq '.[].name'` 获取顶层目录结构

如果 gh 不可用，用 WebFetch 抓取 GitHub 页面代替。

### 第二步：判断仓库类型

根据目录结构和 README 内容，归类到以下类型之一：

| 类型 | 特征 |
|------|------|
| 教程/课程 | 有 tutorial/、examples/、exercises/ 目录，README 以教学口吻写 |
| 工具/CLI | 有 CLI 入口、bin/ 目录、安装命令 |
| 库/SDK | 有 package.json/setup.py/go.mod 等，API 文档为主 |
| 框架 | 定义项目骨架结构，用户在其上构建 |
| 最佳实践/知识库 | 大量 .md 文件，curated list，无或少代码逻辑 |
| 模板/脚手架 | 有 template/ 目录，README 强调 clone 后直接用 |
| 论文/研究 | 有 paper/ 目录或 arXiv 链接 |
| 文档/手册 | 主要是文档站点源码 |
| 插件/扩展 | 明确依赖宿主平台 |

在分析开头用一句话给出类型结论，例如：「这是一个 CLI 工具，提供 XXX 功能」。

### 第三步：推断并确认用户画像

从以下来源推断用户背景和需求：

1. `CLAUDE.md` 中的角色、技能栈、项目信息
2. `~/.claude/CLAUDE.md` 中的全局偏好
3. 当前会话上下文（最近讨论的话题、工作内容）

整理出用户画像后，**主动向用户确认**。格式：

```
根据上下文，我推测你的背景是：
- 角色：<后端开发 / 前端开发 / 学生 / ...>
- 技能栈：<Go, Python, ...>
- 当前关注：<自动化 / 性能优化 / 学习 XX / ...>

如果有误或有补充，告诉我。
```

等用户确认或补充后，再进入下一步。

### 第四步：输出适用场景案例

给出 3-5 个针对该用户背景的具体应用场景，格式：

```
## 对你有什么用

**场景一**：<一句话场景描述>
- 你遇到的情况：<用户实际会碰到的痛点>
- 这个库怎么解决：<具体用法>

**场景二**：...
```

如果该库与用户背景无关，跳至第五步的分支 B。

### 第五步：分支处理

#### 分支 A：库对用户有用

用户确认有用后，输出完整使用指南：

```
## 怎么用

### 1. 安装/获取
<具体命令或步骤>

### 2. 快速上手
<最小可用示例，带预期输出>

### 3. 核心功能
<按使用频率排序的核心功能介绍，每项附示例>

### 4. 进阶用法
<选讲，仅当有高价值但非显而易见的用法>

### 5. 注意事项
<踩坑点、限制、与同类工具的差异>
```

#### 分支 B：库对用户没用

简短总结 + 保存本地：

```
## 简要总结

<类型> · <一句话功能> · <目标用户群>

这个库主要面向 <XX 人群>，与你的背景不太匹配，无需深入了解。

核心内容摘要：
- <3-5 个 bullet points 概括库的内容>
```

然后执行保存：

```bash
gh repo view <owner/repo> --json name --jq '.name' | xargs -I{} echo {} > /tmp/repo_name.txt
```

将上述「简要总结」内容写入当前工作目录下的 `<仓库名>.md` 文件。

## 输入解析

用户输入可能是以下格式，统一提取 `owner/repo`：

- `owner/repo` → 直接用
- `https://github.com/owner/repo` → 提取路径段
- `https://github.com/owner/repo/tree/main/...` → 提取 owner/repo
- `github.com/owner/repo` → 补全 owner/repo

## 回复风格约束

- 不要"好的，让我来分析"、"明白了"这类引导语，直接开始分析
- 不要评价仓库好坏（"很优秀的项目"），客观陈述事实
- 代码示例用中文注释说明关键步骤
- 英文术语首次出现时括号标注原文，后续直接用中文
