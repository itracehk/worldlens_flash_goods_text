# P05 分鏡備忘卡（v14｜橫板 16:9 透明背景動畫元素版）｜馬斯克｜百萬軌道算力衛星獲批與兒童帳戶配股落地
- **產品ID**：`2026-12-02_celeb-slot-host-f27b4d`
- **肖像掛庫**：`elon-musk`

## 動畫後製與公開資源直連 URI 總規範
- **背景板（ffmpeg）**：1920×1080，`#F6F3EC`（不寫進 OpenArt）
- **OpenArt**：每鏡 → `SHOT-NN-PLATE`（透明 PNG）
- **製作單位（硬）**：**一鏡＝一個獨立合成單元**（審核通過才與他鏡合併）
- **圖層 2 時鐘（硬）**：**每一鏡時間零點皆為 `00:00`**（鏡與鏡不共用時間碼）
- **RES-xx**：
  - `RES-01`（馬斯克肖像）：`https://upload.wikimedia.org/wikipedia/commons/3/34/Elon_Musk_Royal_Society_%28crop2%29.jpg`
  - `RES-02`（SpaceX 標誌）：`https://upload.wikimedia.org/wikipedia/commons/d/de/SpaceX-Logo.svg`
  - `RES-03`（美國聯邦通訊委員會 FCC 徽章）：`https://upload.wikimedia.org/wikipedia/commons/2/23/Seal_of_the_Federal_Communications_Commission.svg`
  - `RES-04`（特斯拉標誌）：`https://upload.wikimedia.org/wikipedia/commons/b/bd/Tesla_Motors.svg`

---

## 分鏡 1｜開場｜本階收束與三件框架
- **對應講稿**：這一集只報馬斯克與SpaceX本階段收束的一件事：天上算力網拿到監管綠燈，地上兒童帳戶配股正式開跑。我們用三件你能記住的框架帶完：①百萬顆軌道算力衛星獲批；②全美已啟用兒童投資帳戶分兩批贈股；③跟你家帳本有關的申領與閉鎖規則。第一項，是美國聯邦通訊委員會——也就是管衛星與無線電頻譜的聯邦機構——在十一月二十六日批准，SpaceX最多可部署一百萬顆近地軌道的人工智慧資料中心衛星。第二項，是十一月二十五日馬斯克宣布的兒童帳戶配股：公司十二月先贈一股，他本人明年六月閉鎖期滿後再加一股。今天不講太空口號，只對數字、時間表，以及哪些家戶真的進得了名單。
- **UI 版面配置與動畫拆層**：
  - **背景板**：`#F6F3EC`（ffmpeg｜非生圖）
  - **OpenArt 資源**：`SHOT-01-PLATE`｜標題＋①②③＋主圖表（透明 PNG）
  - **圖層 2（進出背景板｜本鏡 0:00）**：
    - `00:00` ＋ `SHOT-01-PLATE` ＋ `fade` ＋ `x=40 y=40 w=1024 h=1024`（dur_sec=0.4）
    - `00:03` ＋ `RES-01` ＋ `fade` ＋ `x=1620 y=56 w=220 h=220`（圓形裁切主角肖像）
  - **動畫節奏建議**：`00:00` 主盤淡入呈現本階三件框架總覽；`00:03` 右上角淡入馬斯克肖像鎖定本集主角。
  - **成片底欄**：階段進度格「總覽｜軌道算力｜兒童配股｜家庭卡關｜帶走」｜ASS 單行歌詞
- **AI 視覺生成 Prompt**：
  > 扁平商業資訊圖元素（非抽象藝術、非無字 logo），16:9 橫板構圖 1920×1080，透明背景／RGBA／transparent PNG（禁實色滿幅底、禁米色／白色實底、禁棋盤格）。圖片區 x∈[40,1840] y∈[40,820]（約 1800×780px，勿縮成小方塊），留底給成片歌詞；合成不裁切。字級硬規（必守）：標題超大粗體置頂；標題下三條要點字級加大（約標題六至七成）、禁細小字；圖表錨點與數字粗體大標；手機可讀。上方居中超大標題「本階收束｜三件框架帶你看懂」（必畫字）。標題下三條大字要點「①百萬顆軌道算力衛星獲監管放行」「②已啟用兒童帳戶分兩批贈股」「③申領與閉鎖規則決定誰進得了名單」（必畫字）。中部：（上下雙層對照資訊圖，上方為地球軌道衛星群與雲端伺服器圖示標註「天上：100萬顆衛星批文」，下方為家庭存摺與股票憑證圖示標註「地上：兒童帳戶兩批贈股」，兩側粗箭頭匯聚至中央「監管與帳本雙落地」，必畫字）。低飽和海軍藍／霧金／鼠尾草。無描邊外框。繁中大字清晰可讀、資訊完整。Isolated graphic elements on fully transparent background for video compositing. 16:9 transparent PNG 1920x1080.

