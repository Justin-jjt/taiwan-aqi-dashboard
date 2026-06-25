# 🌬️ 台灣空氣品質即時監測儀表板

> 透過網路爬蟲技術即時抓取環保署公開資料，以互動式儀表板呈現全台空氣品質狀況

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Leaflet.js-1.9.4-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Chart.js-4.4.0-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge" alt="Status" />
</p>

---

## 📖 專案簡介

台灣地處亞熱帶，受季風、地形與工業排放等因素影響，空氣品質一直是民眾關心的重要議題。然而，環境部提供的即時監測資料雖然公開透明，卻缺乏直覺且友善的視覺化呈現方式，一般使用者難以快速掌握全台空品概況。

本專案以 **Python 網路爬蟲** 自動抓取環境部環境資料開放平臺之即時空品監測數據，經由資料清洗與統計分析後，透過 **互動式前端儀表板** 呈現全台超過 80 座監測站的即時空氣品質資訊。使用者可於地圖上直覺地瀏覽各站點的 AQI 指標，並透過多種圖表進行深入分析。

此專案展示了完整的 **資料工程流水線**（Data Pipeline）：從資料擷取（Web Scraping）、資料處理（Data Processing）到資料視覺化（Data Visualization），涵蓋後端爬蟲開發與前端互動式介面設計，體現資訊工程學系學生在實務專案中整合多項技術的能力。

## ✨ 功能特色

| 功能 | 說明 |
|:---:|:---|
| 🕷️ **自動化爬蟲** | Python 爬蟲自動抓取環保署即時空品資料，支援排程執行 |
| 🗺️ **互動式地圖** | 基於 Leaflet.js 的台灣地圖，80+ 監測站即時標記與彈出資訊 |
| 📊 **多維度圖表** | 直方圖、雷達圖、圓餅圖、長條圖等多種視覺化呈現 |
| 🎨 **深色主題設計** | 精美 Glassmorphism 玻璃擬態質感 UI 設計 |
| 📱 **響應式佈局** | 完全支援桌面、平板與行動裝置瀏覽 |
| 🔍 **搜尋與篩選** | 站點名稱搜尋、依縣市或 AQI 等級篩選 |
| 📋 **即時排行榜** | 空氣品質最佳 / 最差站點排名一覽 |
| 📥 **離線展示** | 內建範例資料，無需網路即可展示完整儀表板 |

## 🖼️ 畫面截圖

<p align="center">
  <em>🚧 部署後將於此處加入實際截圖 🚧</em>
</p>

> **儀表板主畫面** — 互動式台灣地圖搭配即時 AQI 指標卡片  
> **數據分析面板** — 多維度圖表呈現空品統計資訊  
> **行動裝置視圖** — 完整響應式設計，行動端同樣流暢  

## 🛠️ 技術架構

```
┌─────────────────────────────────────────────────────────┐
│                    使用者瀏覽器                           │
│  ┌─────────┐  ┌──────────┐  ┌───────────┐              │
│  │ Leaflet │  │ Chart.js │  │ Dashboard │              │
│  │   Map   │  │  Charts  │  │    UI     │              │
│  └────┬────┘  └────┬─────┘  └─────┬─────┘              │
│       └─────────────┼─────────────┘                     │
│                     │ 讀取 JSON 資料                     │
└─────────────────────┼───────────────────────────────────┘
                      │
        ┌─────────────▼──────────────┐
        │   dashboard/data/*.json    │
        │     (處理後結構化資料)       │
        └─────────────▲──────────────┘
                      │
        ┌─────────────┴──────────────┐
        │   📦 資料處理模組            │
        │   data_processor.py        │
        │   • 資料清洗與驗證           │
        │   • 統計分析計算             │
        │   • JSON 格式轉換           │
        └─────────────▲──────────────┘
                      │
        ┌─────────────┴──────────────┐
        │   🕷️ 爬蟲模組              │
        │   aqi_scraper.py           │
        │   • HTTP 請求管理           │
        │   • HTML / JSON 解析        │
        │   • 錯誤處理與重試機制       │
        └─────────────▲──────────────┘
                      │
        ┌─────────────┴──────────────┐
        │   🌐 環境部開放資料平臺      │
        │   data.moenv.gov.tw        │
        └────────────────────────────┘
```

### 使用技術

| 類別 | 技術 | 版本 | 用途 |
|:---|:---|:---:|:---|
| 🐍 爬蟲引擎 | Python `requests` | ≥ 2.28 | 發送 HTTP 請求取得網頁資料 |
| 🔍 HTML 解析 | `BeautifulSoup4` | ≥ 4.11 | 解析 HTML 結構並擷取目標資料 |
| 📊 資料處理 | `pandas` | ≥ 1.5 | DataFrame 操作、資料清洗與統計分析 |
| 🗺️ 互動地圖 | Leaflet.js | 1.9.4 | 台灣地圖渲染與監測站標記互動 |
| 📈 數據圖表 | Chart.js | 4.4.0 | 直方圖、雷達圖、圓餅圖等視覺化圖表 |
| 🎨 前端技術 | HTML5 / CSS3 / ES6+ | — | 響應式佈局、Glassmorphism UI、DOM 操控 |

## 📂 專案結構

