# Coffee Corner POS

咖啡角收銀系統 — 賣現成零食同咖啡、只收現金、離線用得、資料存喺機度。
單檔 HTML PWA，開網址就用得，唔使裝 app、唔使帳號、唔使上網。參考咗市集開單（marketpos）嘅做法。

**Live URL:** https://tamatamagin.github.io/CoffeePOS/  
**Latest:** v21 — native bridge: Filesystem → Documents for CSV/Export JSON; Auto backup (Preferences, freq + keep + restore sheet); Settings 'Offline use' card removed (v20)
**Repo:** https://github.com/tamatamagin/CoffeePOS

---

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 成個 app（inline CSS + JS，~61 KB） |
| `sw.js` | service worker — 離線快取（cache 名 `coffee-pos-vNN`，改版就 bump） |
| `manifest.webmanifest` | PWA manifest（名、icon、theme color `#4A342E`） |
| `icon-192.png`, `icon-512.png` | 咖啡杯 icon（主畫面用） |
| `.nojekyll` | GitHub Pages 唔行 Jekyll |

本機開發目錄：`/root/coffee-pos/`；deploy repo：`/root/coffee-pos-deploy/`（remote `git@github.com:tamatamagin/CoffeePOS.git`，deploy key `/root/.ssh/id_ed25519_coffeepos`）。

---

## 五個分頁

### ☕ Register（收銀）

- 貨品格 2 欄（電話）/ auto-fill（平板・電腦）：撳一下就加一件，右上角 `×N` badge
- 類別 chip 篩選（All / 每個類別＋件數），橫向掃
- 卡片顯示：相（冇相就 ☕ 佔位）＋名＋類別＋價錢＋`N left`
- 剩貨 ≤ low-stock 門檻（設定值，預設 3）著紅；剩 0 蓋「Sold out」唔俾加
- 頂 bar：logo（有先出）＋檔口名＋`Today $73 · 2 orders`
- 底部 cart bar：`N items` ＋ **大字總數** ＋ `🧾 Checkout`

**撳 Checkout → 收款 sheet：**

- 每行 `− / qty / ＋`（減到 0 自動走）
- `Total` 大字（抹毫子後）；有抹嘅話標註 `($1007 Round down $5)`
- `Customer gave` 輸入格：**打數字唔會失焦**（只更新找續行，唔 re-render）
- 快速揀掣：`exact` ＋ 貨幣面值 **10 / 25 / 50 / 100 / 200 / 500** 入面 `≥ total` 嗰啲（最多 4 粒）
  例：$33 → exact / $50 / $100 / $200；$1007 → exact / $500
- `Change` 找續（大字，即時跟住打字更新）；唔夠錢紅字 `Short $X`
- 兩個 dropdown：**rounding mode**（Round to nearest／Round down／Round up／No rounding）＋ **unit**（$1／$5／$10）— 每單即時可改
- `No change` 掣（客人俾多唔找）
- `✓ Confirm payment` → 「Paid $X · Change $Y」畫面 → `Next order`

**點解法（rounding）：** `roundFor(gross, mode, unit)` — down = floor、up = ceil、nearest = round、none = 唔郁。總額係 already 倍數就唔會變（$1005 down $5 仍然 $1005）。

### 📦 Items（貨品管理）

**模型（v15/16，2026-12-19）：數量只經 Stock 改。**
- Items = 貨品定義：**Name、Sale price、Cost、Category (select)、Photo** — 全部必填（photo 除外）
- **冇 Quantity 欄，冇 Reset counter**（已拆走）。
- **新貨品**有 `Opening stock` 欄，必填 → 儲存時寫一條 `stockLogs`（`kind:'opening'`）＋ `stock = opening`
- **改貨品（Edit item）** 只有名／價／cost／category／相／Archive／Delete；改價錢／改名／改類別都會寫一條 `events` audit log。

- **Category chips**（頂，v17）：`All N` ＋ 每個 category ＋ 件數；揀 chip 篩類別
- 列：縮圖／☕、名、類別、`N left`（低存量紅）、價錢；已收起嘅淡色
- `⚠️ Low stock` 篩選掣 — 撳咗淨睇低存量；空嗰陣有 `Show all items` 掣返去晒
- 剩貨計法：`remaining = stock − soldSince(stockResetAt)`
  - 新貨品：`stock = opening`、`stockResetAt = 建立時間`
  - 入貨：`stock = remaining + qty`（即現貨加新批）、`stockResetAt = now`
  - 賣單自動扣：`soldQty(pid, stockResetAt)` 照扣
- unlimited：`stock == null` 係舊 data 先行嘅狀態；新貨品一定要有 opening stock → 而家所有新貨都有限

### 🚚 Stock（入貨記錄）

