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