---

## 分鏡 2｜日常連結｜電費帳本與軌道機房
- **對應講稿**：先說為什麼這名字會碰到你家的電費單與帳戶通知。馬斯克一邊管特斯拉的電動車與充電網，一邊透過SpaceX的星鏈，把偏遠地區與航線上的通訊接起來。今年六月SpaceX上市之後，每一次擴張都不只是科技頭條，而是牽動能源用量、通訊費率與資本市場的民生話題。這一回，他把地面最吃電、最耗冷卻水的人工智慧機房，往上搬到五百到一千公里高的近地軌道。
- **UI 版面配置與動畫拆層**：
  - **背景板**：`#F6F3EC`（ffmpeg｜非生圖）
  - **OpenArt 資源**：`SHOT-02-PLATE`｜標題＋①②③＋主圖表（透明 PNG）
  - **圖層 2（進出背景板｜本鏡 0:00）**：
    - `00:00` ＋ `SHOT-02-PLATE` ＋ `slide_up` ＋ `x=40 y=40 w=1024 h=1024`（dur_sec=0.4）
    - `00:04` ＋ `RES-04` ＋ `fade` ＋ `x=1660 y=56 w=180 h=180`
    - `00:07` ＋ `RES-02` ＋ `fade` ＋ `x=1400 y=256 w=440 h=80`
  - **動畫節奏建議**：`00:00` 地面民生到高空軌道的高度軸上滑進場；`00:04` 淡入特斯拉標誌對應地面電網與充電網；`00:07` 淡入 SpaceX 橫向字標（440×80，與角標錯開）對應今年六月上市與軌道擴張。
  - **成片底欄**：階段進度格「總覽｜軌道算力｜兒童配股｜家庭卡關｜帶走」｜ASS 單行歌詞
- **AI 視覺生成 Prompt**：
  > 扁平商業資訊圖元素（非抽象藝術、非無字 logo），16:9 橫板構圖 1920×1080，透明背景／RGBA／transparent PNG（禁實色滿幅底、禁米色／白色實底、禁棋盤格）。圖片區 x∈[40,1840] y∈[40,820]（約 1800×780px，勿縮成小方塊），留底給成片歌詞；合成不裁切。字級硬規（必守）：標題超大粗體置頂；標題下三條要點字級加大（約標題六至七成）、禁細小字；圖表錨點與數字粗體大標；手機可讀。上方居中超大標題「從民生電費到千公里軌道機房」（必畫字）。標題下三條大字要點「①電動車充電網與星鏈通訊貼近日常」「②六月上市後擴張牽動能源與通訊費率」「③高耗電伺服器搬上五百至一千公里軌道」（必畫字）。中部：（垂直高度剖面資訊圖，底部地面層繪製電動車充電樁與高耗水機房標註「地面：吃電與冷卻水瓶頸」，頂部高空軌道層繪製太陽能衛星機房標註「500–1000公里近地軌道」，必畫字）。低飽和海軍藍／霧金／鼠尾草。無描邊外框。繁中大字清晰可讀、資訊完整。Isolated graphic elements on fully transparent background for video compositing. 16:9 transparent PNG 1920x1080.

---

