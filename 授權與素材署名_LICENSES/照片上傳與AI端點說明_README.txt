照片轉像素頭像：怎麼用
======================

這裡有三件事：
  一、18 位候選人的頭像：從 Wikimedia Commons 抓授權清楚的照片，轉成 96x96 像素圖。
  二、玩家在遊戲裡上傳自己的照片。
  三、（選配）接自己的 AI，把上傳的照片重畫成像素風。沒接也能玩。

幕僚 36 位照舊用程式畫的頭像（tools/build_portraits.gd）。放了照片的人才會換成照片版。


先看這個：肖像權與著作權
------------------------
1. 這裡都是真人。照片請用自己拍的，或授權寫清楚的（例如維基共享資源上標 CC BY、CC BY-SA、公眾領域的）。
   新聞照片、候選人的競選定裝照多半有著作權，不能直接拿來用。
2. 出處、作者、授權都在 ATTRIBUTION_PORTRAITS.md。CC BY 和 CC BY-SA 規定要標示作者，展場說明或片尾也要寫。
3. 著作權和肖像權是兩回事。照片能用，不代表可以拿來代言、賣商品，或讓人誤會本人有參加。
   畢業展以外的用途（上架、募資、印周邊）請先問學校法務或律師。
4. 只裁切、縮小、限色。不要改表情，不要把人放進難堪或不實的情境。
5. 當事人要求撤下時，刪掉 assets/textures/portraits/photo/ 裡那張圖，遊戲就會換回程式畫的版本。


一、候選人頭像
--------------
以下都在專案資料夾（taipei_election_3d）開 PowerShell 執行。把 godot 換成你電腦上 Godot 4.8 console 版的路徑。

1. 抓照片。電腦沒裝 Python 的話，用 Blender 內附的：

   & "C:/Program Files/Blender Foundation/Blender 5.3/5.3/python/bin/python.exe" -I -X utf8 tools/fetch_commons_portraits.py

   工具會先問 Commons 這張圖的授權，合格才下載，並重寫 ATTRIBUTION_PORTRAITS.md。
   只收 CC BY、CC BY-SA、CC0、公眾領域、OGDL。查不到就不抓，那個人會用程式畫的版本。
   想換照片：後面加「 --search "人名"」列出合格的照片，挑好寫進工具最上面的 PICKS。

2. 在 crops.json 寫裁切框（單位是照片的像素），沒寫就自動找臉：

       "人物編號": {"box": [左, 上, 邊長], "head": [48, 43, 25, 32], "body": 0.5, "bg": 0.14}

   box     正方形。頭頂留一點空間，下緣切在胸口，臉寬大約佔邊長的一半。
   head    頭（含頭髮）的橢圓：中心 x、中心 y、半寬、半高，單位是 96 格。去背切到頭髮時調這個。
   body    肩膀要硬留多少，0 到 1。背景跟衣服同色就調高，肩膀旁邊帶到別人就調低。
   bg      寫 0 就不看顏色，只照半身輪廓切。
   unblue  寫 true 會把舞台藍光調回來。
   人物編號查 data/political_roster.json：候選人看 id_portrait，幕僚看 roster 的 id。

3. 轉檔，再讓 Godot 匯入：

   & "godot" --headless --path . --script res://tools/pixelize_portrait.gd; & "godot" --headless --path . --import

   只轉幾位：在 pixelize_portrait.gd 後面加「 -- 編號 編號」。
   試跑樣本：在 pixelize_portrait.gd 後面加「 -- --sample」，結果在 sample_out/，不會動到遊戲。

產出：候選人 96x96 最多 32 色，幕僚 48x48 最多 16 色。不抖色、一圈暗色外框、陣營色同心圓底。
車上 3D 小人的臉也是從這張 96x96 裁出來的，不用另外做。
sample.png 是程式畫的虛構人物，不是任何真人。


二、玩家上傳照片
----------------
競選總部整備 → 按 4（自創候選人）→ 按 U 或點「上傳照片」，挑一張 png、jpg、jpeg、webp。
正面、臉清楚、背景單純的效果最好。頭像、車上小人、招牌技橫幅、結算都會換成這張。
不滿意就按「清除照片」，換回捏出來的臉。

照片只留在這台電腦：裁成 512x512 存成 user://custom_photo.png，原檔不動，拍攝地點之類的資訊不會跟著存。
user:// 在 Windows 是 %APPDATA%\Godot\app_userdata\<專案名稱>\。
展場快速局不能選檔，也不連網。


三、（選配）接 AI 重畫
----------------------
在 user:// 那個資料夾放一個純文字檔 ai_portrait.cfg。沒有這個檔案，遊戲完全不連網。

設定項目：
  endpoint_url   網址。空的＝不用 AI
  mode           auto、comfyui、openai_compat、gemini。auto 會看網址猜
  api_key        金鑰，沒有就空著
  timeout_sec    最多等幾秒，預設 15，可填 1 到 120
  model          模型名稱，可不寫
  workflow       只有 ComfyUI 用：自己匯出的工作流程檔，可不寫

範例 A：自己電腦上的 ComfyUI（不用金鑰，照片不出這台電腦）
  endpoint_url=http://127.0.0.1:8188
  mode=comfyui
  timeout_sec=60

  先把 ComfyUI 打開，至少放一個 checkpoint 模型。沒寫 model 就用它列出來的第一個。
  想用自己的流程：在 ComfyUI 匯出 API 格式的 json，把載入圖片的檔名改成 %IMAGE%、提示詞改成 %PROMPT%，
  再加一行 workflow=C:\路徑\我的流程.json

範例 B：跟 OpenAI 圖片編輯介面相容的服務
  endpoint_url=https://你的服務網址/v1
  mode=openai_compat
  api_key=你的金鑰
  model=模型名稱
  timeout_sec=60

範例 C：Gemini
  endpoint_url=https://generativelanguage.googleapis.com/v1beta/models/<能輸出圖片的模型>:generateContent
  mode=gemini
  api_key=你的金鑰
  timeout_sec=60

模型名稱和價錢常常改，以各家官網為準。

流程：先套用本機版（不到半秒），同時送去 AI，畫面寫「AI 風格繪製中…」。
AI 畫好就換上去，一樣會整理成 96x96。連不上、金鑰錯、回傳怪東西、超過時間，都留在本機版，畫面會寫一句原因。
畫一張常常超過 15 秒，用雲端或比較慢的顯卡時請把 timeout_sec 調高。

要注意：
1. 範例 B、C 會把照片傳到別人的伺服器。用別人的照片前先問過他，也看一下那家服務怎麼保存圖片。
2. 金鑰只寫在 ai_portrait.cfg，不要放進專案資料夾、不要上傳 git。展場電腦用完記得刪掉。
3. 外部網址一定要 https。http 只能用在這台電腦或同一個區域網路。
4. 目前只用假伺服器測過三種格式，沒有接真的雲端服務試過（待查證）。接上之後先自己試一張。
