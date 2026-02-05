# OpenClaw Skills

规范化的 OpenClaw 技能集合，包含实用技能和完整文档。

**注意：本仓库只包含技能定义和文档。所有敏感配置（API Keys、Tokens 等）保存在本地 `~/.openclaw/` 目录，不会上传到 GitHub。**

## 🎯 特点

- ✅ **标准化** - 所有技能符合 skill-creator 最佳实践
- ✅ **文档化** - 完整的 README 和示例
- ✅ **安全** - 无敏感信息，配置保存在本地
- ✅ **开源** - MIT 许可，自由使用和修改

## 🔒 安全说明

### 本地配置
所有敏感配置存储在：
- `~/.openclaw/credentials/` - API 密钥
- `~/.openclaw/openclaw.json` - 主配置文件

### 仓库内容
本仓库**不包含**：
- ❌ API Keys
- ❌ Access Tokens
- ❌ 个人信息
- ❌ 配置文件

### 安全措施
1. **不提交敏感信息**
   - `.gitignore` 已配置
   - `.openclaw/` 已排除
   - `credentials/` 已排除

2. **只包含技能定义**
   - SKILL.md（技能定义）
   - README.md（使用说明）
   - 其他文档

## 📦 包含技能

### 1. [Airtable](skills/airtable/SKILL.md)
**数据库集成** - 三表管理系统

**功能：**
- 任务管理
- 工作日志
- 数据存储

**配置：**
```bash
# 本地配置文件位置
~/.openclaw/credentials/airtable_api_key
~/.openclaw/openclaw.json
```

### 2. [Browser-auto](skills/browser-auto/SKILL.md)
**浏览器自动化** - 完全自动化

**功能：**
- 网页导航
- 截图和快照
- UI 自动化

**配置：**
```bash
# 浏览器配置在
~/.openclaw/openclaw.json
```

### 3. [GitHub](skills/github/SKILL.md)
**GitHub CLI** - 代码仓库管理

**功能：**
- Issues 管理
- PR 管理
- 工作流状态

**配置：**
```bash
# GitHub 配置
~/.gitconfig
~/.ghrc
```

### 4. [Self-evolution](skills/self-evolution/SKILL.md)
**自我进化** - 持续学习优化

**功能：**
- 搜索最佳实践
- 记录进化日志
- 优化工作流

**配置：**
```bash
# 进化日志位置
~/.openclaw/workspace/EVOLUTION.md
~/.openclaw/workspace/MEMORY.md
```

### 5. [Amap](skills/amap/SKILL.md)
**高德地图** - 地理位置 API

**功能：**
- 地理编码
- 周边搜索
- 距离计算

**配置：**
```bash
# API Key 位置（需要用户获取）
~/.openclaw/credentials/amap_api_key
```

## 🚀 快速开始

### 1. 克隆仓库
```bash
git clone https://github.com/<username>/openclaw-skills.git
cd openclaw-skills
```

### 2. 配置本地环境
```bash
# 复制技能到 workspace
cp -r skills/* /home/zf/.openclaw/workspace/skills/

# 添加本地配置（不提交到 Git）
# 在 ~/.openclaw/credentials/ 添加 API Keys
```

### 3. 使用技能
```bash
# 技能会自动被 OpenClaw 发现和使用
# 在对话中直接使用
```

## 📖 文档

### [入门指南](docs/getting-started.md)
- 环境配置
- 创建技能
- 测试技能
- 发布技能

### [技能结构](docs/skillstructure.md)
- 技能目录结构
- SKILL.md 格式
- 最佳实践

### [最佳实践](docs/best-practices.md)
- 编写原则
- 文档优化
- 版本管理
- 安全建议

## 🔒 安全最佳实践

### DO ✅
- ✅ 只提交 SKILL.md 和文档
- ✅ 使用环境变量存储敏感信息
- ✅ 更新 .gitignore 排除敏感文件
  - `.openclaw/`
  - `credentials/`
  - `*.json`
  - `*.key`
  - `*secret*`

### DON'T ❌
- ❌ 不要提交 API Keys
- ❌ 不要提交 Access Tokens
- ❌ 不要提交个人配置
- ❌ 不要提交账户信息

## 📋 更新日志

查看 [CHANGELOG.md](CHANGELOG.md)

## 🤝 贡献

欢迎提交 PR 和 Issue！

## 📄 许可

MIT License

---

**安全第一！技能只定义功能，配置在本地！** 🔒