## 分鏡 3｜階段一｜星智獲批與十年部署考核
- **對應講稿**：第一個已落地的結果：百萬顆軌道算力衛星路線獲批。美國聯邦通訊委員會對外公布，批准SpaceX部署名為星智的軌道運算衛星系統，上限一百萬顆，軌道高度約五百到一千公里。為什麼要送上天才划算？地面蓋機房常卡在電力不夠、散熱貴、地方電費上漲的爭議；近地軌道則能長時間用太陽能供電，算完的資料再用雷射鏈路與星鏈回傳。批文同時定下硬期限：二〇三三年十一月前要有首座軌道運算站；二〇三五年完成一成部署；二〇三八年達到五成。亞馬遜質疑工程難度、天文學界擔心光害與碎片——這些還在協調，本片只記一句：下階工程與環境驗證，另篇再報。
- **UI 版面配置與動畫拆層**：
  - **背景板**：`#F6F3EC`（ffmpeg｜非生圖）
  - **OpenArt 資源**：`SHOT-03-PLATE`｜標題＋①②③＋主圖表（透明 PNG）
  - **圖層 2（進出背景板｜本鏡 0:00）**：
    - `00:00` ＋ `SHOT-03-PLATE` ＋ `fade` ＋ `x=40 y=40 w=1024 h=1024`（dur_sec=0.4）
    - `00:05` ＋ `RES-03` ＋ `scale_in` ＋ `x=1640 y=56 w=200 h=200`
  - **動畫節奏建議**：`00:00` 星智軌道系統與三階段考核時間軸淡入；`00:05` 美國聯邦通訊委員會徽章縮放進場，強化 11 月 26 日正式批文與考核節點。
  - **成片底欄**：階段進度格「總覽｜軌道算力｜兒童配股｜家庭卡關｜帶走」｜ASS 單行歌詞
- **AI 視覺生成 Prompt**：
  > 扁平商業資訊圖元素（非抽象藝術、非無字 logo），16:9 橫板構圖 1920×1080，透明背景／RGBA／transparent PNG（禁實色滿幅底、禁米色／白色實底、禁棋盤格）。圖片區 x∈[40,1840] y∈[40,820]（約 1800×780px，勿縮成小方塊），留底給成片歌詞；合成不裁切。字級硬規（必守）：標題超大粗體置頂；標題下三條要點字級加大（約標題六至七成）、禁細小字；圖表錨點與數字粗體大標；手機可讀。上方居中超大標題「星智衛星獲批與十年部署考核」（必畫字）。標題下三條大字要點「①十一月二十六日獲批上限百萬顆衛星」「②全天候太陽能供電並以雷射鏈路傳回地面」「③技術與光害爭議留待下階段驗證另篇再報」（必畫字）。中部：（三節點里程碑時間軸橫圖，節點一標註「2033年11月前：首座軌道運算站上線」，節點二標註「2035年：完成10%（一成）部署」，節點三標註「2038年：達到50%（五成）部署」，右側附註「亞馬遜與天文學會爭議另篇再報」，必畫字）。低飽和海軍藍／霧金／鼠尾草。無描邊外框。繁中大字清晰可讀、資訊完整。Isolated graphic elements on fully transparent background for video compositing. 16:9 transparent PNG 1920x1080.

---

## 分鏡 4｜階段二｜180 億美元兒童帳戶配股落地
- **對應講稿**：第二個更貼近家庭帳本的定案：總值近一百八十億美元的兒童帳戶配股。七月美國啟動免稅兒童投資帳戶，二〇二五至二〇二八年出生者可領一千美元財政種子；十八歲以下也能由家長代開。十一月二十五日馬斯克說明：帳戶須先由家長主動啟用，SpaceX今年十二月轉入一股普通股；明年六月他個人閉鎖期滿後，再配發一股。以十一月二十五日收盤每股一百二十七點四四美元計，兩股約兩百五十五美元；若對照全美約七千萬個潛在帳戶，整體規模高達一百八十億美元。十二月二日白宮最新統計：已啟用帳戶總資產突破九十億美元，消息公布後五天內，近一百萬名家長上網完成認領。
- **UI 版面配置與動畫拆層**：
  - **背景板**：`#F6F3EC`（ffmpeg｜非生圖）
  - **OpenArt 資源**：`SHOT-04-PLATE`｜標題＋①②③＋主圖表（透明 PNG）
  - **圖層 2（進出背景板｜本鏡 0:00）**：
    - `00:00` ＋ `SHOT-04-PLATE` ＋ `slide_left` ＋ `x=40 y=40 w=1024 h=1024`（dur_sec=0.4）
    - `00:12` ＋ `RES-02` ＋ `fade` ＋ `x=1400 y=56 w=440 h=80`
  - **動畫節奏建議**：`00:00` 兒童帳戶配股與帳本試算圖左滑進場；`00:12` 講到十二月先轉入一股 SpaceX 普通股時淡入 SpaceX 橫向字標（440×80）。
  - **成片底欄**：階段進度格「總覽｜軌道算力｜兒童配股｜家庭卡關｜帶走」｜ASS 單行歌詞
