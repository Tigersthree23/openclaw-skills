# 入门指南

## 🚀 快速开始

### 1. 克隆仓库
```bash
git clone https://github.com/<username>/openclaw-skills.git
cd openclaw-skills
```

### 2. 浏览技能
```bash
ls skills/
# 或
open skills/
```

### 3. 使用技能
将技能复制到你的 OpenClaw workspace：
```bash
cp -r skills/airtable /home/zf/.openclaw/workspace/skills/
```

## 🔧 创建新技能

### 使用 skill-creator

#### 初始化技能
```bash
python3 /home/zf/.npm-global/lib/node_modules/openclaw/skills/skill-creator/scripts/init_skill.py my-skill --path .
```

#### 编辑 SKILL.md
```bash
vim skills/my-skill/SKILL.md
```

#### 添加资源
```bash
# 添加脚本
mkdir -p skills/my-skill/scripts
echo "#!/bin/bash" > skills/my-skill/scripts/do-something.sh

# 添加参考文档
mkdir -p skills/my-skill/references
echo "# 参考文档" > skills/my-skill/references/api.md
```

#### 打包技能
```bash
python3 /home/zf/.npm-global/lib/node_modules/openclaw/skills/skill-creator/scripts/package_skill.py skills/my-skill
```

## 📚 技能结构

### 标准结构
```
skill-name/
├── SKILL.md          # 技能定义（必需）
├── scripts/          # 可执行代码（可选）
├── references/       # 参考文档（可选）
└── assets/           # 输出资源（可选）
```

### SKILL.md 格式
```yaml
---
name: skill-name
description: 简短描述技能的用途
---
# 技能内容
```

## 🎯 最佳实践

### 1. 编写原则
- **简洁** - 只保留必要信息
- **清晰** - 描述要准确
- **实用** - 提供可运行的示例

### 2. Frontmatter
- **name** - 技能名称（小写字母、数字、连字符）
- **description** - 说明技能用途和触发条件

### 3. 内容组织
- 核心内容在 SKILL.md
- 详细内容放 references/
- 示例代码放 scripts/

### 4. 文件命名
- 只包含必要文件
- 避免 README.md、INSTALLATION_GUIDE.md 等
- 参考 skill-creator 指南

## 🔍 测试技能

### 本地测试
```bash
# 复制到 workspace
cp -r skills/my-skill /home/zf/.openclaw/workspace/skills/

# 在对话中测试
"使用 my-skill 技能处理..."
```

### 打包测试
```bash
# 验证技能
python3 /home/zf/.npm-global/lib/node_modules/openclaw/skills/skill-creator/scripts/package_skill.py skills/my-skill
```

## 📤 发布技能

### 到 ClawHub
```bash
# 登录 ClawHub
clawdhub login

# 发布技能
clawdhub publish skills/my-skill --slug my-skill --name "My Skill" --version "1.0.0" --changelog "Initial release"
```

### 到 GitHub
```bash
# 初始化 Git 仓库
cd /home/zf/.openclaw/workspace
git init
git add .
git commit -m "Add my-skill"

# 创建 GitHub 仓库
gh repo create openclaw-skills --public --description "OpenClaw Skills"

# 推送
git remote add origin https://github.com/<username>/openclaw-skills.git
git branch -M main
git push -u origin main
```

## 🎓 学习资源

- [Skill Creator 文档](../../.npm-global/lib/node_modules/openclaw/skills/skill-creator/SKILL.md)
- [最佳实践](../../.npm-global/lib/node_modules/openclaw/skills/skill-creator/references/best-practices.md)
- [OpenClaw 技能文档](https://docs.openclaw.ai/tools/skills)

---

**开始创建你的技能吧！** 🚀
