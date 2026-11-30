# slot-page-perf

給一個 HTML5 slot 的網址，agent 自己把遊戲從載入玩到 40 轉，量完交給你一份效能報告：**三個分數、一張全程時間軸、一張「哪裡有問題、怎麼改」的清單**。不需要遊戲原始碼，不用手動操作。

用 Codex、Claude Code 或 Cursor 打開這個資料夾，說「定錨這個網址」，貼上網址就好。

![全程時間軸](examples/sample-slot/timeline.svg)

## 你會拿到什麼

完整範例：[examples/sample-slot/report.md](examples/sample-slot/report.md)（GitHub 上看）、[report.html](examples/sample-slot/report.html)（下載後用瀏覽器開，時間軸可以按階段放大）。這是一個真實 Cocos 2.x slot 的量測結果，遊戲名稱和網址都換掉了。

### 1. 三個分數：一眼看出好不好

| | 分數 | 看什麼 |
| --- | --- | --- |
| 載入階段 | 🟠 54 | FPS、卡頓、首次畫面、可操作時間、請求數 |
| 幀率穩定度 | 🟠 63 | 轉動時的 FPS、1% low、CPU／GPU 餘裕、卡頓頻率 |
| 資源占用 | 🟠 60 | GPU 記憶體、JS heap、每轉記憶體增長、音效、面板關掉後的殘留 |

分數下面直接寫出扣最多分的三個原因，例如：

> 資源占用 −15：增長 0.28 MB/轉：GC 後 heap 108.5 → 112.5 → 116.4 → 117.8 → 118.7 MB（第 5、15、25、35、40 轉後）；場景裡有 5 組節點在轉的過程中變多

### 2. 要處理的清單：問題、位置、改法

每一條都是對得上規則的事實，附上節點路徑、數字和改法，用顏色排先後。範例裡的 19 條節錄：

| # | 問題 | 怎麼改（節錄） |
| --- | --- | --- |
| 🔴 1 | 載入時頓了 14 次，最長 480 ms | 在這一刻錄 DevTools Performance，常見是一次建好整頁節點或同步上傳貼圖 |
| 🟠 3 | 記憶體推估 376 MB，佔 300 MB 預算 125% | GPU 211 MB 是大頭，最大的是 2001×1951、1916×1540 |
| 🟠 4 | Label 文字沒變卻又重畫上傳：遊戲規則頁 96 次、87.86 MB | 列出是哪幾個 Label、在啟用時還是繪製時上傳 |
| 🟠 5 | 載入時請求了 293 個 import JSON | Asset Bundle 的壓縮類型選「合併所有 JSON」 |
| 🟠 8 | 179 個 Spine 看不見但每幀還在算骨頭 | 列出是哪些節點；不用時關 active 或設 paused |
| 🟡 12 | 轉完後 cc.NodePool 裡有 219 個 Spine 停在播完的最後一幀 | 取出時帶著播完的姿勢與附件，列出是哪幾種 |
| 🟡 13 | 載入停在 99% 有 11.1 秒 | 列出那段時間正在下載、最久的是哪幾個檔案 |

### 3. 各階段的讀數

載入、待機、下注紀錄、遊戲規則、一般 spin、加速 spin、轉完後各量一段：平均 FPS、掉幀、1% low、CPU p95、每幀 draw call、GPU 記憶體峰值、最長停頓。每一次停頓也逐條列出原因（貼圖上傳、哪個元件的 onLoad、同時收完多個下載……）。

## 實際用來做什麼

- **找出卡頓、掉幀、記憶體過高的原因**，交給工程師一張有位置、有數字的清單，而不是「感覺有點卡」。
- **版本上線前的健檢**：每款遊戲用同一套流程、同一組門檻量，問題在上線前就列出來。
- **確認是不是真的改好了**：用驗證工具在同一個遊戲上各跑一次「不改」和「改了」，看 draw call、FPS 差多少。

## 工具

