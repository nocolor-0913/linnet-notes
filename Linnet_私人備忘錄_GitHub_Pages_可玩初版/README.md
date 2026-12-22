# 《Linnet 先生的私人備忘錄》

這是一款可直接部署到 GitHub Pages 的繁體中文單人敘事解謎網頁遊戲。

## 玩家怎麼玩？

玩家只需打開 GitHub Pages 網址（手機或電腦均可），點擊「開始整理備份」。沒有安裝、註冊或下載步驟。所有劇情和解謎都在一頁內完成。

## 如何發佈到 GitHub Pages？

1. 在 GitHub 建立新的 repository，例如 `linnet-notes`。
2. 把這份 `index.html` 上傳至 repository 的**根目錄**，也可一起上傳 `README.md`。
3. 在 repository 的 **Settings → Pages** 裡，將 **Source** 設為 **Deploy from a branch**，選擇 **main** 分支和 **/(root)**，再按 **Save**。
4. 發佈完成後，網站網址通常會是 `https://你的帳號.github.io/linnet-notes/`。

GitHub 官方文件：[Creating a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)、[Configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)。

## 遊戲內容及修改

- **單檔實作**：樣式、互動及文字都在 `index.html`；不需要 Node、npm、資料庫或付費網站服務。
- **劇情筆記**：修改 JavaScript 中的 `NOTES` 陣列就能更換標題、日期、作者與段落。
- **遊戲進度**：儲存在玩家瀏覽器 `localStorage`，不傳送至伺服器。
- **離線測試**：直接雙擊 `index.html` 即可嘗試（也可透過本機 HTTP server）。
- **玩家隱私**：本遊戲不設分析追蹤或第三方服務。

## 製作備註

這是第一版可玩原型：20 篇初始筆記、2 篇待恢復的主線筆記、2 篇通關後彩蛋；包含身份索引、作者關聯修復、共同資料夾恢復與三種分類結局。所有謎題都有內建提示。

**注意**：GitHub Pages 會公開託管前端程式碼，因此隱藏劇情對懂得查看網頁原始碼的玩家來說並不是技術上的保密內容；請把它視為可探索的敘事遊戲，而不是防作弊競技遊戲。
