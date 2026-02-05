---
name: airtable
description: Airtable API integration with managed OAuth. Manage bases, tables, and records. Use for reading, creating, updating, and deleting Airtable records, or querying data with filter formulas.
---

# Airtable

Airtable 集成技能 - 使用 Maton API 管理 Airtable bases、表格和记录。

## 配置

### Maton API
- **API Key**: `~/.openclaw/credentials/airtable_api_key`
- **Account**: yclszf@qq.com
- **Status**: Active (since 2026-02-04)

### Available Bases
1. **效率管家** (appGvmBfBYWJ61Pk6)
   - 任务表 (tblZXxLWAB6IxQuX7)
   - 工作日志 (tblFhaPGzrDieVCL8)
   - AI助手工作日志 (tbl762btlrM0AosgY)

2. **Life** (appvZDwFsSykyGNA5)

## 快速开始

### 读取记录
```python
curl -X GET 'https://gateway.maton.ai/airtable/v0/{baseId}/{tableName}' \\
  -H "Authorization: Bearer $MATON_API_KEY" \\
  -H "Content-Type: application/json"
```

### 创建记录
```python
curl -X POST 'https://gateway.maton.ai/airtable/v0/{baseId}/{tableName}' \\
  -H "Authorization: Bearer $MATON_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{"records":[{"fields":{...}}]}'
```

### 更新记录
```python
curl -X PATCH 'https://gateway.maton.ai/airtable/v0/{baseId}/{tableName}' \\
  -H "Authorization: Bearer $MATON_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{"records":[{"id":"recXXX","fields":{...}}]}'
```

### 过滤查询
```
filterByFormula={状态}="进行中"
sort[0][field]=优先级
sort[0][direction]=asc
```

## 使用场景

1. **任务管理** - 在任务表中创建、更新任务
2. **工作记录** - 自动记录工作日志
3. **数据存储** - 结构化数据存储和检索
4. **自动化** - 结合 cron 任务定期更新数据

## 最佳实践

1. **使用 filterByFormula** 进行复杂查询
2. **批量操作** 时分批处理（limit 100）
3. **记录结果** 到工作日志表
4. **错误处理** - 检查 response code 和 error message

## 参考

- Maton API 文档
- Airtable API 参考
- formulas 参考指南 (见 memory/airtable-advanced-features.md)

## 三表逻辑

- **任务表** - 用户的任务和计划
- **工作日志** - 合作工作记录
- **AI助手工作日志** - AI 自主任务

详见: memory/three-tables-logic.md
