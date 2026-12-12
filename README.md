# HKDSE 3D 試題繪圖工具箱 | HKDSE 3D Figure Builder

> 專為香港中學數學教師與學生設計的雙語、零安裝正交投影 3D 立體繪圖與試卷標註工具箱。  
> A standalone, zero-build bilingual (Traditional Chinese / English) orthographic 3D geometry & exam diagram studio for Hong Kong secondary Mathematics (S1–S6 / HKDSE Compulsory Part).

🌐 **線上使用 / Live App (GitHub Pages):** [https://leenicholes1214.github.io/3d-figure-builder/](https://leenicholes1214.github.io/3d-figure-builder/)

---

## ✨ 核心功能 | Key Features

- **11 種 HKDSE 常見立體範本（即時調校尺寸與角度）**
  - 長方體（Cuboid）、正四角錐體（Square Pyramid）、四面體（Tetrahedron）、直立三角柱／楔形（Triangular Prism）、圓柱體（Cylinder）、直立圓錐體（Circular Cone）、**圓錐平截頭體（Conical Frustum）**、**圓錐＋半球（Cone + Hemisphere）**、**圓柱＋半球（Cylinder + Hemisphere）**、**可摺疊紙片（Foldable Sheet，附即時摺疊動畫）**，以及空白 3D 座標空間。
- **互動點擊作圖工具箱（Exact 3D Vector Constructions）**
  - 中點／自由比例分點（`1:1`、`1:2`、`1:3`）、**線段垂足**（自動畫虛線與 3D 直角記號）、**平面垂足**（點至三點平面投影）、連接輔助線（自選顏色／實虛線／自動長度）、延長線段、3D 直角記號、3D 角度弧線（自動計算精確度數或自訂 `θ`/`α`）、著色截面／三角形、精確 `(x, y, z)` 座標加點。
- **HKDSE 試卷排版與視角控制**
  - 正交投影（Orthographic Projection）與**自動動態隱藏虛線**、**黑白試卷模式**、`Times New Roman` 頂點字母（可直接在畫布拖曳微調位置防重疊）、標準減號（`−`）、**📌 設為原圖 / 🎯 試題原圖** 一鍵還原視角，以及 `Ctrl+Z` / `Ctrl+Y` 復原／重做。
- **多格式匯出與課堂分享**
  - **📋 一鍵複製 3× 高解析度 PNG**（彩色／黑白，可直接 `Ctrl+V` 貼入 Word 試卷）
  - **下載高解析度 PNG（2400×1800）** 與 **向量 SVG**
  - **儲存／載入 `.json` 專案檔**
  - **互動分享連結**：支援可編輯連結（`#scene=...`）及 **🎓 學生純展示連結（`?present=1#scene=...`）**
  - **匯出 `math-hub` 專用 `DSE_3D_BANK` 程式碼片段**

---

## 📁 倉庫結構 | Repository Structure

```text
3d-figure-builder/
├── index.html     # 單一檔案 3D 試題繪圖工具箱主程式（GitHub Pages 入口）
├── favicon.svg    # 向量網站圖示
├── manifest.json  # PWA 主畫面 App 設定（支援 iPad / iPhone 加入主畫面）
├── AGENTS.md      # AI 協作開發規範
└── README.md      # 專案說明文件
```

---

## 🚀 本機預覽 | Local Preview

直接以瀏覽器開啟 `index.html`，或執行：
```bash
python3 -m http.server 8000
```
然後開啟 `http://localhost:8000`。
