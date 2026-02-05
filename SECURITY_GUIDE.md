# 🔒 安全指南 - 保护隐私信息

## 🎯 目标
确保 GitHub 仓库不包含任何敏感信息

## 🔒 敏感信息检查清单

### 需要移除的敏感信息

#### Airtable
- ❌ `~/.openclaw/credentials/airtable_api_key`
- ❌ `personal_access_token`: "patWFWqmHULp4MNCd..."
- ❌ `base_id`: "appGvmBfBYWJ61Pk6"

#### Amap
- ❌ `~/.openclaw/credentials/amap_api_key`

#### 飞书
- ❌ `feishu_doc` 相关配置

#### 其他
- ❌ 个人账户信息
- ❌ API 端点
- ❌ 配置链接

## ✅ 安全措施

### 1. .gitignore 配置
```
# 配置文件
*.json
*.conf
config.local.yml

# 日志和临时文件
*.log
*.log.*

# Python 缓存
__pycache__/
*.pyc
*.pyo

# 虚拟环境
.venv/
venv/
ENV/

# 敏感目录
.openclaw/
credentials/
secrets/
*.key
*secret*
```

### 2. 技能文件清理

#### Airtable SKILL.md
**需要移除：**
```yaml
## 配置信息

### API Key
```

**替换为：**
```yaml
## 配置

### 环境变量
- `AIRTABLE_API_KEY` - Airtable API Key
- `BASE_ID` - Base ID

### 配置文件位置
- `~/.openclaw/credentials/`
- `~/.openclaw/openclaw.json`
```

#### Amap SKILL.md
**需要移除：**
```yaml
## API Key
```

**替换为：**
```yaml
## 配置

### 获取 API Key
1. 注册高德开放平台
2. 进入控制台
3. 创建应用
4. 添加 Key（选择「Web服务」）
```

### 3. 提交前检查

#### 自动化检查脚本
```bash
#!/bin/bash
echo "🔍 检查敏感信息..."

# 检查 API Keys
if grep -r "pat.*[a-zA-Z0-9]{40,}" SKILL.md 2>/dev/null; then
    echo "❌ 发现 API Key！"
    grep -rn "pat.*[a-zA-Z0-9]{40,}" SKILL.md
    echo ""
    echo "请移除 API Key 后再提交！"
    exit 1
fi

# 检查个人账户
if grep -r "yclszf@qq\|Johnny" SKILL.md 2>/dev/null; then
    echo "⚠️  发现个人账户信息"
    echo ""
    echo "建议：替换为通用示例"
fi

# 检查配置路径
if grep -r "\.openclaw/" SKILL.md 2>/dev/null; then
    echo "⚠️  发现本地路径引用"
    echo ""
    echo "建议：使用环境变量或占位符"
fi

echo "✅ 安全检查通过！"
```

### 4. 清理敏感信息

#### 清理 Airtable SKILL.md
```bash
# 备份
cp skills/airtable/SKILL.md skills/airtable/SKILL.md.bak

# 移除敏感信息
sed -i '/API Key.*:/d' skills/airtable/SKILL.md
sed -i '/personal_access_token:/d' skills/airtable/SKILL.md
sed -i '/pat[a-zA-Z0-9]{40,}/d' skills/airtable/SKILL.md
```

#### 清理 Amap SKILL.md
```bash
# 备份
cp skills/amap/SKILL.md skills/amap/SKILL.md.bak

# 移除 API Key 说明
sed -i '/### API Key/,/d' skills/amap/SKILL.md
sed -i '/api_key/d' skills/amap/SKILL.md
```

## 🚀 推荐的提交流程

### 第一次提交
```bash
cd /tmp/openclaw-skills

# 1. 安全检查
bash check_security.sh

# 2. 提交干净版本
git add .
git commit -m "feat: 添加 OpenClaw Skills

- 5 个规范化技能
- 完整文档体系
- 无敏感信息
- 准备发布
"

# 3. 推送到 GitHub
gh auth login
gh repo create openclaw-skills --public --description "OpenClaw Skills - 规范化的技能集合，无敏感信息"
git remote add origin https://github.com/<username>/openclaw-skills.git
git push -u origin main
```

### 后续更新
1. 在本地更新技能
2. 检查敏感信息
3. 提交更改
4. 推送更新

---

**安全第一，不要泄露个人信息！** 🔒
