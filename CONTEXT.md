# CONTEXT
專案：Word Rush 極限接龍（暫定名稱）
Repo：lazygecko0717/word-rush-game（main）
Pages：https://lazygecko0717.github.io/word-rush-game/
目前版本：v0.1.5，待驗收；尚無穩定版本。
入口：index.html，無建置步驟。
開發前閱讀 SPEC.md、CHANGELOG.md、CONTEXT.md；若已上傳 GitHub，核對最新 Commit。不得擅自修改未要求的功能。修改後同步規格及異動記錄，未驗收不得標記穩定。
下一步：部署 HTTPS，使用 iPhone Safari 及桌面 Chrome 驗證語音流程；確認相同字接龍及異議裁決；測試錯答、逾時、回合重設、勝負、舊語音結果隔離。不使用辭典驗證。
每回合起始玩家不限時自行選詞，按確認後下一位玩家才開始倒數。

畫面採單一視窗、無頁面捲動；完整紀錄分頁查看。待實機確認各尺寸及鍵盤開啟時的版面。

倒數秒數外圍以圓形進度環顯示；最後三秒紅色，歸零等待辨識時黃色。待驗收截止前後語音事件、無結果及錯答等情況。

v0.1.5 修正歸零直接扣分：一律進入最後判斷，最多等待 5 秒；模擬語音事件測試通過，尚待 iPhone 實測。