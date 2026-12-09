# worldlens_flash_goods_text

快訊 `goods/` **文字層＋目錄骨架**（private）。

- 主產線倉：[`itracehk/worldlens_flash`](https://github.com/itracehk/worldlens_flash)｜匯報／week：[`itracehk/worldlens_week`](https://github.com/itracehk/worldlens_week)（兩邊 `goods` → 本倉 symlink）
- **進庫：** `README`／`topic/`／`narration_*.txt`／`yt_title_desc.txt`／`goods_origin.json` 等文字與結構
- **全結構：** 媒體被 ignore 後會空的目錄放 `.gitkeep`（已補）
- **禁進庫：** 影音圖、`ops/secrets`、token／cookie（見根 `.gitignore`）
- K00 模板正本仍在主倉 `ops/template/FLASH/product_template/`（可另同步）

```bash
# 預覽將進庫的檔（應無 mp3/mp4/jpg…）
git status -u
git check-ignore -v goods/flash/*/*/deliver/*.mp4 2>/dev/null | head
```
