# 將現在的記分板更新成八組

計分依按下「完成」的順序：第 1 名 8 分、第 2 名 7 分、第 3 名 6 分、第 4 名 5 分、第 5 名 4 分、第 6 名 3 分、第 7 名 2 分、第 8 名 1 分。

## 第一步：準備檔案

下載並解壓縮 `scoreboard-8-github-pages.zip`，找到裡面的 `index.html` 和 `og.png`。
這次的程式與樣式都已包含在 `index.html`，不需要上傳 `assets` 資料夾。

## 第二步：打開原本的網站資料夾

登入 GitHub，開啟 [scoreboard-github-pages 資料夾](https://github.com/kyc0212/scoreboard./tree/main/scoreboard-github-pages)。

請確認目前位置是 `scoreboard. / scoreboard-github-pages`。不要回到儲存庫最外層，也不要新增另一層資料夾。

## 第三步：替換兩個檔案

在這個資料夾選 **Add file → Upload files**，將解壓縮後的 `index.html` 與 `og.png` 拖入。
不要拖入 ZIP 或整個外層資料夾。

確認是替換 `scoreboard-github-pages/index.html` 與 `scoreboard-github-pages/og.png`，輸入提交訊息「更新為八組，計分 8 到 1 分」，提交到原本的 `main` 分支。

不需要刪除舊檔案、不需要重建儲存庫，也不需要變更 Pages 設定。上傳操作可參考 [GitHub 官方說明](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)。

## 第四步：開啟網站確認

等 GitHub 的 Pages 發布流程成功後，開啟 [原本的記分板網址](https://kyc0212.github.io/scoreboard./scoreboard-github-pages/)。

確認畫面有第一組至第八組。若仍是四組，可在 Mac 的 Chrome 按 Command + Shift + R 重新載入。
依序按八個「完成」鍵，應各得到 8、7、6、5、4、3、2、1 分；八組都完成後，「下一題」才可使用。下一題會保留總分。

注意：重新整理或關閉網站會清除目前分數；不同裝置或分頁不會同步。請在正式比賽開始前更新與測試。
