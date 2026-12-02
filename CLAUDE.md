# CaveDuck 繁中作者私心推薦

網址：https://matchadev01.github.io/pick/
這個 repo 只有這一頁，由好幾位作者一起維護。改完 push 到 main，一兩分鐘後網站就會更新。

## 檔案

- index.html：整個網頁，樣式、程式、資料都在裡面。
- 推薦名單在 index.html 裡的 `<script id="data" type="application/json">` 這一段。平常改名單只動這段。

## 資料格式

```json
{
  "editable": false,
  "tags": ["單人角", "模擬器", "機制", "BL", "BG", "獸人非人", "古風", "大奶黨"],
  "creators": [
    {
      "id": "Matcha_",
      "group": "female",
      "tags": ["單人角", "BG"],
      "note": "一句話推薦",
      "star": true,
      "others": [{ "name": "Threads", "url": "https://..." }]
    }
  ]
}
```

- id：鴨答的作者 ID，不加 @。網頁會自動接成 https://caveduck.io/zh-hant/user/ID。
- group：只能填 female（女性向）、male（男性向）、gay（同志向）、multi（多平台超人）。
- tags：只能用最上面 tags 清單裡有的標籤。要新增標籤，先加進最上面的 tags 清單。
- note：一句話推薦，可以空白。
- star：私心星星，沒有就不用寫這個欄位。
- others：其他平台連結，沒有就不用寫這個欄位。
- editable 保持 false。

## 改的時候

- 加新作者前，先搜尋 id 有沒有重複。
- 改完確認 JSON 格式正確（逗號、引號、括號），格式壞掉整頁會空白。
- 資料以外的部分（樣式、程式、流量統計、左下角「抹茶屋」按鈕）避免改動，除非負責人 Matcha 同意。
- 避免在頁面加任何 SNS 帳號或連結（Threads、X 等），鴨答作者頁連結可以。
- 一次 commit 只做一件事，commit 訊息用中文寫清楚改了什麼，例如「新增作者 xxx」。
- 動手前先 git pull，避免蓋掉別人剛改的內容。

## 不寫程式也能改

網址後面加 ?edit（https://matchadev01.github.io/pick/?edit）會打開編輯模式，可以直接在網頁上新增、修改作者。改完按「下載成品」得到 index.html，再上傳到這個 repo 蓋掉舊的。
