# AICOORD・澎湖畢業旅行行程計算器

三天兩夜澎湖畢旅的三向度試算工具（費用 💰 / 碳排 🌍 / 爽度 😎），搭配 AICOORD 第一堂課教材包 v4（澎湖版）使用。

## 線上試用

部署後即可在 GitHub Pages 開啟：

```
https://<你的 GitHub 帳號>.github.io/penghu-calculator/
```

## 本機使用

直接用瀏覽器開啟 `index.html` 即可，無需後端。

## 功能

- 🚄 交通／🏨 住宿／🍱 餐食：各選 1 項
- 🌞 白天活動：排滿 4 個時段（D1 跳島自動佔 2 時段）
- 🌜 夜間活動：選 2 個
- ➕ 環境補救：X1／X2 可加 0–2 次
- 三向度即時試算與預算上限檢查（寬鬆版 / 緊縮版）
- 行程表預覽自動排版

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新 repo（建議命名 `penghu-calculator`，public）
2. 在本資料夾執行：

   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/penghu-calculator.git
   git push -u origin main
   ```

3. 進 repo → **Settings** → **Pages** → Source 選 `Deploy from a branch` → Branch 選 `main` / `/ (root)` → Save
4. 等 1–2 分鐘，網址會出現在 Pages 設定頁面頂部
