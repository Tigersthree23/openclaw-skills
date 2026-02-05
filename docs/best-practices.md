# 最佳实践

## 🎯 编写原则

### 1. 简洁优先
**"Concise is Key"**

- ✅ 只保留必要信息
- ❌ 避免冗余解释
- ❌ 不要重复已知的常识
- ❌ 避免过长的示例

### 2. 清晰的描述

**YAML frontmatter**
```yaml
---
name: skill-name
description: 技能描述，说明技能的用途和触发条件。当 Codex 需要使用这个技能时使用。
---
```

**描述要求：**
- 说明技能做什么
- 说明什么时候使用
- 包含触发关键词
- 特殊要求

**好的描述：**
```yaml
---
name: airtable
description: Airtable API integration with managed OAuth. Use for reading, creating, updating, and deleting Airtable records, or querying data with filter formulas.
---
```

**不好的描述：**
```yaml
---
name: my-skill
description: This is a skill that does something.
---
```

### 3. 渐进式披露

**三级加载系统：**
1. **Metadata** - 始终加载（~100 words）
2. **SKILL.md body** - 触发后加载（<5k words）
3. **Bundled resources** - 按需加载（无限）

**模式 1：高级指南 + 引用**
```markdown
# PDF Processing

## Quick start
Extract text with pdfplumber

## Advanced features
- **Form filling**: See [FORMS.md](FORMS.md)
- **API reference**: See [REFERENCE.md](REFERENCE.md)
```

**模式 2：领域特定组织**
```
skill/
├── SKILL.md (概览和导航)
└── references/
    ├── finance.md
    ├── sales.md
    └── marketing.md
```

### 4. 避免重复

**错误：**
```markdown
# SKILL.md
完整的 API 文档在这里...

# references/api-docs.md
同样的 API 文档...
```

**正确：**
```markdown
# SKILL.md
快速开始：主要 API 调用

## API 参考
详细文档见 [API 文档](references/api-docs.md)

# references/api-docs.md
完整的 API 文档...
```

## 📁 文件组织

### 必需文件
- **SKILL.md** - 唯一必需文件

### 可选文件
- **scripts/**** - 可执行代码
- **references/** - 参考文档
- **assets/** - 输出资源

### 不要包含的文件
- README.md
- INSTALLATION_GUIDE.md
- QUICK_REFERENCE.md
- CHANGELOG.md
- 其他辅助文档

## 🎓 内容编写

### 1. 快速开始
- 提供 3-5 个最常见的用例
- 代码可以直接运行
- 添加注释说明

### 2. 核心功能
- 按优先级组织
- 说明主要功能
- 标注使用场景

### 3. 使用场景
- 2-3 个真实场景
- 完整的工作流程
- 展示实际价值

### 4. 最佳实践
- 优化建议
- 常见问题
- 性能提示

## 🧪 测试

### 测试脚本
```python
#!/usr/bin/env python3
# test_skill.py

def test_skill():
    # 测试基本功能
    assert basic_feature() == expected

if __name__ == "__main__":
    test_skill()
```

### 验证技能
```bash
python3 /path/to/skill-creator/scripts/package_skill.py skills/my-skill
```

## 🚀 发布流程

### 1. 验证
```bash
python3 /home/zf/.npm-global/lib/node_modules/skill-creator/scripts/package_skill.py skills/my-skill
```

### 2. 发布到 ClawHub
```bash
clawdhub publish skills/my-skill --slug my-skill --version "1.0.0" --changelog "Initial release"
```

### 3. 更新
```bash
# 修改 SKILL.md
vim skills/my-skill/SKILL.md

# 重新打包
python3 /home/zf/.npm-global/lib/node_modules/skills/skill-creator/scripts/package_skill.py skills/my-skill

# 发布更新
clawdhub update my-skill --version 1.1.0
```

## 📊 版本管理

### 语义化版本
- **主版本**：重大变更（不兼容）
- **次版本**：新功能（向后兼容）
- **修订版本**：Bug 修复

### CHANGELOG.md
```markdown
## [1.0.0] - 2026-02-05
### Added
- 初始版本
```

---

**遵循这些最佳实践，创建专业级的技能！** ⭐
