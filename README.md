# 見面企劃室 Meet-up Planner

約會、朋友聚餐、慶生、家人聚餐的企劃網頁：選日期、地點與餐廳，查詢當天天氣，在 Date Night Closet 衣架挑衣服，最後寄出法式蕾絲邀請函。

- `index.html`：主頁面
- `hanger.html`：Date Night Closet 電子衣櫃（嵌在穿搭頁）

## 天氣
1. 中央氣象署開放資料 F-C0032-001：在 `index.html` 的 `CWA_API_KEY` 填入授權碼（選填）。
2. Open-Meteo：免授權碼，自動備援。
3. 都失敗時顯示臺北往年同月平均，並可手動輸入溫度。

## 授權
衣架頁的服裝圖片與互動來自 [vivilin826/hanger-shopping-page](https://github.com/vivilin826/hanger-shopping-page)，僅限學習與非商業使用。
