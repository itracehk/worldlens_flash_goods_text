# worldlens_flash_goods_text

**跨機共享正本**（private GitHub）：MBP／Mini 等透過 **pull／push** 對齊 `goods/week/`、`goods/flash/` 的文字與營運狀態。

- 主產線倉：[`itracehk/worldlens_flash`](https://github.com/itracehk/worldlens_flash)｜匯報／week：[`itracehk/worldlens_week`](https://github.com/itracehk/worldlens_week)（兩邊 `goods` → 本倉 symlink）
- **口令（OUT）：** G01拉文稿 `flash_g01_goods_text.py --pull`｜G01推文稿 `--push`

## 進庫（跨機要對齊的）

| 類 | 例 |
|---|---|
| 文稿／選題 | `topic/CURRENT.md`、`audio/narration_*.txt`、`deliver/*_yt_title_desc.txt` |
| 廢棄 | `_PRODUCT_DISCARDED.md` |
| **上載／刪片狀態** | `upload/yt_upload_result*.txt`（現行 ID）｜**`upload/upload_history.json`**（全史含 `deleted`）｜`upload/deleted/<video_id>.txt` |
| 結構 | 空目錄 `.gitkeep`（媒體被 ignore） |

**上載史以 goods 為準：** 另一台 `pull` 後在 OUT 跑 **同步 goods→DB**，`WEEK_CATALOG.upload_history` 跟本倉 JSON。

## 禁進庫

影音圖、secrets、token（見根 `.gitignore`）。**≠** 本機 `WEEK_CATALOG.json`（留在各機 OUT／Dropbox，不靠本倉當唯一庫）。

```bash
git status -u
git check-ignore -v goods/week/*/*/deliver/*.mp4 2>/dev/null | head
```