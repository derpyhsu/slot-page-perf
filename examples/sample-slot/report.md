# 範例 slot（Cocos 2.x） 效能報告

1400×828 · dpr 1 · Cocos 2.0.9 · WebGL 1（瀏覽器有 WebGL 2） · 幀率上限 61 · NVIDIA GeForce GTX 1050 Ti · spin 37 段 · 網路 Fast 4G · 2026-11-30

| | 分數 |
| --- | --- |
| 載入階段 | 🟠 54 |
| 幀率穩定度 | 🟠 63 |
| 資源占用 | 🟠 60 |

載入階段 54（平均 FPS：57.9 FPS 得 89（權重 20）；卡頓：480 ms 得 32（權重 15）；卡頓總量：1803 ms 得 19（權重 10）；主執行緒堵塞：1.6% 得 100（權重 10）；shader 編譯：23 ms 得 94（權重 5）；1% low：20 FPS 得 17（權重 5）；首次內容繪製：2.5 秒 得 73（權重 10）；可操作時間：22.4 秒 得 42（權重 15）；載入請求數：569 個 得 4（權重 10））。幀率穩定度 63（平均 FPS：53.3 FPS 得 67（權重 60）；卡頓：90 ms 得 80（權重 10）；CPU 餘裕：10.5 ms，第 7 轉 得 32（權重 10）；1% low：29.9 FPS 得 33（權重 5）；節奏不齊：1.3% 得 100（權重 5）；卡頓頻率：0.2 次/分 得 100（權重 5）；GPU 餘裕：19.8 ms 得 0（權重 5））。資源占用 60（GPU 記憶體：211 MB 得 97（權重 30）；JS heap：118 MB 得 78（權重 15）；增長：0.28 MB/轉 得 26（權重 20）；大貼圖：0 張 得 100（權重 10）；音效：66 MB 得 0（權重 10）；面板殘留：31.2 MB 得 25（權重 15））。

扣最多分的地方：
1. 幀率穩定度 −20：平均 FPS 53.3（spin）：引擎每幀 CPU 最多約 10.5 ms、約 172 個 draw call；第 37 轉這轉 128.4 秒（平常 6.5 秒），FPS 61
2. 資源占用 −15：增長 0.28 MB/轉：GC 後 heap：108.5 → 112.5 → 116.4 → 117.8 → 118.7 MB（第 5、15、25、35、40 轉後）；場景裡有 5 組節點在轉的過程中變多
3. 資源占用 −11：面板殘留 31.2 MB

| 讀數 | 載入 | 進遊戲後穩定期 | 待機 | 功能列表 3 段 | 下注紀錄 | 遊戲規則 | 規則後待機 | spin 37 段 | 加速 spin 3 段 | 轉後下注紀錄 | 最後待機 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 平均 FPS | 57.2 | 59 | 57.7 | 59.9 | 59.3 | 59.5 | 58.9 | 59.1 | 61 | 59.1 | 59.3 |
| 掉幀 | 🟠 4.5% | 1.5% | 🟠 3.7% | 0% | 1% | 0.7% | 1.7% | 1.3% | 0% | 1.3% | 1% |
| 壞幀 | 🟠 2.1% | 🟠 1.4% | 🟠 3.8% | 0% | 1% | 0.7% | 🟠 1.6% | 🟠 1.3% | 0% | 🟠 1.3% | 1% |
| 節奏不齊 | 2.1% | 1.4% | 3.8% | 0% | 1% | 0.7% | 1.6% | 1.3% | — | 1.3% | 1% |
| 1% low | 🟠 20 | 29.9 | 29.9 | 59.9 | 29.9 | 59.9 | 29.9 | 29.9 | 53.19 | 29.9 | 59.9 |
| CPU p95 | 0.5 ms | 2.6 ms | 2.4 ms | 2.3 ms | 2.3 ms | 2.5 ms | 2.5 ms | 10.5 ms（中位 5.4，第 7 轉） | 4.2 ms | 2.7 ms | 2.7 ms |
| 每幀 draw | 15 | 89 | 89 | 93 | 102 | 141 | 89 | 172 | 117 | 114 | 101 |
| GPU 峰值 | 180 MB | 179 MB | 179 MB | 🟠 210 MB | 180 MB | 🟠 210 MB | 🟠 210 MB | 🟠 211 MB | 🟠 210 MB | 🟠 210 MB | 🟠 210 MB |
| 最長停頓 | 🔴 480 ms |  |  |  |  | 90 ms |  |  |  |  |  |

