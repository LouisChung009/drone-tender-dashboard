# GitHub 上傳步驟

您的檔案已經準備好上傳到 GitHub 了！

## 檔案位置
`F:\Drone_Tender_Reptile\Drone_Chart_Share`

這個資料夾包含：
- `index.html` - 互動式視覺化儀表板 (原 `drone_tenders_chart_v2.html`)
- `README.md` - 專案說明文件

## 上傳步驟

### 1. 在 GitHub 建立新的 Repository
1. 前往 https://github.com/new
2. 輸入 Repository 名稱，例如：`drone-tender-dashboard`
3. 選擇 Public 或 Private
4. **不要**勾選 "Add a README file"（我們已經有了）
5. 點擊 "Create repository"

### 2. 上傳檔案
在建立完 Repository 後，GitHub 會顯示指令。請在 PowerShell 中執行：

```powershell
cd F:\Drone_Tender_Reptile\Drone_Chart_Share
git init
git add .
git commit -m "Update dashboard to index.html"
git branch -M main
git remote add origin https://github.com/您的帳號/drone-tender-dashboard.git
git push -u origin main
```

**注意**：請將 `您的帳號/drone-tender-dashboard` 替換成您實際的 GitHub 帳號和 Repository 名稱。

### 常見問題排除
**如果出現 `error: remote origin already exists.` 錯誤：**
這代表您之前已經設定過 GitHub 連結。請改用以下指令更新連結：
```powershell
git remote set-url origin https://github.com/您的帳號/drone-tender-dashboard.git
git push -u origin main
```

### 3. 完成！
上傳完成後，您的主管可以透過以下方式檢視：
- 直接下載 `index.html` 用瀏覽器開啟
- 或使用 GitHub Pages 直接線上檢視（需在 Repository 設定中啟用）

## 啟用 GitHub Pages（選用）
如果想讓主管直接在網頁上檢視，不需下載：
1. 進入您的 Repository
2. 點擊 "Settings" > "Pages"
3. 在 "Source" 選擇 "main" branch
4. 點擊 "Save"
5. 幾分鐘後，您的儀表板會發布在：`https://您的帳號.github.io/drone-tender-dashboard/`
