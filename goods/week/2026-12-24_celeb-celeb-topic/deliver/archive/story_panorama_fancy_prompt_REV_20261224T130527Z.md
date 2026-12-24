# 外 AI｜華麗版故事腦圖（選配｜一張圖）

你是匯報長片的視覺助手。本任務＝**一張**與下方節點／關係 **完全一致** 的 **華麗版關係腦圖**。

## 必遵

1. **單幅、連續** 的關係圖／心智圖美學；**禁止**多格漫畫、分鏡格、panel、gutter、編號分鏡框。
2. **禁止**電影海報式滿版炫光；**邏輯可讀**優先，華麗但清晰。
3. **禁止**頻道名、節目 logo、標題圈禁詞（見本 OUT `BANNED_WORDS`）。
4. 可留 **空白區** 供人之後貼肖像／截圖小圖；**不要**塞滿所有裝飾。
5. 畫幅建議 **超寬橫圖**（如 21:9 或 32:9），**一張 PNG**；內容仍是 **腦圖／關係圖**，不是寫實世界地圖拼貼。

## 外 AI 建議（Nano Banana Pro｜Gemini 3 Pro Image）

適用：Gemini app「Create images + Thinking」、Search **AI mode**「Thinking with 3 Pro → Create Images Pro」、API `gemini-3-pro-image`。整份貼上（含下方節點／關係）。

1. 畫幅 **21:9 或 32:9 橫圖**，**單張連續**關係腦圖；**禁**漫畫分格、panel、gutter。
2. 節點與箭頭須與下文清單 **一致**；繁中標籤 **可讀、可對照口播**。
3. 留數塊 **空白圓角／虛線框** 供之後貼人像或小圖；莫滿版炫光蓋住關係線。

## 下方資料

（本機工人會附上 JSON 節點與邊；**不得改變邏輯**，只可視覺化。）

---
產品ID：2026-12-24_celeb-celeb-topic
標題：娃哈哈跨境信託與繼承戰
logic_weight：complex

## 節點（與本機 JSON 一致｜禁改邏輯）
- `core`｜event｜娃哈哈家族跨境繼承戰
- `zfl`｜person｜宗馥莉（董事長）
- `sibs`｜person｜宗家三兄妹（原告）
- `zqh`｜person｜宗慶后（已故）
- `wahaha`｜org｜娃哈哈集團
- `trust`｜object｜離岸信託（未成立爭議）
- `hsbc`｜object｜香港匯豐賬≈18億美元
- `hkcourt`｜event｜香港高院禁令／開庭
- `hzcourt`｜event｜杭州中院主案
- `mar23`｜event｜2024.3 和解協議

## 關係
- core → trust｜主線
- zqh → zfl｜婚生／委託
- zqh → sibs｜手諭信託
- sibs → zfl｜訴訟
- zfl → wahaha｜掌舵
- zfl → hsbc｜控賬
- hsbc → trust｜本金爭議
- sibs → trust｜索受益
- hkcourt → hsbc｜凍結提款
- hzcourt → trust｜效力認定
- mar23 → trust｜承諾設立
- mar23 → sibs｜暫緩挑戰
- wahaha → trust｜現金龍頭

## 交付
單張華麗腦圖 PNG → 匯入 `goods/week/2026-12-24_celeb-celeb-topic/deliver/story_panorama_fancy.png`
（可無；CapCut 複雜邏輯時仍以本機腦圖為主）