- **AI 視覺生成 Prompt**：
  > 扁平商業資訊圖元素（非抽象藝術、非無字 logo），16:9 橫板構圖 1920×1080，透明背景／RGBA／transparent PNG（禁實色滿幅底、禁米色／白色實底、禁棋盤格）。圖片區 x∈[40,1840] y∈[40,820]（約 1800×780px，勿縮成小方塊），留底給成片歌詞；合成不裁切。字級硬規（必守）：標題超大粗體置頂；標題下三條要點字級加大（約標題六至七成）、禁細小字；圖表錨點與數字粗體大標；手機可讀。上方居中超大標題「180 億美元兒童帳戶配股落地」（必畫字）。標題下三條大字要點「①今年十二月公司轉入1股、明年六月馬斯克再配1股」「②每股127.44美元計算，每戶2股約值255美元」「③七千萬潛在帳戶總規模約180億美元」（必畫字）。中部：（左右雙區塊帳本統計圖，左側「單戶配股時程卡」標註「2026年12月第1股 ＋ 2027年6月第2股 ＝ 255美元」，右側「白宮12月2日最新認領數據」標註「已啟動總資產突破90億美元｜5天內近100萬家長完成認領」，必畫字）。低飽和海軍藍／霧金／鼠尾草。無描邊外框。繁中大字清晰可讀、資訊完整。Isolated graphic elements on fully transparent background for video compositing. 16:9 transparent PNG 1920x1080.

---

## 分鏡 5｜家庭卡關｜申領閉鎖與稀釋三關
- **對應講稿**：帳本最實際的問題：是不是自動進帳、隨時能賣？不是。第一關在主動申領：須在官方平台驗證身分並啟用帳戶，才進配股名單；不是現金紅包自動入袋。第二關在閉鎖期：財政部規定，贈股通常須持有滿五年，或等到孩子十七歲那年年底才能動用，用意是鎖長期儲蓄、擋短期變現。第三個變數在稀釋與營運：一次發出大量新股會稀釋既有股東比例，未來龐大衛星發射開支也持續考驗現金流。
- **UI 版面配置與動畫拆層**：
  - **背景板**：`#F6F3EC`（ffmpeg｜非生圖）
  - **OpenArt 資源**：`SHOT-05-PLATE`｜標題＋①②③＋主圖表（透明 PNG）
  - **圖層 2（進出背景板｜本鏡 0:00）**：
    - `00:00` ＋ `SHOT-05-PLATE` ＋ `fade` ＋ `x=40 y=40 w=1024 h=1024`（dur_sec=0.4）
  - **動畫節奏建議**：`00:00` 三大現實限制並排看板淡入，清晰呈現申領、閉鎖期與稀釋風險，無額外干擾圖層。
  - **成片底欄**：階段進度格「總覽｜軌道算力｜兒童配股｜家庭卡關｜帶走」｜ASS 單行歌詞
- **AI 視覺生成 Prompt**：
  > 扁平商業資訊圖元素（非抽象藝術、非無字 logo），16:9 橫板構圖 1920×1080，透明背景／RGBA／transparent PNG（禁實色滿幅底、禁米色／白色實底、禁棋盤格）。圖片區 x∈[40,1840] y∈[40,820]（約 1800×780px，勿縮成小方塊），留底給成片歌詞；合成不裁切。字級硬規（必守）：標題超大粗體置頂；標題下三條要點字級加大（約標題六至七成）、禁細小字；圖表錨點與數字粗體大標；手機可讀。上方居中超大標題「家庭帳本必看三大現實限制」（必畫字）。標題下三條大字要點「①非自動入袋：家長須主動驗證並啟用帳戶」「②閉鎖期限制：須持有滿五年或年滿十七歲年底」「③營運變數：數千萬新股稀釋股權與衛星發射開支」（必畫字）。中部：（三欄並排風險檢核資訊圖，第一欄身分驗證圖示標註「卡關1：主動申領才進名單」，第二欄時間鎖圖示標註「卡關2：持有滿5年或滿17歲年底」，第三欄天平與火箭圖示標註「變數3：股權稀釋與現金流考驗」，必畫字）。低飽和海軍藍／霧金／鼠尾草。無描邊外框。繁中大字清晰可讀、資訊完整。Isolated graphic elements on fully transparent background for video compositing. 16:9 transparent PNG 1920x1080.