FPS、壞幀、節奏看的是實際上螢幕的幀。應有幀長取螢幕更新間隔與 1000 / 幀率上限較長者；壞幀是超過應有幀長 1.5 倍的幀，節奏不齊是離應有幀長超過 25% 的幀。FPS 與 1% low 以 60 為目標上色；壞幀與節奏依幀率上限判。CPU p95 是引擎主迴圈在該階段 95% 的幀裡花的時間，不是作業系統的 CPU。

| 讀數 | 這次 | |
| --- | --- | --- |
| 推估 | 376 MB = JS 152 MB + GPU 211 MB + 畫面 13 MB | 預算 300 MB，125% |
| 貼圖 | 228 張，壓縮 0，約 166 MB | 最大 2001×1951 RGBA8888 14.89 MB × 1（d5dbd293-249c-407f-984d-378627d20a33.png）；邊長不是 2 的冪 216 張 |
| JS heap | 地板 112 MB → 121 MB，每轉 -0.191 MB | Feature 轉 第 7 轉、第 20 轉、第 37 轉 不算；大 GC 1 次，GC 後留下 7.7 MB |
| GC 後地板 | 109 → 113 → 116 → 118 → 119 MB | 第 5、15、25、35、40 轉後；每轉 +0.276 MB（±0.035） |
| 節點 | GC 後 2793 → 2967 個 | 暖機後到最後（35 轉）場景節點變多：symbol.strategy.controller.base/wheel_*/Symbol/*/smoke 268 → 220 → 292，每轉 +0.7（顯示中 44）；symbol.strategy.controller.base/wheel_*/Symbol/*/gold 268 → 220 → 292，每轉 +0.7（顯示中 6）；wheel_*/Symbol/*/gold/gold 268 → 220 → 292，每轉 +0.7（顯示中 6）；symbol.strategy.controller.base/wheel_*/Symbol/*/symbol 268 → 220 → 292，每轉 +0.7（顯示中 44）；wheel_*/Symbol/*/symbol/scatter 268 → 220 → 292，每轉 +0.7（顯示中 3） |
| 免費遊戲 | 畫面上沒有購買免費遊戲 |  |
| 場景 | 節點 2967（顯示中 711） · Spine 1070，在畫 243，即時 243，骨頭 2721，batched 0，看不見還在算 179，整輪沒顯示過 596 · Label 27，未開快取 14（不含 BMFont 13） · Mask 5 · 粒子 6 | 最後一次快照（最後待機）；要處理的地方用各次快照的最大值 |
| 引擎 | CLEANUP_IMAGE_CACHE false · dynamic atlas true · cc.game.frameRate 61 |  |


## 全程時間軸

![全程時間軸](timeline.svg)

上到下：階段、建議發生的位置（黑圈數字對應下面表格）、FPS（55 以上是淺灰，越慢越紅）、主執行緒忙碌比例與 long task、記憶體。等 agent 的時間已從橫軸剪掉，虛線標出略過幾秒。

## 要處理的地方

| # | 問題 | 類別 | 怎麼改 |
| --- | --- | --- | --- |
| 🔴 1 | 載入時頓了 14 次，最長 480 ms（含：載入、待機掉了 4.5% 的幀） | 卡頓 | 主執行緒只花了 0.1 ms，可以在這一刻錄一次 DevTools Performance，看這段時間在做什麼；常見是一次建好整頁節點或同步上傳貼圖。 |
| 🟠 2 | 規則後待機、spin、轉後下注紀錄有 1.6% 的幀是壞幀 | FPS | 規則後待機每幀畫 89 次，先減少 draw call 和疊圖。 |
| 🟠 3 | 記憶體推估 376 MB，佔 300 MB 預算 125% | 記憶體 | GPU 211 MB 是大頭，最大的是 2001×1951、1916×1540。待機時這些貼圖就在卡上，不是切場景會放掉的。格式見下面的未壓縮那條。 |
| 🟠 4 | Label 文字沒變卻又畫了一次再上傳：遊戲規則最多，96 次、87.86 MB | 卡頓 | 同一段裡，同一個系統字或 TTF Label 在文字相同時又上傳了一次貼圖，每次都要重畫整張文字再送進 GPU。遊戲規則：96 次 87.86 MB（view/content/PlayIntroduce/Block/info*_* 3 個，重畫 9 次，上傳在啟用時 9、繪製時 3；view/content/PlayIntroduce/Block/Title_* 6 個，重畫 24 次，上傳在啟用時 24、繪製時 6；content/PlayIntroduce/Block/inBlock/info*_* 2 個，重畫 6 次，上傳在啟用時 6、繪製時 2）。載入：24 次 6.94 MB（? 5 個，重畫 14 次，上傳在啟用時 18、繪製時 23；Canvas/--- Foreground ---/app.ui/app.hint.text/UI_HintText 1 個，重畫 2 次，上傳在啟用時 3；Canvas/HintText/UI_HintText 1 個，重畫 3 次，上傳在啟用時 4）。下注紀錄：53 次 2.22 MB（--- Foreground ---/popup.window.controller/RecordMenuAM/Title/TitleText 1 個，重畫 5 次，上傳在啟用時 5、繪製時 1；popup.window.controller/RecordMenuAM/Main/Header/BetSlip 1 個，重畫 7 次，上傳在啟用時 7、繪製時 1；popup.window.controller/RecordMenuAM/Main/Header/Game 1 個，重畫 7 次，上傳在啟用時 7、繪製時 1）。 |
| 🟠 5 | 載入時請求了 293 個 import JSON（全部 569 個請求） | 網路 | 每個資源各自一個 import JSON，請求一多就會排隊。可以在 Asset Bundle 的「壓縮類型」選「合併所有 JSON」（Merge All JSON），同一個 bundle 的 JSON 會合成一個檔。 |
| 🟠 6 | 音效解碼後約 66.49 MB，最長一次 152 ms | 記憶體 | 這塊不在 JS heap，也不在 GPU。進遊戲時不要一次 decode 整包，用到再解，或改串流。 |
| 🟠 7 | 畫面上有 248 個即時運算的 Spine（共 248 個在畫），合計 2721 根骨頭（最多時在待機） | CPU | 不需要即時混合的動畫改成 SHARED_CACHE，看不到的骨架關掉 active，同圖集的開 enableBatch。最多的是 smoke ×48、SC ×36、symbolGet ×34。 |
| 🟠 8 | 179 個 Spine 看不見但每幀還在算骨頭，合計 2321 根（最多時在轉後下注紀錄） | CPU | 這些骨架 active 開著、沒有暫停，但透明度 0、顏色 alpha 0 或縮放 0（含父節點），畫不出東西，骨骼照樣每幀更新。是否不用時關 active 或設 paused，由工程師判斷。例如 float.symbol.controller/wheel_*/SymbolSpine/Symbol/WILD · WILD ×33、float.symbol.controller/wheel_*/SymbolSpine/Symbol/SC · SC ×33、float.symbol.controller/wheel_*/SymbolSpine/Symbol/H · H ×33。 |
| 🟠 9 | 看不見卻還在畫：沒東西可畫的骨架 229 個（待機時） | draw call | 2.4 不會略過畫面外、縮放 0 與被遮罩整個裁掉的節點，照樣組頂點、送 draw call；alpha 0 的 Spine 附件照樣組網格、照樣填色；整個骨架沒有東西可畫時，仍會打斷前後的合批。是否改成不畫（關 active、透明度 0、回收進池子），由工程師判斷。空骨架：symbol.strategy.controller.base/wheel_*/Symbol/*/smoke ×48、float.symbol.controller/wheel_*/SymbolSpine/Symbol/N ×34、float.symbol.controller/wheel_*/SymbolSpine/Symbol/H ×34。 |
| 🟠 10 | 228 張貼圖裡 228 張沒壓縮，約 166 MB | 記憶體 | 其中 2001×1951 d5dbd293-249c-407f-984d-378627d20a33.png、1916×1540 92b2265a-c98a-4684-8928-518b5fff235b.png、1484×1484 d7a8a682-87c7-4517-870b-dabdc5869875.jpg 比畫布 1400×828 還大，先縮到畫面尺寸。網頁上 JPG、PNG 進 WebGL 仍是每像素 4 byte。原生包才加 ETC1（Android）與 PVRTC（iOS，要正方形而且邊長是 2 的冪），沒壓縮的留作備援。邊長不是 2 的冪不要為了壓縮去補齊。 |
| 🟡 11 | 遊戲規則時畫面停 90 ms | 卡頓 | localizable.label.onLoad 花 58 ms（佔 64%）；發生在節點啟用 2／停用 2 次（70.9 ms）裡。從 localizable.label.onLoad 查。其中系統字貼圖上傳 85 次、56.94 MB、26.5 ms（佔這次停頓 29%）：view/content/PlayIntroduce/Block/info*_* 9 次 32.37 MB、view/content/PlayIntroduce/Block/Title_* 24 次 17.47 MB、content/PlayIntroduce/Block/inBlock/info*_* 6 次 5.13 MB。 |
| 🟡 12 | 轉完後 cc.NodePool 裡有 219 個 Spine 停在播完的最後一幀，還有東西可畫 | draw call | 暖機後 18 個、第 15 轉後 165 個、轉到一半 236 個、第 35 轉後 238 個、轉完後 219 個（檢查 15954 個，讀不到 14560 個不算）。所有 track 都是不循環、已播完的動畫，骨架上還有 alpha 大於 0 的附件。最多的是：Symbol/*/gold/gold 166 個；Symbol/*/symbol/scatter/SC 53 個。cc.NodePool 取出節點時不會重設 Spine，這些節點拿出來用時帶著播完的姿勢與附件。 |
| 🟡 13 | 載入停在 99% 有 11.1 秒 | 載入 | 11–22.1 秒之間百分比沒動，這段收完 9 個檔案。正在下載最久的是：78/78c2694c-ea62-41fc-b5a5-f5b6367c8752.png 大小不明，3.2–21.4 秒；b9/b956f7e0-d367-476c-8774-8497e55694e6.png 大小不明，3.2–21.4 秒；4f/4f5b2122-02ea-40b7-8db0-ace5f67f9aeb.png 大小不明，3.2–21.4 秒；d5/d5dbd293-249c-407f-984d-378627d20a33.png 大小不明，3.2–14.3 秒；b5/b5397c1d-45fb-4b37-afbe-984f3e5ca56c.png 大小不明，3.2–13.1 秒。另外 98% 停 7.5 秒。 |
| 🟡 14 | 遊戲規則每一幀畫 141 次，是待機的 1.6 倍 | draw call | 這一頁有 48 個沒開快取的系統字，每個自己一張貼圖，不能跟圖集合批。固定文字改 BitmapFont 或 BITMAP，常變的數字用 CHAR。例如 Canvas/HintText/UI_HintText、view/content/PlayIntroduce/Block/RTPLabel、view/content/PlayIntroduce/Block/info6_1。打開時上傳貼圖：系統字 130 次 87.9 MB、圖片 79 張 5.6 MB。 |
| 🟡 15 | 載入時請求了 214 張圖（全部 569 個請求） | 網路 | 散圖每張各一個請求，也各自一張貼圖、會打斷合批。小圖可以用自動圖集（Auto Atlas）合起來，進遊戲用不到的延後載入。 |
| 🟡 16 | 場景裡 596 個 Spine（共 1070）這輪一次都沒顯示過，其中 11 個 active 開著 | 記憶體 | 每 0.5 秒看一次，整輪沒有一次畫得出來（1416 次取樣）。這輪沒觸發的情境（免費遊戲、大獎）可能會用到；建好卻沒用的骨架仍佔記憶體與載入時間，要不要改成用到再建，由工程師判斷。例如 Symbol/*/symbol/scatter/SC · SC ×218、wheel_*/Symbol/*/gold/gold · gold ×211、symbol.strategy.controller.base/wheel_*/Symbol/*/smoke · smoke ×154。 |
| 🟡 17 | 畫面上有 1 個圖片遮罩（最多時在待機） | draw call | IMAGE_STENCIL 比矩形遮罩多畫一次，而且會打斷合批。轉輪這種固定窗口改用預先裁好的圖。例如 Canvas/--- Foreground ---/MarqueeManager/MarqueeNode/MarqueeMask。 |
| 🟡 18 | 畫面上同時有 5 個 Mask（最多時在遊戲規則） | draw call | 每個 Mask 都要寫 stencil，前後都會打斷合批，矩形 Mask 也一樣。固定形狀的裁切改用預先裁好的圖；只留捲動列表這類真的要動態裁切的。例如 popup.window.controller/HelpMenuAMv3/Main/MainView/view、Canvas/--- Foreground ---/MarqueeManager/MarqueeNode/MarqueeMask、Canvas/--- Foreground ---/app.ui/marquee.sprite.node/Mask。 |
| 🟡 19 | 主控台有 1 種引擎錯誤或重複警告 | 穩定性 | Error 1208, please go to https://github.com/cocos-creator/en（1 次） |

## 每一次停頓（15 次，卡頓頻率算了 2 次）

| 時間 | 段 | 長度 | 原因 | 算進頻率 |
| --- | --- | --- | --- | --- |
| 0:02 | loading | 66 ms | 貼圖上傳 | — |
| 0:03 | loading | 51 ms | 同時收完多個下載 | — |
| 0:03 | loading | 69 ms | 貼圖上傳 | — |
| 0:14 | loading | 64 ms | 貼圖上傳 | — |
| 0:19 | loading | 71 ms | 沒量到 | — |
| 0:19 | loading | 54 ms | 沒量到 | — |
| 0:20 | loading | 55 ms | 沒量到 | — |
| 0:20 | loading | 53 ms | 沒量到 | — |
| 0:20 | loading | 50 ms | 沒量到 | — |
| 0:20 | loading | 50 ms | 沒量到 | — |
| 0:20 | loading | 62 ms | 沒量到 | — |
| 0:20 | loading | 480 ms | 沒量到 | — |
| 0:21 | loading | 260 ms | 元件 symbol.node.pool.onLoad（在節點啟用／停用裡） | — |
| 0:22 | loading | 63 ms | 沒量到 | — |
| 0:49 | rules-spike | 90 ms | 元件 localizable.label.onLoad（在節點啟用／停用裡）；系統字貼圖 29% | 2 |

## 目前狀況

- **CPU**：最忙的階段，95% 的幀在 10.5 ms 內跑完，一幀預算 16.7 ms。
- **記憶體**：推估最高 376 MB，預算 300 MB（JS 152、GPU 211、畫面 13）。每轉多留 0.28 MB。

各階段 FPS：

| | 階段 | 平均 FPS | 掉幀 | 超過 33 ms | 1% low | GPU 記憶體峰值 |
| --- | --- | --- | --- | --- | --- | --- |
| 🟠 | 載入 | 57.2 | 4.5% | 2.1% | 20 | 180 MB |
| 🟠 | 進遊戲後穩定期 | 59 | 1.5% | 1.4% | 29.9 | 179 MB |
| 🟠 | 待機 | 57.7 | 3.7% | 3.8% | 29.9 | 179 MB |
| 🟢 | 功能列表（3 段） | 59.9 | 0% | 0% | 59.9 | 210 MB |
| 🟢 | 下注紀錄 | 59.3 | 1% | 1% | 29.9 | 180 MB |
| 🟢 | 遊戲規則 | 59.5 | 0.7% | 0.7% | 59.9 | 210 MB |
| 🟠 | 規則後待機 | 58.9 | 1.7% | 1.6% | 29.9 | 210 MB |
| 🟠 | spin（37 段） | 59.1 | 1.3% | 1.3% | 29.9 | 211 MB |
| 🟢 | 加速 spin（3 段） | 61 | 0% | 0% | 53.19 | 210 MB |
| 🟠 | 轉後下注紀錄 | 59.1 | 1.3% | 1.3% | 29.9 | 210 MB |
| 🟢 | 最後待機 | 59.3 | 1% | 1% | 59.9 | 210 MB |

掉幀：應該出現卻沒出現的幀（以螢幕更新率和遊戲幀率上限較低者為準）。

- **進遊戲**：載入完直接能轉
- **Cocos 場景**：節點 2967 · 在畫的 Spine 248 · 其中即時運算 248 · Label 56 · Mask 5 · 粒子系統 6

<details><summary>分數怎麼算</summary>

每項在滿分與零分之間內插。沒量到的項目不計入，分數標暫定。有致命漏洞時該分數最高 49。90 以上綠、70 以上黃、50 以上橘、其餘紅。完整規則在 `protocol/scoring.md`。

| | 看什麼 | 權重 | 這次 | 滿分 | 零分 | 得分 |
| --- | --- | --- | --- | --- | --- | --- |
| 載入階段 | 平均 FPS | 20 | 57.9 FPS | 60 FPS | 40 FPS | 89 |
| 載入階段 | 卡頓 | 15 | 480 ms | 100 ms | 1000 ms | 32 |
| 載入階段 | 卡頓總量 | 10 | 1803 ms | 200 ms | 3000 ms | 19 |
| 載入階段 | 主執行緒堵塞 | 10 | 1.6 % | 10% | 60% | 100 |
| 載入階段 | shader 編譯 | 5 | 23 ms | 20 ms | 200 ms | 94 |
| 載入階段 | 1% low | 5 | 20 FPS | 45 FPS | 15 FPS | 17 |
| 載入階段 | 首次內容繪製 | 10 | 2.5 秒 | 1.8 秒 | 6 秒 | 73 |
| 載入階段 | 可操作時間 | 15 | 22.4 秒 | 10 秒 | 40 秒 | 42 |
| 載入階段 | 載入請求數 | 10 | 569 個 | 150 個 | 600 個 | 4 |
| 幀率穩定度 | 平均 FPS | 60 | 53.3 FPS | 60 FPS | 40 FPS | 67 |
| 幀率穩定度 | 卡頓 | 10 | 90 ms | 50 ms | 1000 ms | 80 |
| 幀率穩定度 | CPU 餘裕 | 10 | 10.5 ms | 4 ms | 16.7 ms | 32 |
| 幀率穩定度 | 1% low | 5 | 29.9 FPS | 50 FPS | 20 FPS | 33 |
| 幀率穩定度 | 節奏不齊 | 5 | 1.3 % | 5% | 50% | 100 |
| 幀率穩定度 | 卡頓頻率 | 5 | 0.2 次/分 | 0.5 次/分 | 6 次/分 | 100 |
| 幀率穩定度 | GPU 餘裕 | 5 | 19.8 ms | 4 ms | 16.7 ms | 0 |
| 資源占用 | GPU 記憶體 | 30 | 211 MB | 200 MB | 600 MB | 97 |
| 資源占用 | JS heap | 15 | 118 MB | 80 MB | 250 MB | 78 |
| 資源占用 | 增長 | 20 | 0.28 MB/轉 | 0.05 MB/轉 | 0.5 MB/轉 | 26 |
| 資源占用 | 大貼圖 | 10 | 0 張 | 0 張 | 8 張 | 100 |
| 資源占用 | 音效 | 10 | 66 MB | 16 MB | 64 MB | 0 |
| 資源占用 | 面板殘留 | 15 | 31.2 MB | 5 MB | 40 MB | 25 |

</details>

這次沒量到：40 轉，押注未改。
