## 一、取得Token

### 1-1 什麼是Token

Token是一種身份驗證方式，類似於RestfulAPI，但卻又不完全相似。Token採用一組隨機產生的亂碼作為身份驗證方式，使用這種方法的平台如Discord等。
在此，Discord需要的Token是用以驗證你是否為機器人所有者所需的一個憑據。取得該憑據請照以下方法操作即可。

**請注意!** 禁止將Token提供給其他不信任的人，把它當成你的密碼一樣保管

### 1-2 前置工作

* 註冊一個Discord帳號

### 1-3 建立Token設定檔

- 前往 [Discord Developer Portal](https://discordapp.com/developers/applications)
- 登入你的Discord帳號（如果還沒的話）
- 點按右上角“New Applaction”
- 幫應用程式命名。
- 點選選單左邊的 Bot 後按 Add Bot（可以幫 Bot 另外命名，也可以幫他上傳頭像。）
- 點擊 Reset Token 並把這個 Token 記錄下來，該Token只會顯示一次請保存好。
- 點選左邊選單的 OAuth2
- 在 Scope 的地方勾選 Bot 並按下 Copy。
將複製下來的網址貼到網址列就可以邀請自己的 Bot 加入自己建立的 Server 囉！

### 1-4 配置OCCB Config檔案

首先，你需要下載OCCB，請先前往[官方頁面](https://github.com/510208/ObsidCraftCoreBot)，點選右上角綠色的Code按鈕後按下“Download as Zip” 以下載最新版本壓縮檔。
接下來，解壓該檔案，你應該會取得`main.py`與`config.json`兩個重要檔案，打開`config.json`（推薦採用 [Visual Studio Code](https://code.visualstudio.com)編輯該檔案，使用方法請上網路搜尋）
你已完成一大半了！將`discord-token`鍵後方的項目改為你的Token，它原本應該長這樣：
```json
"discord-token": "ENTER-YOUR-TOKEN-IN-THERE(Required)",
```
把`ENTER-YOUR-TOKEN-IN-THERE(Required)`替換成你的Token，應該像是這樣：
```json
"discord-token": "MTILikeSamHacker510208isnakjfirkidjwj2oJkdknwJndjBHhHbU2848",
```

喔對了，上面那串token是假的，我亂打的，不要照抄喔，改成你自己的再試試吧～

好的，現在你的設定應該好了，開下一段的說明看看怎麼啟動機器人吧～