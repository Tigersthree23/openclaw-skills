---
name: airtable
description: Airtable API integration with managed OAuth. Use for reading, creating, updating, and deleting Airtable records, or querying data with filter formulas.
---

# Airtable

Airtable 集成技能 - 使用 Maton API 管理 Airtable bases、表格和记录。

## 配置

### API Key
**位置：** `~/.openclaw/credentials/airtable_api_key`

### Bases
- **效率管家** (appGvmBfBYWJ61Pk6)
  - 任务表
  - 工作日志
  - AI助手工作日志
- **Life** (appvZDwFsSykyGNA5)

## 快速开始

### 读取记录
```python
import os

api_key = os.path.expanduser("~/.openclaw/credentials/airtable_api_key")
base_id = "appGvmBfBYWJ61Pk6"  # 效率管家

# 使用 Maton API
curl -X GET "https://gateway.maton.ai/airtable/v0/{baseId}/{tableName}" \\
  -H "Authorization: Bearer $api_key" \\
  -H "Content-Type: application/json"
```

### 创建记录
```python
curl -X POST "https://gateway.maton.ai/airtable/v0/{baseId}/{tableName}" \\
  -H "Authorization: Bearer $api_key" \\
  -H "Content-Type: application/json" \\
  -d '{"records":[{"fields":{...}}]}'
```

## 使用场景

1. **任务管理** - 在任务表中创建、更新任务
2. **工作记录** - 自动记录工作日志
3. **数据存储** - 结构化数据存储和检索
4. **自动化** - 结合 cron 任务定期更新数据

## 三表逻辑

- **任务表** - 用户的任务和计划
- **工作日志** - 合作工作记录
- **AI助手工作日志** - AI 自主任务

详见: memory/three-tables-logic.md

## 参考

- Maton API 文档
- Airtable API 参考
- formulas 参考指南

---

**注意：** API Key 保存在本地，不要提交到 GitHub。
