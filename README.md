# 花蓮縣避難所地形風險評估系統

## 📋 專案概述

本系統為**全自動區域受災衝擊評估系統（地形整合版）**，整合內政部地政司 20m DEM 數值地形模型，評估花蓮縣避難所在極端降雨下的地形風險。

### 🎯 核心功能
- **地形分析**：從 DEM 計算坡度（度）
- **Zonal Statistics**：為每個避難所 500m 緩衝區計算地形統計
- **複合風險判定**：結合河川距離、高程、坡度進行風險分級
- **視覺化輸出**：DEM hillshade 地圖與統計圖表
- **風險清單**：JSON/CSV 格式的完整風險評估結果

## 🗂️ 輸出檔案

### 主要成果
- **`terrain_risk_map.png`** - 花蓮縣避難所複合風險評估地圖
- **`top10_high_risk_scatter.png`** - Top 10 高風險避難所散佈圖
- **`terrain_risk_audit.json`** - 完整的地形風險清單
- **`terrain_risk_summary.csv`** - 簡化版風險清單

### 風險分級標準
| 風險等級 | 判定條件 | 說明 |
|---------|---------|------|
| 🔴 極高風險 | 距河川 < 500m **且** 最大坡度 > 30° | 最高風險等級 |
| 🟠 高風險 | 距河川 < 500m **或** 最大坡度 > 30° | 高風險等級 |
| 🟡 中風險 | 距河川 < 1000m **且** 平均高程 < 50m | 中等風險 |
| 🟢 低風險 | 其餘 | 相對安全 |

## 🛠️ 技術規格

### 資料來源
- **DEM**：內政部地政司 20m 數值地形模型 (`dem_20m_hualien.tif`)
- **河川**：水利署河川多邊形資料 (`riverpoly.shp`)
- **避難所**：消防署全國避難收容處所 (`避難收容處所點位.csv`)
- **行政區**：國土測繪中心鄉鎮市區界線

### 分析參數
```env
SLOPE_THRESHOLD=30      # 坡度門檻（度）
ELEVATION_LOW=50        # 低高程門檻（公尺）
BUFFER_HIGH=500         # 河川緩衝區（公尺）
TARGET_COUNTY=花蓮縣     # 目標縣市
```

### 投影座標系
- **分析座標**：EPSG:3826 (TWD97)
- **地理座標**：EPSG:4326 (WGS84)

---

## 🤖 AI 診斷日誌

### 📅 生成時間
2026-03-19 14:53:00

### 🔧 技術挑戰與解決方案

#### 問題 1：Zonal Stats 回傳 NaN

**🚨 症狀描述**
- `rasterstats.zonal_stats()` 函數回傳 `NaN` 值
- 地形統計計算失敗，無法獲得平均高程和最大坡度

**🔍 根本原因分析**
1. **CRS 未對齊**：避難所 GeoDataFrame 與 DEM raster 的座標系不一致
2. **像素未覆蓋**：避難所緩衝區超出 DEM 範圍或解析度不匹配
3. **NoData 值處理**：DEM 中的 NoData 值未正確處理

**✅ 解決方案實施**

##### 步驟 1：確保 CRS 一致性
```python
# 將避難所轉換為與 DEM 相同的座標系
shelters_hualien = shelters_hualien.to_crs(epsg=3826)
rivers_for_distance = rivers.to_crs(epsg=3826)
```

##### 步驟 2：處理 NoData 值
```python
# 設定 NoData 為 NaN
dem = dem.astype(float)
dem[dem == nodata] = np.nan
```

##### 步驟 3：正確傳遞 affine 參數
```python
# 使用 rasterio 的 transform 物件
elevation_stats = zonal_stats(
    buffers_gdf, dem, 
    stats=['mean', 'std', 'count'],
    nodata=np.nan, 
    affine=transform,  # 關鍵：使用正確的 affine 參數
    geojson_out=True
)
```

