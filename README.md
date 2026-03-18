# Cursor Skills

Cursor Agent Skills 共享仓库，可在多个项目中通过 Git Submodule 引用。

## 包含的 Skills

- **runlocal** - 本地运行项目指南
- **multi-agent-workflow** - 多 Agent 协作开发流程

## 在项目中使用

### 方式 1：Symlink（非 git 项目或 monorepo）

clever-tour 等根目录无 git 的项目，使用符号链接：

```bash
ln -s /path/to/cursor-skills /path/to/clever-tour/.cursor/skills
```

### 方式 2：Submodule（项目根目录是 git 仓库时）

```bash
git submodule add https://github.com/你的用户名/cursor-skills.git .cursor/skills
git submodule update --init --recursive
```

## 推送到远程仓库

```bash
cd cursor-skills
git remote add origin https://github.com/你的用户名/cursor-skills.git
git push -u origin main
```
