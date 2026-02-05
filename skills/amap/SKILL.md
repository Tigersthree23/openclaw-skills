---
name: amap
description: Amap (高德地图) API integration for geocoding, reverse geocoding, POI search, and route planning. Use for location-based services, address resolution, nearby searches, and distance calculation.
---

# Amap (高德地图)

高德地图 API 集成技能 - 用于地理编码、地址解析、周边搜索、路径规划等。

## 配置

### API Key
**获取方式：**
1. 注册高德开放平台
2. 进入控制台
3. 创建应用
4. 添加 Key（选择「Web服务」）

**存储位置：**
- `~/.openclaw/credentials/amap_api_key`

## 快速开始

### 地理编码（地址 → 坐标）
```python
import os

api_key = os.path.expanduser("~/.openclaw/credentials/amap_api_key")

# 使用高德 API
params = {
    "address": "老河口市光化办事处",
    "city": "老河口"
}

response = requests.get(
    "https://restapi.amap.com/v3/geocode/geo",
    params=params,
    headers={"key": api_key}
)

result = response.json()
print(result)
```

### 周边搜索
```python
params = {
    "keywords": "银行",
    "location": f"{lng},{lat}",
    "radius": "1000"
}

response = requests.get(
    "https://restapi.amap.com/v5/place/around",
    params=params,
    headers={"key": api_key}
)

for poi in response.json()['data']):
    print(f"{poi['name']} - {poi['distance']}米")
```

## 使用场景

1. **地址解析** - 将地址转换为坐标
2. **POI 搜索** - 搜索周边设施
3. **距离测量** - 计算两点距离
4. **路径规划** - 规划最优路径

## 参考

- 高德开放平台：https://lbs.amap.com/
- API 文档：https://lbs.amap.com/api/webservice/guide/
- JavaScript API：https://lbs.amap.com/api/javascript-api/summary

---

**注意：** API Key 保存在本地 `~/.openclaw/credentials/`，不要提交到 GitHub。