```
taiwan-aqi-dashboard/
│
├── 📄 README.md                    # 專案說明文件
├── 📄 LICENSE                      # MIT 授權條款
├── 📄 requirements.txt             # Python 依賴套件
├── 📄 .gitignore                   # Git 忽略規則
│
├── 📁 scraper/                     # 🕷️ 爬蟲模組
│   ├── aqi_scraper.py              #    主爬蟲程式
│   ├── data_processor.py           #    資料處理與分析
│   ├── config.py                   #    爬蟲設定檔
│   └── data/                       #    原始資料儲存目錄
│       └── .gitkeep
│
├── 📁 dashboard/                   # 🖥️ 前端儀表板
│   ├── index.html                  #    主頁面
│   ├── css/
│   │   └── style.css               #    樣式表（深色主題 + Glassmorphism）
│   ├── js/
│   │   ├── app.js                  #    主應用邏輯
│   │   ├── map.js                  #    Leaflet 地圖模組
│   │   └── charts.js              #    Chart.js 圖表模組
│   └── data/
│       └── sample_data.json        #    範例資料（離線展示用）
│
└── 📁 docs/                        # 📚 文件
    └── technical_report.md         #    技術報告
```

## 🚀 快速開始

### 環境需求

- **Python** 3.8 以上
- **pip** 套件管理工具
- 現代瀏覽器（Chrome / Firefox / Edge）

### 安裝步驟

**1. Clone 此專案**

```bash
git clone https://github.com/justinliu037/taiwan-aqi-dashboard.git
cd taiwan-aqi-dashboard
```

**2. 建立虛擬環境（建議）**

```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

**3. 安裝 Python 依賴**

```bash
pip install -r requirements.txt
```

**4. 執行爬蟲抓取即時資料**

```bash
python scraper/aqi_scraper.py
```

**5. 處理與轉換資料**

```bash
python scraper/data_processor.py
```

**6. 啟動儀表板**

```bash
# 方法一：直接以瀏覽器開啟
start dashboard/index.html          # Windows
open dashboard/index.html           # macOS

# 方法二：使用 Python 內建 HTTP 伺服器
python -m http.server 8000 -d dashboard
```

**7. 在瀏覽器開啟** `http://localhost:8000` 🎉

### 💡 離線展示模式

專案內建範例資料（`dashboard/data/sample_data.json`），**無需執行爬蟲**即可直接開啟 `dashboard/index.html` 查看完整儀表板功能，非常適合離線展示或面試演示使用。

## 📊 資料來源

| 來源 | 說明 |
|:---|:---|
| [環境部 環境資料開放平臺](https://data.moenv.gov.tw/) | 空氣品質指標 (AQI) 即時監測資料 |
| [環境部 空氣品質監測網](https://airtw.moenv.gov.tw/) | 監測站位置與相關背景資訊 |

> [!NOTE]
> 本專案使用之資料皆來自政府公開資料平臺，遵循政府資料開放授權條款（Open Government Data License）。

## 🏗️ 系統架構說明

本系統採用 **三層式架構** 設計，各模組職責分明：

```
📡 資料擷取層        →    📦 資料處理層        →    🖥️ 資料呈現層
(aqi_scraper.py)         (data_processor.py)        (dashboard/)
   │                        │                          │
   ├─ HTTP 請求管理          ├─ 資料清洗與驗證           ├─ 互動式地圖
   ├─ HTML/JSON 解析         ├─ 缺失值處理              ├─ 統計圖表
   ├─ 反爬機制應對           ├─ 異常值偵測              ├─ 響應式 UI
   └─ 原始資料儲存           └─ 統計分析與彙整           └─ 即時排行榜
```

**資料流程：**
1. **爬蟲模組** 向環境部 API 發送 HTTP 請求，取得即時空品 JSON 資料
2. **資料處理模組** 讀取原始資料，進行清洗、驗證、統計分析
3. **前端儀表板** 載入處理後的 JSON 檔案，以互動式圖表與地圖呈現

## 🎓 學習成果

透過此專案，我實踐並掌握了以下技能：

- ✅ Python 網路爬蟲開發（HTTP 協定、HTML 解析、錯誤處理）
- ✅ 資料處理與分析（pandas DataFrame 操作、資料清洗策略）
- ✅ 前端互動式開發（ES6+ JavaScript、CSS Grid/Flexbox 響應式佈局）
- ✅ 資料視覺化（Chart.js 圖表、Leaflet.js 地理資訊地圖）
- ✅ 軟體工程實務（Git 版本控制、模組化架構、文件撰寫）

## 🤝 貢獻方式

歡迎對此專案提出建議或改進！

1. **Fork** 此專案
2. 建立你的 Feature Branch（`git checkout -b feature/AmazingFeature`）
3. **Commit** 你的修改（`git commit -m 'Add some AmazingFeature'`）
4. **Push** 到 Branch（`git push origin feature/AmazingFeature`）
5. 發起 **Pull Request**

也歡迎直接提交 [Issue](https://github.com/justinliu037/taiwan-aqi-dashboard/issues) 回報問題或提出功能建議！

## 📄 授權條款

本專案採用 **MIT 授權條款** — 詳見 [LICENSE](LICENSE) 檔案。

## 👤 作者

<table>
  <tr>
    <td align="center">
      <strong>劉宥稼</strong><br/>
      資訊工程學系<br/>
      <a href="https://github.com/justinliu037">GitHub</a> ·
      <a href="mailto:justinliu037@gmail.com">Email</a>
    </td>
  </tr>
</table>

---

<p align="center">
  ⭐ 如果這個專案對你有幫助，歡迎給一顆星星！⭐
</p>
