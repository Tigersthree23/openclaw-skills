# OpenClaw Skills

规范化的 OpenClaw 技能集合，经过优化和升级，符合 skill-creator 最佳实践。

## 🎯 特点

- ✅ **标准化** - 所有技能符合 skill-creator 标准
- ✅ **文档化** - 完整的 README 和示例
- ✅ **优化** - 基于实际使用经验优化
- ✅ **开源** - MIT 许可，自由使用和修改

## 📦 包含技能

### 1. [Airtable](skills/airtable/)
**数据库集成** - 三表管理系统
- 任务表：用户任务清单
- 工作日志：工作记录
- AI助手工作日志：AI 自主任务

### 2. [Browser-auto](skills/browser-auto/)
**浏览器自动化** - 完全自动化，无需扩展
- openclaw profile：独立浏览器
- 自动导航、截图、快照
- 桌面快捷方式

### 3. [GitHub](skills/github/)
**GitHub CLI 集成** - 代码仓库管理
- Issues 和 PR 管理
- CI/CD 状态检查
- 新手学习路径

### 4. [Self-evolution](skills/self-evolution/)
**自我进化系统** - 持续学习优化
- 搜索社区最佳实践
- 进化循环
- 记录进化日志
- 定期任务

### 5. [Amap](skills/amap/)
**高德地图 API** - 地理位置服务
- 地址转坐标
- 周边搜索
- 距离测量
- 路径规划

## 🚀 快速开始

### 安装技能
```bash
# 克隆仓库
git clone https://github.com/<username>/openclaw-skills.git
cd openclaw-skills

# 复制到 OpenClaw workspace
cp -r skills/* /home/zf/.openclaw/workspace/skills/
```

### 使用技能
```bash
# 技能会自动被 OpenClaw 发现和使用
# 在对话中直接说"使用 airtable 技能..."
```

## 📖 文档

### [入门指南](docs/getting-started.md)
- 环境配置
- 创建技能
- 测试技能
- 发布技能

### [技能结构](docs/skill-structure.md)
- 技能目录结构
- SKILL.md 格式
- 最佳实践

### [最佳实践](docs/best-practices.md)
- 编写原则
- 文档优化
- 版本管理

## 📋 更新日志

查看 [CHANGELOG.md](CHANGELOG.md)

## 🤝 贡献

欢迎提交 PR 和 Issue！

## 📄 许可

MIT License

---

**OpenClaw Skills - 让技能更规范！** 🚀
