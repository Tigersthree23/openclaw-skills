---
name: amap
description: Amap (高德地图) API integration for geocoding, reverse geocoding, POI search, and route planning. Use for location-based services, address resolution, nearby searches, and distance calculation.
---

# Amap (高德地图)

高德地图 API 集成技能 - 用于地理编码、地址解析、周边搜索、路径规划等。

## 配置

### API Key
- **平台**: https://lbs.amap.com/
- **控制台**: https://console.amap.com/
- **免费额度**: 30万次/日（个人开发者）

### 获取 API Key
1. 注册/登录高德开放平台
2. 进入控制台
3. 创建应用
4. 添加 Key（选择「Web服务」）

## 快速开始

### 地理编码（地址 → 坐标）
```python
# 老河口市光化办事处
result = geocode("老河口市光化办事处")
# {lng: 111.6737, lat: 32.3845}
```

### 逆地理编码（坐标 → 地址）
```python
# 坐标转地址
result = reverse_geocode(111.6737, 32.3845)
# {address: "湖北省襄阳市老河口市光化办事处"}
```

### 周边搜索
```python
# 搜索周边 POI
result = search_around("银行", 111.6737, 32.3845, radius=1000)
# 返回附近的银行列表
```

### 距离测量
```python
# 计算两点距离
result = get_distance(
    "111.6737,32.3845",  # 老河口市
    "114.3055,38.0428"   # 石家庄市
)
# {distance: 324000米, duration: 14400秒}
```

## 使用场景

### 1. 地址解析
- 将地址转换为坐标
- 坐标转换为地址
- 批量地址处理

### 2. POI 搜索
- 搜索指定类型的 POI
- 周边设施查询
- 区域数据收集

### 3. 路径规划
- 计算两点距离
- 规划最优路径
- 估算时间和成本

### 4. 位置服务
- 位置标注
- 地图展示
- 区域分析

## 应用示例

### 经济数据地理化
```python
# 老河口市各乡镇坐标
towns = ["光化办事处", "洪山嘴镇", "李楼镇", "仙人渡镇"]
for town in towns:
    coords = geocode(f"老河口市{town}")
    town_data[town] = coords
```

### 周边服务分析
```python
# 分析老河口市周边的商业设施
categories = ["银行", "医院", "学校", "超市", "餐厅"]
for category in categories:
    pois = search_around(category, 111.6737, 32.3845, radius=3000)
    print(f"{category}: {len(pois)} 个")
```

## 限制和注意事项

1. **API Key 安全** - 不要公开
2. **调用频率** - 30万次/日限制
3. **坐标系统** - GCJ-02 与 GPS 有偏移
4. **QPS 限制** - 根据服务等级

## 参考

- 高德开放平台：https://lbs.amap.com/
- API 文档：https://lbs.amap.com/api/webservice/guide/
- JavaScript API：https://lbs.amap.com/api/javascript-api/summary

---

*技能版本: 2.0.0*
*最后更新: 2026-02-05*