| 工具 | 什麼時候用 | 給你什麼 |
| --- | --- | --- |
| **slot-page-perf**（定錨） | 拿到一個網址 | 上面那份報告。agent 自動載入、開面板、轉 40 轉、每 10 轉強制 GC 量記憶體增長 |
| **slot-perf-drill**（往下查） | 報告裡某一條想知道更細 | draw call 最多的是哪一棵節點樹、在哪裡斷批；Spine 快取吃多少記憶體；heap 裡是誰在長、誰握著它；每個節點蓋了幾層畫面、低 FPS 是不是填充率；哪些圖檔夾帶可以無損拿掉的中繼資料 |
| **slot-perf-verify**（驗證） | 想確認「改了這個真的有用」 | 同一個遊戲、同樣的轉數，「不改」和「改了」各跑一次的差距 |
| [art-preflight](https://github.com/derpyhsu/art-preflight)（姊妹工具） | 美術交件前，還沒進遊戲 | 只看檔案：中繼資料、圖集用量、Spine 疊幾層全螢幕、合批估算；可以無損修正 |

跟 agent 說「往下查第 8 條」或「驗證一下清掉 NodePool 的效果」即可，工具的細節在 `skill/` 裡，不用先讀。

## 開始用

1. clone 這個 repo，用 Codex、Claude Code 或 Cursor 打開。
2. 接上 Chrome DevTools MCP（設定已經放好：Cursor 讀 `.cursor/mcp.json`、Claude Code 讀 `.mcp.json`、Codex 把 `docs/codex-mcp.toml` 合併進設定）。
3. 說「定錨這個網址」，貼上遊戲網址。
4. 等 agent 跑完（一輪約 15–20 分鐘），打開 `runs/<時間>-<遊戲>/report.html`。

注意：40 轉會花掉目前的押注。agent 讀畫面上的押注和餘額，不改押注；餘額不夠或讀不到才停下來問。

## 支援範圍

- **Cocos Creator 2.x、3.x**：完整支援，另外讀場景（節點、Spine 模式、Label 快取、Mask、粒子、貼圖格式、引擎設定），並給 Cocos 角度的改法。
- **其他引擎**：同一套流程照跑（載入、轉動、FPS、記憶體、CPU），只是沒有場景那幾條。CPU 改從 Chrome trace 算。

## 細節

<details><summary>一輪量什麼</summary>

- 進網址到第一個 WebGL 幀，以及接著的 loading
- 待機
- 功能列表裡的下注紀錄（轉之前、轉完後各一次）與遊戲規則
- 最多 40 轉（預設 37 轉一般、3 轉加速）；暖機後每 10 轉強制 GC 一次，量記憶體增長
- 畫面上有購買免費遊戲（Feature Buy）鈕時，最後買一次，量到回主遊戲為止；沒有這顆鈕的遊戲不量、不影響分數

探針沿時間記錄每 250 ms 的幀、主執行緒時間、draw call，以及 long task、JS heap、貼圖駐留。Cocos 2.x 掛 `mainLoop`，3.x 掛 `director.tick`。

</details>

<details><summary>分數與門檻</summary>

評分規則在 `protocol/scoring.md`，問題清單的規則在 `protocol/rules.md`，門檻在 `protocol/thresholds.json`。記憶體預算預設 300 MB，是低階手機的經驗值，不是實測，可以改。報告由腳本產生，不手寫：

```
node report/build.js runs/<run>
```

產出 `report.html`（階段可切換的時間軸）。`report.md` 和 `timeline.svg` 是給 GitHub 看的同一份。

</details>

<details><summary>瀏覽器設定</summary>

MCP 設定都帶 `--isolated`：每次啟動用一個全新的暫時設定檔，快取是空的，載入時間才能計分。同一款遊戲要重量時，先重啟 MCP。

`--disable-features=HttpsUpgrades,...` 關掉 Chrome 的 HTTPS-First。新版 Chrome 的全新設定檔預設會擋 `http` 網站（`ERR_BLOCKED_BY_CLIENT`），測試環境常常只有 `http`。

MCP 沒連上時不要改用猜的數字。先把這個伺服器接上。

</details>

<details><summary>邊界</summary>

- evidence 只留網址路徑，不留 query string，避免把 session 寫進檔案。
- 往下查與驗證只做 Cocos 通用的事實，不判斷要不要改、不讀遊戲的商業邏輯。
- 驗證會改動遊戲狀態、做完要重整頁面，也會花 2N 轉的押注，所以只在你要求時才做，結果不進報告。

</details>
