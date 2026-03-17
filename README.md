# Cursor Skills

Cursor Agent Skills 共享仓库，可在多个项目中通过 Git Submodule 引用。

## 包含的 Skills

- **runlocal** - 本地运行项目指南
- **multi-agent-workflow** - 多 Agent 协作开发流程

## 在项目中使用（Submodule）

```bash
# 添加 submodule
git submodule add https://github.com/你的用户名/cursor-skills.git .cursor/skills

# 克隆项目后初始化 submodule
git submodule update --init --recursive
```

## 推送到远程仓库

首次将 cursor-skills 推送到 GitHub/GitLab 时：

```bash
cd cursor-skills
git remote add origin https://github.com/你的用户名/cursor-skills.git
git push -u origin main
```

然后在 clever-tour 中更新 submodule 的远程 URL：

```bash
cd clever-tour
git config submodule..cursor/skills.url https://github.com/你的用户名/cursor-skills.git
git submodule sync
```