---

## 分鏡 6｜結尾｜帶走這兩件
- **對應講稿**：收束時請記住這兩件。第一件，人工智慧基礎設施正從地面電網跨進近地軌道；誰掌握太空能源與算力通道，誰就更靠近新一代網路與通訊的定價話語權。第二件，企業股權經政策性兒童帳戶走進一般家庭，但啟用門檻與五年閉鎖規則決定你看到的是長期資產，不是眼前零用錢。若你坐在科技巨頭董事會，面對數百億美元的軌道算力投入，你會先穩住眼前股東獲利，還是押注十年後的軌道算力版圖？
- **UI 版面配置與動畫拆層**：
  - **背景板**：`#F6F3EC`（ffmpeg｜非生圖）
  - **OpenArt 資源**：`SHOT-06-PLATE`｜標題＋左右 01／02 大字雙欄（透明 PNG）
  - **圖層 2（進出背景板｜本鏡 0:00）**：
    - `00:00` ＋ `SHOT-06-PLATE` ＋ `fade` ＋ `x=40 y=40 w=1024 h=1024`（dur_sec=0.5）
  - **動畫節奏建議**：`00:00` 結尾雙欄總結盤完整淡入，凍結至最後提問結束。
  - **成片底欄**：階段進度格「總覽｜軌道算力｜兒童配股｜家庭卡關｜帶走」｜ASS 單行歌詞
- **AI 視覺生成 Prompt**：
  > 扁平商業資訊圖元素（非抽象藝術、非無字 logo），16:9 橫板構圖 1920×1080，透明背景／RGBA／transparent PNG（禁實色滿幅底、禁米色／白色實底、禁棋盤格）。圖片區 x∈[40,1840] y∈[40,820]（約 1800×780px，勿縮成小方塊），留底給成片歌詞；合成不裁切。字級硬規（必守）：標題超大粗體置頂；左右雙欄大字排版、無描邊外框、無多餘小圖示；手機可讀。上方居中超大標題「結尾｜帶走這兩件」（必畫字）。中部左右雙大區純文案排版：（左欄超大數字「01」搭配大字「AI基礎設施跨入近地軌道，掌握太空能源與算力通道者握有新一代定價權」，右欄超大數字「02」搭配大字「企業股權走進政策性兒童帳戶，看懂啟用門檻與五年閉鎖規則才是長期儲蓄」，必畫字）。低飽和海軍藍／霧金／鼠尾草。無描邊外框。繁中大字清晰可讀、資訊完整。Isolated graphic elements on fully transparent background for video compositing. 16:9 transparent PNG 1920x1080.

---

## 機械軸（工人｜勿刪）

