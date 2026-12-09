# out_source｜外 AI 匯入等候

**手改正本（隨時）：** Finder／編輯器直接改 `goods/week/<slug>/` 下任一檔
（O25 編輯器儲存前自動 archive）＝合法；不必先匯入。

**經匯入工人：** 外 AI 件先放本夾，再 `--from-out-source`（會再抄到正本）。

## 路徑 A｜分檔（正路・仍支援）

本目錄根檔（檔名固定）：
- `CURRENT.md` → topic/CURRENT.md
- `narration_v2_hormone.txt` → audio/
- `week_yt_title_desc.txt` → deliver/
- `storyboard_memo_v14.md`（整檔分鏡 memo｜可與下二擇一）
- `storyboard_compose.v1.json`（整檔 compose｜與上成對）

**路徑 A2｜整檔再拆：** 只交整檔 memo＋整檔 compose（主檔仍分）→ 匯入後工人 **自動 `--export` 拆**
`deliver/shot_pieces/shot_NN/`；再本機 `flash_storyboard_split` 產 `openart.md`（標竿 f27b4d）。

子目錄 **P05 分鏡件：** `shot_pieces/shot_NN/{narration.txt,memo.md,compose.json,res.md}`
（與 A2 二擇一；有件包則 assemble，不再 export）＋可選 `_memo_header.md`

匯入：
```bash
python3 ops/template/WEEK/flash_external_ai_import.py \
  --slug <產品ID> --from-out-source --confirm-overwrite
```
或 O25【導入】「从 out_source 匯入」。

## 路徑 B｜WEEK_FULL 總包（單檔多段｜全流程）

放 `WEEK_FULL_<slug>….md`（段首 `## FILE: \`goods/week/…\``）→ 先拆再匯：
```bash
python3 ops/template/WEEK/flash_week_full_unpack.py \
  --slug <產品ID> --file …/out_source/WEEK_FULL_….md --import
```
或 `flash_external_ai_import.py --week-full <總包.md> --confirm-overwrite`
（拆完總包移入 `archive/`；其餘同路徑 A 的 run_import）。

A 與 B **可混用目錄慣例**，但**不要**同一部件只留總包又不拆、又期待自動匯入。

覆寫正本前 archive；分檔根檔匯入成功後移入 `out_source/archive/`。

