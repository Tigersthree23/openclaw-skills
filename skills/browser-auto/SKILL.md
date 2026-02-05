---
name: browser-auto
description: Browser automation using OpenClaw managed browser (openclaw profile). Fully automated without Chrome extension. Use for web navigation, screenshots, snapshots, data extraction, and UI automation.
---

# Browser Automation

浏览器自动化技能 - 使用 OpenClaw 托管的浏览器（openclaw profile）进行完全自动化，无需 Chrome 扩展。

## 配置

### Profile
- **openclaw**: 完全自动化的独立浏览器实例
- **cdpPort**: 18800
- **cdpUrl**: http://127.0.0.1:18800

### Chrome Profile
- **chrome**: 需要手动连接扩展
- **用于**: 日常使用

## 快速开始

### 启动浏览器
```bash
openclaw browser --browser-profile openclaw start
```

### 访问网页
```bash
openclaw browser --browser-profile openclaw open https://example.com
```

### 截图
```bash
openclaw browser --browser-profile openclaw screenshot --path /tmp/screenshot.png
```

### 页面快照
```bash
openclaw browser --browser-profile openclaw snapshot --format aria
```

### 交互操作
```bash
# 获取快照
openclaw browser --browser-profile openclav snapshot --refs aria

# 点击元素
openclaw browser --browser-profile openclav act --ref e12 --request '{"kind":"click"}'

# 输入文字
openclaw browser --browser-profile openclav act --ref e12 --request '{"kind":"type","text":"Hello"}'
```

## 核心功能

### 1. 完全自动化
- 不需要手动连接扩展
- 独立浏览器实例
- 后台运行

### 2. 导航控制
- 访问网页
- 列出标签页
- 关闭标签页

### 3. 数据提取
- 页面快照（aria/ai 格式）
- 截图（全页/元素）
- 提取文本

### 4. UI 交互
- 点击
- 输入
- 拖拽
- 滚动

## 使用场景

1. **网页自动化** - 自动访问网页、提取数据
2. **UI 测试** - 自动化测试 Web 界面
3. **截图记录** - 记录页面状态
4. **数据抓取** - 批量抓取网页数据

## 桌面快捷方式

**文件**: `~/Desktop/openclaw-browser.desktop`
**功能**: 双击启动浏览器

**脚本**: `~/Desktop/openclaw-browser-quick.sh`
**功能**: 启动并显示使用指南

## 最佳实践

1. **使用 openclaw profile** - 完全自动化
2. **添加错误重试** - 失败自动重试
3. **使用快照 refs** - 精确操作元素
4. **及时停止浏览器** - 节省资源

## 脚本

- `browser_helpers_v2.py` - 核心功能
- `n8n_automation.py` - N8N 自动化
- `feishu_automation.py` - 飞书自动化

## 参考

- Browser 文档: docs.openclaw.ai/tools/browser
- 故障排查: docs.openclaw.ai/tools/browser-linux-troubleshooting