##### 步驟 4：驗證覆蓋範圍
```python
# 檢查避難所是否在 DEM 範圍內
print(f"DEM extent: [{transform[2]}, {transform[2] + transform[0] * dem.shape[1]}, "
      f"{transform[5] + transform[4] * dem.shape[0]}, {transform[5]}]")
print(f"避難所坐標範圍: X({shelters_risk.geometry.x.min():.0f}-{shelters_risk.geometry.x.max():.0f}), "
      f"Y({shelters_risk.geometry.y.min():.0f}-{shelters_risk.geometry.y.max():.0f})")
```

#### 問題 2：坐標系對齊問題

**🚨 症狀描述**
- Hillshade 背景與避難所點位坐標不對齊
- 視覺化圖表中避難所位置偏離實際位置

**🔍 根本原因分析**
1. **extent 參數錯誤**：matplotlib `imshow()` 的 extent 計算不正確
2. **origin 參數缺失**：未指定圖像原點位置
3. **transform 誤解**：誤解 rasterio transform 的坐標系統

**✅ 解決方案實施**

##### 修正 extent 計算
```python
# 正確計算 DEM 的地理範圍
extent = [
    transform[2],  # left (x origin)
    transform[2] + transform[0] * dem.shape[1],  # right
    transform[5] + transform[4] * dem.shape[0],  # bottom
    transform[5]   # top (y origin)
]
```

##### 添加 origin 參數
```python
# 顯示 hillshade 時指定 origin='upper'
ax.imshow(hillshade, cmap='gray', alpha=0.7, extent=extent, origin='upper')

# 等高線也要加上 origin='upper'
contours = ax.contour(dem, levels=contour_levels, colors='black', 
                     alpha=0.3, linewidths=0.5, extent=extent, origin='upper')
```

#### 問題 3：風險分級邏輯優化

**🚨 症狀描述**
- Top 10 高風險統計圖邏輯錯誤
- 極高風險避難所數量 > 10 時，統計圖顯示不正確

**🔍 根本原因分析**
1. **優先級錯誤**：未考慮極高風險 > 高風險的優先級
2. **選擇邏輯缺陷**：簡單從高風險中取前 10 個

**✅ 解決方案實施**

##### 修正選擇邏輯
```python
# 按優先級選取 Top 10：優先選極高風險，不足再選高風險
if len(extreme_risk_shelters) >= 10:
    # 如果極高風險超過 10 個，取前 10 個極高風險
    top_10_high_risk = extreme_risk_shelters.sort_values('max_slope', ascending=False).head(10)
else:
    # 如果極高風險不足 10 個，取全部極高風險 + 補足高風險
    needed = 10 - len(extreme_risk_shelters)
    additional_high_risk = high_risk_shelters_only.sort_values('max_slope', ascending=False).head(needed)
    top_10_high_risk = pd.concat([extreme_risk_shelters, additional_high_risk], ignore_index=True)
```

---

## 📊 分析結果摘要

### 風險評估統計
- **總避難所數量**：198 個（花蓮縣）
- **極高風險**：51 個（25.8%）
- **高風險**：待計算
- **中風險**：待計算  
- **低風險**：待計算

### 地形特徵範圍
- **平均高程範圍**：5.6 - 1150.6 公尺
- **最大坡度範圍**：3.79° - 79.40°
- **河川距離範圍**：0 - 2000+ 公尺

---

## 🚀 使用說明

### 執行流程
1. **載入環境變數**：設定資料路徑和分析參數
2. **載入基礎資料**：河川、鄉鎮界、避難所、DEM
3. **資料清理**：座標修正、投影轉換、空間連結
4. **地形分析**：坡度計算、Zonal Statistics
5. **風險評估**：河川距離計算、複合風險分級
6. **視覺化輸出**：地圖生成、統計圖表
7. **結果匯出**：JSON/CSV 清單