**v17：4 個 sub-tab chips 喺頂** — `＋ Add stock` · `Cost history` · `All log` · `Report CSV`
- **Add stock**：大掣＋ **Current on-hand** 逐件（`N left · cost $X`、low 紅）＋每行一個 `＋` 掣
- **Cost history**：per-item 成本史（逐批 old→new、`now $X`）＋日期 range
- **All log**：逐條 stock log（newest first、opening 標記）＋ **All changes** audit log
- **Report CSV**：From／To ＋ `All dates` / `Last 7/14/30 days` ＋ Download／Copy

- `＋ Add stock` sheet：每個 active 貨品一行 — 兩個輸入有標籤：**`Qty in`**（今批入咗幾多件）＋ **`New cost $`**（新 cost，留空 = 沿用舊 cost）；貨名下顯示 `N left · last cost $X`
  - **cost 可留空** → 沿用貨品現行 cost（`p.cost`）；有打就更新貨品 cost 同記落 log
  - 實測：貨 80 賣咗 4 → 剩 76；入 10 → **86**（`stock = remaining + qty`，唔係 `stock + qty`）
  - 入貨寫：`stockLogs.push({kind:'stockin'})` ＋ `addEvent('stockin', ...)`
- **Stock CSV report**：From／To 日期（可留空 = 全部）＋ `All dates` / `Last 7/14/30 days` 快揀 ＋ ⬇ Download／Copy
  - columns：`Date, Time, Item, Qty, Cost/unit, Batch cost, Running unit cost`
  - 檔名：`stock.csv` 或 `stock_<from>_<to>.csv`
  - Running unit cost = 截至嗰行嘅最新 cost（用嚟睇 price 變）
- 頁面：逐條 log 卡（`🚚 名 +N`、日期時間、`$5/unit = $120`）＋ `cumulative cost ≈ $X`
- **Cost history by item** section：每件貨一個卡，逐批列出（old → new）＋ `now $X`（最新 cost）
- **All changes (audit log)** section：`S.events`（new/edit/stockin/archive/delete），newest first，最多 100 條

### 📊 Reports（埋數）

- 日期 input（max = 今日）＋ 範圍 chips：Today / Last 3 / 7 / 14 / 30 days（由揀嘅日期向前推）
- Stat grid：Revenue、Orders、Items、Avg order
- Top sellers（前 10，按件數）
- **CSV export**：⬇ Download ＋ Copy
  - A · Item detail（一列一貨品）：Date, Time, Item, Category, Unit price, Qty, Amount
  - B · Receipts（一單一行）：Date, Sale no, Time, Items, **Gross, Round adj**, Total, Paid, Change, No change, Items detail
  - C · Daily overview：Date, Orders, Items, Revenue, Avg order
  - UTF-8 BOM、`\r\n` 行尾、quoted 如有 `," \r\n`
  - 檔名：`coffee-corner_YYYY-MM-DD.csv`（多日加 `_起_訖`）
- Receipts（最新 30）：`#saleNo · HH:MM`、總額、各行、`Cash`／`no change`／`change $X`
- ↗（頂 bar）share report：navigator.share，冇就 clipboard

### ⚙️ Settings（設定）

| Card | 内容 |
|---|---|
| Shop logo | 相片（壓到 240px）→ Register 頂 bar 名左邊；冇就唔出（名同 Today 靠左） |
| Shop name | 檔口名（即時改，top bar 跟住） |
| Default rounding | mode ＋ unit（$1 / $5 / $10）— payment sheet 嗰個係 每單 override |
| Low-stock warning | 門檻（剩 ≤ 呢個數著紅），預設 3 |
| Backup | ⬇ Export backup（`coffee-backup-YYYY-MM-DD.json`）＋ ⬆ Import backup |
| Auto backup | APK 專用：frequency（1/3/7/14 日）＋ keep（7/30/90/180 日）＋ `Backup now` ＋ `Restore…`（列出 snapshots 可揀還原）；存喺 app 私有 Preferences |
| Sale numbers | 每日序號 `#1, #2…`；`↺ Reset today's counter` 掣（今日計數歸零，下單返 #1） |
| Reset all data | 雙重 confirm，清 localStorage（順手 reset UI state） |

---

## 資料模型（localStorage key：`coffee-pos.v1`）

