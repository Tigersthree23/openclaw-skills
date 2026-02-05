# 技能结构说明

## 📁 标准技能结构

```
skill-name/
├── SKILL.md (必需)
│   ├── YAML frontmatter (必需)
│   │   ├── name: (必需)
│   │   └── description: (必需)
│   └── Markdown 内容 (必需)
└── 资源 (可选)
    ├── scripts/         # 可执行代码
    ├── references/      # 参考文档
    └── assets/         # 输出资源
```

## 📝 SKILL.md 格式

### YAML Frontmatter（必需）

```yaml
---
name: skill-name
description: 技能描述，说明技能的用途和触发条件
---
```

### 内容结构

#### 1. 简短介绍（1-2 段）
- 技能是什么
- 解决什么问题

#### 2. 快速开始（3-5 个代码示例）
- 最常见的用例
- 可直接运行的代码

#### 3. 核心功能（按优先级）
- 主要功能列表
- 使用场景
- 参数说明

#### 4. 使用场景（2-3 个实际例子）
- 真实应用场景
- 完整的工作流程

#### 5. 最佳实践（可选）
- 优化建议
- 常见问题
- 性能提示

#### 6. 参考（可选）
- 官方文档
- 相关资源
- 延伸阅读

## 🎯 编写原则

### 1. 简洁优先
- **Concise is Key**
- 只保留必要信息
- 避免"废话"

### 2. 清晰的描述
- description 字段必须说明：
  - 技能做什么
  - 什么时候使用
  - 特殊要求

### 3. 实用导向
- 提供可运行的示例
- 标注使用场景
- 添加最佳实践

### 4. 渐进式披露
- 核心内容在 SKILL.md
- 详细内容移到 references/
- 按需加载

## 📚 参考资料

### Skill Creator
- [Skill Creator 文档](../../.npm-global/lib/node_modules/openclaw/skills/skill-creator/SKILL.md)
- [最佳实践指南](../../.npm-global/lib/node_modules/openclaw/skills/skill-creator/references/best-practices.md)

### OpenClaw 文档
- [技能文档](https://docs.openclaw.ai/tools/skills)
- [技能配置](https://docs.openclaw.ai/gateway/configuration#agentsskills)

---

**遵循这些原则，你的技能会更加专业！** 🎯
