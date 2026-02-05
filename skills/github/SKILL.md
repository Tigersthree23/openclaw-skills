---
name: github
description: Interact with GitHub using gh CLI. Use gh issue, gh pr, gh run, and gh api for issues, pull requests, CI runs, and advanced queries.
---

# GitHub

GitHub 集成技能 - 使用 GitHub CLI 管理 issues、PRs、workflows 和代码仓库。

## 配置

### GitHub CLI
- **版本**: 2.86.0
- **安装日期**: 2026-02-05
- **状态**: ✅ 已安装

## 快速开始

### 认证
```bash
gh auth login
```

### Issues
```bash
# 列出 issues
gh issue list --repo owner/repo

# 创建 issue
gh issue create --repo owner/repo --title "Bug报告" --body "描述"

# 查看 issue
gh issue view 123 --repo owner/repo
```

### Pull Requests
```bash
# 列出 PRs
gh pr list --repo owner/repo

# 创建 PR
gh pr create --repo owner/repo --title "新功能" --body "描述"

# 查看 PR
gh pr view 55 --repo owner/repo

# 检查 CI
gh pr checks 55 --repo owner/repo
```

### 工作流
```bash
# 列出运行
gh run list --repo owner/repo --limit 10

# 查看运行
gh run view <run-id> --repo owner/repo

# 查看失败日志
gh run view <run-id> --repo owner/repo --log-failed
```

### API 查询
```bash
# 高级查询
gh api repos/owner/repo/pulls/55 --jq '.title, .state, .user.login'

# JSON 输出
gh issue list --repo owner/repo --json --jq '.[] | "\(.number): \(.title)"'
```

## 使用场景

1. **问题跟踪** - 创建和管理 issues
2. **代码审查** - 查看和审查 PRs
3. **CI/CD** - 检查工作流运行状态
4. **仓库管理** - 创建和管理仓库

## 常用命令

### 仓库操作
```bash
# 列出仓库
gh repo list

# 创建仓库
gh repo create my-project --public

# 查看仓库
gh repo view owner/repo
```

### Gist
```bash
# 列出
gh gist list

# 创建
gh gist create file.py --desc "Description"

# 编辑
gh gist edit <gist-id> file.txt
```

## 最佳实践

1. **始终指定 `--repo owner/repo`** - 在非 git 目录中
2. **使用 `--json` 输出** - 用于脚本处理
3. **使用 `--jq` 过滤** - 提取需要的信息
4. **查看帮助** - `gh <command> --help`

## 新手学习路径

1. **第 1 周**: 基础操作
   - 创建仓库
   - 修改文件
   - 提交代码

2. **第 2 周**: 分支管理
   - 创建分支
   - 合并 PR
   - 解决冲突

3. **第 3 周**: 协作功能
   - Issues 管理
   - Code Review
   - 团队协作

## 参考

- GitHub 文档: https://docs.github.com
- GitHub CLI: https://cli.github.com/
- GitHub Skills: https://skills.github.com/
