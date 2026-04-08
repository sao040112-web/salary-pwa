# 薪水錶 — iOS PWA

## 部署到 GitHub Pages（免費，5分鐘完成）

### 步驟一：建立 GitHub 帳號
前往 https://github.com 註冊（免費）

### 步驟二：建立新 Repository
1. 點右上角 + → New repository
2. Repository name 填：`salary-pwa`
3. 選 Public
4. 點 Create repository

### 步驟三：上傳檔案
把以下三個檔案上傳到 repository：
- `index.html`
- `manifest.json`
- `sw.js`

（點 Add file → Upload files，把三個檔案拖進去）

### 步驟四：開啟 GitHub Pages
1. 進入 repository → Settings
2. 左側選 Pages
3. Source 選 Deploy from a branch
4. Branch 選 main，資料夾選 / (root)
5. 點 Save

等 1-2 分鐘後，你的網址會是：
https://你的帳號名稱.github.io/salary-pwa/

---

## 安裝到 iPhone

1. 用 Safari 開啟上面的網址（**必須用 Safari，Chrome 不支援**）
2. 點底部分享按鈕（方框加箭頭的圖示）
3. 往下滑找到「加入主畫面」
4. 點「加入」

完成！桌面會出現「薪水錶」App 圖示。

---

## 功能說明

- 每月 1 號自動歸零，重新累積
- 設定一次，自動儲存（關掉再開也記得）
- 離線也能用（已快取到手機）
- 每秒即時更新
- 長條圖顯示本月每日收入

---

## 需要圖示（選填）

建立 `icons/` 資料夾，放入：
- `icon-192.png`（192×192 像素）
- `icon-512.png`（512×512 像素）

沒放的話 iOS 會用預設截圖做圖示，功能不受影響。
