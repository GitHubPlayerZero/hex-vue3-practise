# Vue 3 練習與課程作業展示平台

以 Vue 3、Vite 與多種常用前端套件製作的課程練習與作業展示專案。

## 技術棧

- Vue 3
- Vite
- Vue Router
- Pinia
- Bootstrap 5
- SCSS
- Axios
- VeeValidate
- SweetAlert2
- Swiper
- vue-loading-overlay
- Font Awesome
- ESLint
- Prettier

## 功能分類

### 練習範例

- Vue 基礎語法：`v-model`、`v-bind`、`v-on`
- 元件共用、Props 與自訂事件
- 手刻元件狀態
- Axios 請求、連續請求與 `Promise.all`
- Cookie 操作
- `import.meta.url` 與 URL 測試
- Pinia 練習

### 套件範例

- Bootstrap Accordion、Toast、表單驗證
- SweetAlert2 訊息視窗
- vue-loading-overlay 區域與全頁 Loading
- VeeValidate 驗證規則與多語系
- Swiper Composition API 與 Options API 實作

### 課程練習

- 每日任務：Day 1 至 Day 15
- 每週作業：第 1 至第 4 週
- 包含購物車、訂單、元件拆分與父子元件溝通練習

## 專案結構

```text
src/
├── assets/         # 樣式、共用 JavaScript 與資源
├── components/     # 共用元件與 VeeValidate 元件
├── router/         # Vue Router 路由設定
├── stores/         # Pinia Store
└── views/
    ├── day_jobs/   # 每日任務
    ├── homework/   # 每週作業
    ├── kit_samples/# 第三方套件範例
    └── samples/    # Vue 基礎練習
```

## 環境需求

- Node.js
- npm

建議使用 VS Code、Volar 與 Vue.js devtools。

## 安裝

在專案根目錄執行：

```bash
npm install
```

## 開發執行

啟動開發伺服器：

```bash
npm run dev
```

伺服器啟動後，請依終端顯示的網址開啟專案。

## 指令

```bash
npm run dev      # 啟動開發伺服器
npm run build    # 建置正式版本
npm run preview  # 預覽正式版本
npm run lint     # 執行並修正 ESLint 問題
npm run format   # 使用 Prettier 格式化 src
npm run deploy   # 建置並部署至 GitHub Pages
```

## 路由

專案使用 Hash History，主要路徑如下：

| 路徑          | 說明           |
| ------------- | -------------- |
| `/`           | 首頁           |
| `/about`      | 關於頁面       |
| `/samples`    | Vue 練習範例   |
| `/kitsamples` | 第三方套件範例 |
| `/dayjobs`    | 每日任務       |
| `/homework`   | 每週作業       |

## 部署

專案使用 GitHub Pages 部署，Vite 基底路徑設定為：

```text
/hex-vue3-practise/
```

執行以下指令進行部署：

```bash
npm run deploy
```

部署方式會先執行正式建置，再將 `dist/` 發布至 GitHub Pages。

## 說明

此專案以學習與展示為主要目的，包含大量課程練習與套件示範，因此部分頁面著重於功能驗證，而非正式產品架構。
