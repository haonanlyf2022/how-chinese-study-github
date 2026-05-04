# how-chinese-study-github

将任意 GitHub 仓库转化为针对你背景的中文学习指南 —— Claude Code Skill。

## 这是什么

一个 Claude Code skill，帮你快速理解 GitHub 上的开源项目。输入仓库名或 URL，自动：

1. 分析仓库内容，判断类型（教程/工具/库/框架/知识库…）
2. 结合你的背景，给出 3-5 个具体应用场景
3. 若对你有用，输出分步骤的中文使用指南
4. 若无用，简短总结 + 保存为本地 markdown 文件

## 安装

```bash
# 放入 Claude Code skills 目录
mkdir -p ~/.claude/skills/how-chinese-study-github
cp SKILL.md ~/.claude/skills/how-chinese-study-github/
```

## 使用

在 Claude Code 中输入：

```
帮我分析一下 https://github.com/xxx/yyy
```

或：

```
分析这个库 owner/repo
```

Skill 自动触发，全程中文输出。

## 依赖

- `gh` CLI（推荐），或 WebFetch 作为后备

## 示例

```
用户: affaan-m/everything-claude-code 帮我分析一下

Claude:
【类型】Claude Code 插件 + AI Agent 性能优化系统

根据上下文，推测你的背景：
- 角色：Claude Code 重度用户
- 当前关注：构建 skill、优化工作流
...

## 对你有什么用
场景一：参考 182 个 skill 写法，加速自己的 skill 开发
场景二：用预置 agent 做自动化代码审查
...
```

## License

MIT