```js
{
  stallName: 'Coffee Corner',
  shopLogo: 'data:image/jpeg;base64,...' | null,   // 240px
  lowStockN: 3,
  round: { mode: 'nearest'|'down'|'up'|'none', unit: 1|5|10 },
  saleSeq: { 'YYYY-MM-DD': N },                    // 每日單號 counter

  products: [{
    id, name, price, cost,                     // cost 必填（新舊）
    cat, stock, stockResetAt (ms),             // stock = 嗰刻現貨；剩 = stock − soldSince(resetAt)
    image (dataURL|null), archived (bool), sortOrder
  }],
  sales: [{
    id, time (ms), saleNo,                    // 每日序號
    lines: [{ productId, name, unitPrice, qty }],
    gross, roundAdj, total,
    roundMode, roundUnit,
    payMethod: 'Cash',
    cashGiven, change, noChange
  }],
  stockLogs: [{ id, productId, name, qty, cost, time, kind: 'opening'|'stockin' }],
  events: [{ id, time, type, text, productId? }]   // new/edit/stockin/archive/delete audit
}
```

**load() 係逐欄重建＋正規化** — 加新 top-level 欄位時：`BLANK()` 加、`load()` 都要加 fallback（例如 `'none'` 唔喺 whitelist 就會靜靜雞變返 nearest — 呢個 bug 出現過一次，已修）。舊單冇 `name` 會由 `productId` 查返。舊 data 冇 round 欄 → 預設 `{nearest, 5}`。

---

## 設計原則 / 決議

- **只收現金**（冇 QR、冇 e-pay）— 一條路，最簡單
- **唔出單、唔駁廚房**（冇 print、冇 stock 預扣、冇 printer）
- **抹毫子 $5 default**（nearest）；unit 揀 **$1／$5／$10／Other…（自訂 1–1000 任何整數）**；面值池 10/25/50/100/200/500
- **「No rounding」 persists**（reload 唔會變返）
- **打數字唔失焦**：got input 只 update 嗰行（`gotInput`），唔 re-render sheet；同樣 `stockRow` 唔 re-render
- **iOS 坑**：`<input list>` datalist 唔 support → Category 用真 `<select>`；橫向溢出要 `.sheet *{min-width:0}`＋`max-width:100%`
- **每日單號**：唔用 random hex（舊），用 `saleSeq[day]`
- **數量只經 Stock（Option A）**：items 冇 Quantity 欄、冇 Reset counter；新貨 Opening stock、之後入貨記錄；入貨加落 **current on-hand**（`remaining + qty`）；所有改動寫 `events` audit
- **顏色**：咖啡棕 `#4A342E`（header、主掣、selected）、奶油底 `#FEFADF`、赭褐 `#9D7834`（clay，No change on）、danger `#A63A2C`、muted `#6B6B5C`

---

## 開發・改版流程

```bash
# 改 /root/coffee-pos/index.html 後：
cd /root/coffee-pos
#   → 改 sw.js 個版本號 (coffee-pos-v16 → v17) 每次改都要 bump！

# push：
cd /root/coffee-pos-deploy
cp /root/coffee-pos/index.html /root/coffee-pos/sw.js /root/coffee-pos/manifest.webmanifest /root/coffee-pos/icon-*.png .
git add -A && git commit -m "..." && GIT_SSH_COMMAND="ssh -i /root/.ssh/id_ed25519_coffeepos" git push origin main

# 驗 live 版本（Pages 通常 1–3 分鐘）：
curl -s https://tamatamagin.github.io/CoffeePOS/sw.js | grep -o 'coffee-pos-v[0-9]*'
```

**QA（Playwright，本機用）:** `/tmp/coffee-qa17.js`（seed 4 貨品 → 開單 → 收款 → round $10 → 入貨 → 埋數 → CSV → 設定），`/tmp/coffee-ios9.js`（375/360/320 overflow 量度），`/tmp/coffee-nonetest.js`（round none persist）。
跑法：
```bash
cd /usr/local/lib/hermes-agent && NODE_PATH=/usr/local/lib/hermes-agent/node_modules node /tmp/coffee-qa17.js
```
睇 output：最重要係 `ERRORS: none` 同 `scrollWidth == clientWidth`。

**sw.js**：network-first（fetch 成功就更新 cache，跌線用 cache），`ASSETS = ['./', './index.html', './manifest.webmanifest', './icon-192.png', './icon-512.png']`。改版 bump 個 cache 名。

---

## 已知限制 / 未來可以加

- localStorage ~5 MB — 相片多會爆（有 `Storage full` toast）；每張貨品相壓到 760px JPEG（~4–90 KB）
- 清 browser cache / 換 browser 會冇晒 → 教用家「Settings → Export backup」定期做
- 唔係多-user、唔係 sync（單機，localStorage 各自一份）
- 冇 stock 預扣（賣完就冇嗰行）— 收銀時唔夠貨擋住加法（`Only N left`）
- Cost 唔係歷史加權平均（每批 log 各自記；貨品 cost 係最新）
- Reports Receipts 只顯示 30 張（CSV 就有晒 range 全部）
- 冇 undo（刪單）功能
