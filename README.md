# 輕井澤 2027 旅行手冊：部署說明

資料夾內容：index.html（手冊）、seed.json（初始資料）、firebase-config.js（要貼設定的地方）、firestore.rules（資料庫規則）。

## 1. 建立 Firebase 專案（約 5 分鐘）
1. 用 Google 帳號開 https://console.firebase.google.com ，按「建立專案」，名稱隨意（例：karuizawa-2027）。
2. Google Analytics 選「不啟用」，按建立。

## 2. 建立資料庫並貼上規則
1. 左側選單「建構」→「Firestore Database」→「建立資料庫」。
2. 位置選 asia-northeast1（東京）。選「正式版模式」，按啟用。
3. 進入「規則」分頁，把 firestore.rules 的內容整段貼上取代，按「發布」。

## 3. 取得網頁設定
1. 專案總覽頁按「</>」（網頁）圖示，名稱隨意，不用勾 Hosting，按註冊。
2. 畫面會出現一段 firebaseConfig，把裡面的六個值貼進 firebase-config.js 對應位置，存檔。

## 4. 上傳到 Vercel
1. 在 https://github.com 註冊並按 New repository 建一個新倉庫（Private 即可）。
2. 按「uploading an existing file」，把這個資料夾裡的所有檔案拖進去，按 Commit。
3. 到 https://vercel.com 用 GitHub 登入，按 Add New → Project，選剛建的倉庫，Framework 選 Other，按 Deploy。
4. 部署完成會得到網址（例：xxx.vercel.app）。

## 5. 第一次建立手冊（只做一次，由你做）
1. 用手機或電腦打開：你的網址?setup=1
2. 自己想一組分享密碼（建議 10 字以上，英數混合），輸入後會提示「建立新的手冊？」，再輸入一次確認。
3. 完成後會自動匯入目前的成員、行程、預算、住宿、清單。

## 6. 給朋友
把「網址」和「分享密碼」傳給朋友（不要傳 ?setup=1）。他們打開、輸入密碼，選自己的名字，設定自己的 PIN（4 位以上數字）即可。

## 注意
- 密碼和 PIN 的作用是擋一般人，不是銀行等級的保護。不要記很敏感的資料。
- 忘記 PIN：重設後會是新的空白私人空間，舊的私人帳無法找回。
- 忘記分享密碼：同樣無法找回，要用新密碼重建。
- Firebase 免費額度是否夠用，以註冊時頁面上的方案說明為準。
