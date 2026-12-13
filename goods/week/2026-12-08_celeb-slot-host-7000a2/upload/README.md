# upload｜營運／上載收據

| 檔 | 用途 |
|---|---|
| `yt_upload_result.txt` | **現行**活躍上載（`video_id`／`privacy`／title） |
| `upload_history.json` | **全上載史**（含 `deleted`）｜G01 正本｜goods→DB 優先 |
| `deleted/<video_id>.txt` | 已刪線上片可讀收據（鍵值同 `yt_upload_result`） |
| `archive/` | 舊收據覆寫留底 |

`preflight_upload`／上載工人寫入 `yt_upload_result*`；刪片／重上載後由 `mirror_upload_history_to_goods` 刷新 `upload_history.json`。