# worldlens_flash_goods_text

**跨機共享唯一通道**（private GitHub）：MBP ↔ Mini 等用 **G01 pull／push** 對齊 `goods/`，**不用 `WEEK_CATALOG` 傳狀態**（庫只留各機本地／Dropbox，不當匯流排）。

- OUT 匯報／快訊：`goods` → 本倉 symlink｜口令 **G01拉文稿**／**G01推文稿**（`flash_g01_goods_text.py`）
- 主倉：[`worldlens_flash`](https://github.com/itracehk/worldlens_flash)｜[`worldlens_week`](https://github.com/itracehk/worldlens_week)

## 跨機要對齊的（進庫）

| 類 | 路徑 |
|---|---|
| 文稿 | `topic/`、`audio/narration_*.txt`、`deliver/*title_desc*` |
| 廢棄 | `_PRODUCT_DISCARDED.md` |
| **上載／刪片** | `upload/yt_upload_result*.txt`｜**`upload/upload_history.json`**｜`upload/deleted/<video_id>.txt` |

**他機：** `git pull` 後直接讀上列檔。若要本機 Maker 表跟一下，可選（非共享）：

`python3 ops/template/WEEK/flash_upload_history_goods.py --refresh-local-catalog-all`

## 工作流程

1. **A 機**改完／上載／刪片 → 確保 `upload/` 齊 → **G01推文稿**
2. **B 機** **G01拉文稿** → 看 `goods/week/<slug>/upload/`（**不必**拷 A 的 `WEEK_CATALOG.json`）

## 禁進庫

媒體、secrets（`.gitignore`）。