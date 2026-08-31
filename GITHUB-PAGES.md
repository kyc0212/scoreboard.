# 記分板：GitHub Pages 發布教學

這次有兩個下載檔，選一種發布方式即可，請不要把兩個 ZIP 的內容混在同一個儲存庫。

- `scoreboard-github-pages.zip`：已經建好的網站，最容易發布，不需要安裝軟體或套件。
- `scoreboard-github-pages-source.zip`：可修改的完整原始碼，附 GitHub Actions 自動建置與發布設定。

## 方式 A：直接上傳網站（最簡單）

1. 解壓縮 `scoreboard-github-pages.zip`。不要把 ZIP 本身上傳；要上傳解壓縮後的內容。
2. 登入 [GitHub](https://github.com)，前往 [建立儲存庫](https://github.com/new)。
3. Repository name 可填 `scoreboard`，選擇 Public。不要額外建立 README、.gitignore 或 License，按 Create repository。
4. 在儲存庫首頁選「uploading an existing file」，或 **Add file → Upload files**。
5. 拖入解壓縮後的所有內容，包含 `index.html`、`assets` 資料夾、`og.png`、`.nojekyll`。
   - `index.html` 必須位於儲存庫最外層，不能多包一層資料夾。
   - Mac 可按 Command + Shift + . 顯示 `.nojekyll` 這類隱藏檔案。
   - 如果檔案選取器無法上傳 `.nojekyll`，可在 GitHub 使用 Add file → Create new file 建立同名空白檔。
6. 輸入提交訊息「發布記分板」，按 Commit changes。
7. 進入儲存庫 **Settings → Pages**，在 Build and deployment 區域設定：
   - Source：**Deploy from a branch**
   - Branch：**main**
   - Folder：**/ (root)**
   - 按 **Save**。
8. 等 GitHub 處理完成，回到 Settings → Pages，點擊它顯示的網站網址。

一般專案網址會是 `https://你的GitHub帳號.github.io/scoreboard/`，以 GitHub 顯示的實際網址為準。
後續替換 `index.html` 和 `assets` 等網站檔案並提交，GitHub Pages 就會重新發布。

## 方式 B：原始碼＋自動發布

適合未來想繼續修改畫面或計分規則的人。

1. 解壓縮 `scoreboard-github-pages-source.zip`。
2. 建立一個新的 Public 儲存庫，將解壓縮後的內容放在 `main` 分支最外層。
3. 確認儲存庫有 `package.json`、`package-lock.json`、`app/`、`github-pages/`、`vite.pages.config.ts`、`scripts/`，以及隱藏資料夾 `.github/` 和 `.openai/`。
4. 打開 **Settings → Pages → Build and deployment → Source**，選 **GitHub Actions**。不要選 Deploy from a branch。
5. 打開 **Actions → 發布記分板到 GitHub Pages → Run workflow**，選擇 `main`，再次按 Run workflow。
6. 等待流程顯示綠色成功標記，從流程中的 github-pages 或 Settings → Pages 開啟網站。
7. 之後每次更新 `main`，網站都會自動重新建置及發布。

首次上傳若比啟用 Pages 早，第一次流程可能失敗；完成第 4 步後重新執行即可。
請保留 `.github/workflows/deploy-pages.yml`，不用額外建立其他 Pages 範本。
不需要提供個人 Token、密碼或 Secrets。GitHub 會替發布流程提供必要權限。

自動發布會從 GitHub 取得正式網址，自動設定分享預覽圖與 canonical。
直接上傳版則使用相對圖片網址；網站功能不受影響，但某些社群平台的預覽圖可能需要補上完整公開圖片網址。

## 常見問題

### 出現 404

- 確認倉庫選對發布方式（A：分支；B：Actions）。
- 方式 A 的 `index.html` 應在最外層。
- 方式 B 若預設分支不是 `main`，請改成 `main`，或同步調整 workflow 內的兩個 `main` 條件。
- 網址通常要含儲存庫名稱，請直接使用 Settings → Pages 顯示的網址。
- 確認 Pages 的建置／發布流程成功，再重新整理。

### 出現空白頁或缺少樣式

請完整上傳 `assets/`，不要只上傳 `index.html`；也不要在 `index.html` 上方多包一層資料夾。
這是 JavaScript 網站，請允許瀏覽器執行 JavaScript。
本機請使用 HTTP 服務預覽，直接雙擊檔案的 `file://` 模式可能被瀏覽器阻擋。

### 分數會同步或保存嗎？

目前供四組在同一個畫面使用。不同裝置、分頁不會同步；重新整理或關閉頁面會清除分數。
「下一題」保留累積分數，右上角「重新開始」則會在確認後清除全部分數。

## 官方參考

- [GitHub Pages 發布來源設定](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [GitHub Pages 自訂工作流程](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [Vite 相對資源路徑](https://vite.dev/guide/build#relative-base)
