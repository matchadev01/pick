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

## 協作方式

這頁由 Matcha（負責人）和幾位朋友一起維護，大家都可能叫自己的 Claude 來改。

每次改之前：
1. 先 git pull，拿到最新版本。別人可能幾分鐘前才改過。
2. 確認這次要改的範圍，只動使用者指定的作者。

改的時候：
- 加新作者前，先搜尋 id 有沒有重複。重複的話先問使用者，避免直接蓋掉別人寫的推薦語。
- 修改或刪除別人加的作者前，先跟使用者確認。
- 改完確認 JSON 格式正確（逗號、引號、括號），格式壞掉整頁會空白。
- 資料以外的部分（樣式、程式、流量統計、左下角「抹茶屋」按鈕、頁首的最後更新時間）避免改動。要改這些先問 Matcha。
- 避免在頁面加任何 SNS 帳號或連結（Threads、X 等），鴨答作者頁連結可以。

改完以後：
1. 直接 commit 到 main，避免開分支或 pull request，這個 repo 沒有人在審。
2. 一次 commit 只做一件事，訊息用中文寫清楚，例如「新增作者 xxx」「修改 xxx 的推薦語」。
3. push 前再 git pull 一次。有衝突的話，兩邊的作者都保留，合併好再 push。
4. push 後跟使用者說：一兩分鐘後重新整理網頁就看得到。

## 最後更新時間

頁首「CREATOR NOTEBOOK」下面會顯示最後更新時間。這是網頁自己讀 GitHub Pages 的發布時間，push 之後會自動變，不用手動改。

## 程式上要注意

- 標了 data-keep 的 script 和 style（流量統計、抹茶屋按鈕、最後更新時間）在 ?edit 模式下載成品時會被保留，沒標的會被拿掉。新增 script 或 style 時記得加 data-keep，不然用網頁編輯過一次就會消失。
- 這些區塊要放在 `<script id="app">` 前面。app 程式執行時只抓得到它前面的內容，放在後面的會在下載成品時遺失。

## 不寫程式也能改

網址後面加 ?edit（https://matchadev01.github.io/pick/?edit）會打開編輯模式，可以直接在網頁上新增、修改作者。改完按「下載成品」得到 index.html，再上傳到這個 repo 蓋掉舊的。