```storyboard-compose
{
  "schema": "worldlens.storyboard_compose/v1",
  "slug": "2026-12-02_celeb-slot-host-f27b4d",
  "canvas": {
    "w": 1920,
    "h": 1080,
    "bg": "#F6F3EC",
    "fps": 25
  },
  "resources": {
    "RES-01": {
      "reuse_key": "elon-musk-royal-society-crop",
      "kind": "commons",
      "uri": "https://upload.wikimedia.org/wikipedia/commons/3/34/Elon_Musk_Royal_Society_%28crop2%29.jpg",
      "title": "馬斯克肖像",
      "license_note": "Commons｜署名見 META",
      "lib_id": "f339d0c185b0650880b5fb215c205e14",
      "local_ref": "assets/storyboard_refs/RES-01.jpg"
    },
    "RES-02": {
      "reuse_key": "spacex-logo-svg",
      "kind": "commons",
      "uri": "https://upload.wikimedia.org/wikipedia/commons/d/de/SpaceX-Logo.svg",
      "title": "SpaceX 黑字透明標誌",
      "license_note": "Commons｜Public Domain",
      "lib_id": "c398156a443c171a4c658bd8d612ab8c",
      "local_ref": "assets/storyboard_refs/RES-02.svg"
    },
    "RES-03": {
      "reuse_key": "fcc-official-seal-svg",
      "kind": "commons",
      "uri": "https://upload.wikimedia.org/wikipedia/commons/2/23/Seal_of_the_Federal_Communications_Commission.svg",
      "title": "美國聯邦通訊委員會 FCC 徽章",
      "license_note": "Commons｜Public Domain",
      "lib_id": "cdc43c05cfc135596602d9c7c5017d72",
      "local_ref": "assets/storyboard_refs/RES-03.svg"
    },
    "RES-04": {
      "reuse_key": "tesla-motors-svg",
      "kind": "commons",
      "uri": "https://upload.wikimedia.org/wikipedia/commons/b/bd/Tesla_Motors.svg",
      "title": "特斯拉官方標誌",
      "license_note": "Commons｜Public Domain",
      "lib_id": "1c32e840b1679569c0055a0ede126e7a",
      "local_ref": "assets/storyboard_refs/RES-04.svg"
    },
    "SHOT-01-PLATE": {
      "reuse_key": "openart-2026-12-02_celeb-slot-host-f27b4d-shot-01",
      "kind": "openart_plate",
      "uri": "deliver/storyboard_frames/shot_01.png",
      "title": "鏡1 OpenArt 透明主視覺",
      "local_ref": "deliver/storyboard_frames/shot_01.png"
    },
    "SHOT-02-PLATE": {
      "reuse_key": "openart-2026-12-02_celeb-slot-host-f27b4d-shot-02",
      "kind": "openart_plate",
      "uri": "deliver/storyboard_frames/shot_02.png",
      "title": "鏡2 OpenArt 透明主視覺",
      "local_ref": "deliver/storyboard_frames/shot_02.png"
    },
    "SHOT-03-PLATE": {
      "reuse_key": "openart-2026-12-02_celeb-slot-host-f27b4d-shot-03",
      "kind": "openart_plate",
      "uri": "deliver/storyboard_frames/shot_03.png",
      "title": "鏡3 OpenArt 透明主視覺",
      "local_ref": "deliver/storyboard_frames/shot_03.png"
    },
    "SHOT-04-PLATE": {
      "reuse_key": "openart-2026-12-02_celeb-slot-host-f27b4d-shot-04",
      "kind": "openart_plate",
      "uri": "deliver/storyboard_frames/shot_04.png",
      "title": "鏡4 OpenArt 透明主視覺",
      "local_ref": "deliver/storyboard_frames/shot_04.png"
    },
    "SHOT-05-PLATE": {
      "reuse_key": "openart-2026-12-02_celeb-slot-host-f27b4d-shot-05",
      "kind": "openart_plate",
      "uri": "deliver/storyboard_frames/shot_05.png",
      "title": "鏡5 OpenArt 透明主視覺",
      "local_ref": "deliver/storyboard_frames/shot_05.png"
    },
    "SHOT-06-PLATE": {
      "reuse_key": "openart-2026-12-02_celeb-slot-host-f27b4d-shot-06",
      "kind": "openart_plate",
      "uri": "deliver/storyboard_frames/shot_06.png",
      "title": "鏡6 OpenArt 透明主視覺",
      "local_ref": "deliver/storyboard_frames/shot_06.png"
    }
  },
  "shots": [
    {
      "id": 1,
      "name": "開場｜本階收束與三件框架",
      "t0": "00:00.000",
      "t1": "00:34.000",
      "layers": [
        {
          "rid": "SHOT-01-PLATE",
          "z": 10,
          "x": 40,
          "y": 40,
          "w": 1024,
          "h": 1024,
          "in": {
            "at": "00:00.000",
            "effect": "fade",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:34.000",
            "effect": "cut",
            "dur_sec": 0
          }
        },
        {
          "rid": "RES-01",
          "z": 20,
          "x": 1620,
          "y": 56,
          "w": 220,
          "h": 220,
          "crop": "circle",
          "in": {
            "at": "00:03.000",
            "effect": "fade",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:34.000",
            "effect": "cut",
            "dur_sec": 0
          }
        }
      ]
    },
    {
      "id": 2,
      "name": "日常連結｜電費帳本與軌道機房",
      "t0": "00:00.000",
      "t1": "00:28.000",
      "layers": [
        {
          "rid": "SHOT-02-PLATE",
          "z": 10,
          "x": 40,
          "y": 40,
          "w": 1024,
          "h": 1024,
          "in": {
            "at": "00:00.000",
            "effect": "slide_up",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:28.000",
            "effect": "cut",
            "dur_sec": 0
          }
        },
        {
          "rid": "RES-04",
          "z": 20,
          "x": 1660,
          "y": 56,
          "w": 180,
          "h": 180,
          "in": {
            "at": "00:04.000",
            "effect": "fade",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:28.000",
            "effect": "cut",
            "dur_sec": 0
          }
        },
        {
          "rid": "RES-02",
          "z": 20,
          "x": 1400,
          "y": 256,
          "w": 440,
          "h": 80,
          "in": {
            "at": "00:07.000",
            "effect": "fade",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:28.000",
            "effect": "cut",
            "dur_sec": 0
          }
        }
      ]
    },
    {
      "id": 3,
      "name": "階段一｜星智獲批與十年部署考核",
      "t0": "00:00.000",
      "t1": "00:53.000",
      "layers": [
        {
          "rid": "SHOT-03-PLATE",
          "z": 10,
          "x": 40,
          "y": 40,
          "w": 1024,
          "h": 1024,
          "in": {
            "at": "00:00.000",
            "effect": "fade",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:53.000",
            "effect": "cut",
            "dur_sec": 0
          }
        },
        {
          "rid": "RES-03",
          "z": 20,
          "x": 1640,
          "y": 56,
          "w": 200,
          "h": 200,
          "in": {
            "at": "00:05.000",
            "effect": "scale_in",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:53.000",
            "effect": "cut",
            "dur_sec": 0
          }
        }
      ]
    },
    {
      "id": 4,
      "name": "階段二｜180 億美元兒童帳戶配股落地",
      "t0": "00:00.000",
      "t1": "00:50.000",
      "layers": [
        {
          "rid": "SHOT-04-PLATE",
          "z": 10,
          "x": 40,
          "y": 40,
          "w": 1024,
          "h": 1024,
          "in": {
            "at": "00:00.000",
            "effect": "slide_left",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:50.000",
            "effect": "cut",
            "dur_sec": 0
          }
        },
        {
          "rid": "RES-02",
          "z": 20,
          "x": 1400,
          "y": 56,
          "w": 440,
          "h": 80,
          "in": {
            "at": "00:12.000",
            "effect": "fade",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:50.000",
            "effect": "cut",
            "dur_sec": 0
          }
        }
      ]
    },
    {
      "id": 5,
      "name": "家庭卡關｜申領閉鎖與稀釋三關",
      "t0": "00:00.000",
      "t1": "00:37.000",
      "layers": [
        {
          "rid": "SHOT-05-PLATE",
          "z": 10,
          "x": 40,
          "y": 40,
          "w": 1024,
          "h": 1024,
          "in": {
            "at": "00:00.000",
            "effect": "fade",
            "dur_sec": 0.4
          },
          "out": {
            "at": "00:37.000",
            "effect": "cut",
            "dur_sec": 0
          }
        }
      ]
    },
    {
      "id": 6,
      "name": "結尾｜帶走這兩件",
      "t0": "00:00.000",
      "t1": "00:33.000",
      "layers": [
        {
          "rid": "SHOT-06-PLATE",
          "z": 10,
          "x": 40,
          "y": 40,
          "w": 1024,
          "h": 1024,
          "in": {
            "at": "00:00.000",
            "effect": "fade",
            "dur_sec": 0.5
          },
          "out": {
            "at": "00:33.000",
            "effect": "cut",
            "dur_sec": 0
          }
        }
      ]
    }
  ]
}
```
