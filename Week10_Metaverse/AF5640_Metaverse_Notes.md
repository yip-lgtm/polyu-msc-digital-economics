# AF5640 — Metaverse Economics and Ecosystems 核心筆記

> PolyU MSc | Week 10 | 2026年6月
> 基於 Brookings 論文 + Cathy Hackl + Matthew Ball，並補入經濟學機制、量化關係與反方證據。

## 0. 本章要解決甚麼問題

Metaverse（元宇宙）最容易被寫成口號：戴上頭盔、買虛擬土地、品牌開虛擬店。
但 AF5640 要問的是經濟問題：誰創造價值、誰擁有資產、誰收租、誰承擔風險？
如果一個虛擬世界沒有持續回訪的用戶、沒有可交易的稀缺品、沒有創作者收入，
它只是一次性行銷活動，不是經濟體。
因此本章先比較三種定義，再拆解七大元素、四種商業模式、市場規模預測、
香港案例與四類挑戰，最後用心智模型和深度問題檢驗這些說法能否成立。
閱讀時要分清三層證據：已發生的交易與用戶行為、企業公布的投入、
以及 2030 年的預測；三者可信度完全不同，不能混為一談。

## 1. 中英對照雙語表 Bilingual Glossary

| 中文 | English | 本章精確含義 |
|---|---|---|
| 元宇宙 | Metaverse | 持久、同步、可沉浸的 3D 世界網絡 |
| 持久性 | Persistence | 用戶離線後世界狀態與資產仍然存在 |
| 空間運算 | Spatial Computing | 以三維空間位置組織運算與互動 |
| 擴展實境 | Extended Reality (XR) | VR、AR、MR 的統稱 |
| 用戶生成內容 | User-Generated Content (UGC) | 用戶而非平台獨家製作的內容 |
| 創作者經濟 | Creator Economy | 創作者靠內容、資產與粉絲關係賺錢 |
| 可互操作性 | Interoperability | 資產與身份可跨平台使用 |
| 去中心化 | Decentralization | 控制權分散，而非單一公司決定規則 |
| 沉浸式商務 | Immersive Commerce | 在虛擬空間展示、試用與購買 |
| 虛擬土地 | Virtual Land | 平台劃分、可擁有或租賃的虛擬地塊 |
| 網絡效應 | Network Effect | 用戶愈多，每位用戶價值愈高 |
| 平台抽成 | Platform Take Rate | 平台從交易額抽取的百分比 |
| 延遲 | Latency | 動作發生到畫面回應之間的時間 |
| 數字鴻溝 | Digital Divide | 設備、網絡與技能造成的使用差距 |
| 虛擬資產服務提供者 | Virtual Asset Service Provider (VASP) | 受監管的虛擬資產交易等服務商 |

## 2. Metaverse 嘅 3 大定義

### 2.1 Matthew Ball（VC / 作家）

Matthew Ball (2022) 在《The Metaverse: And How It Will Revolutionize Everything》
把 Metaverse 定義為可擴展、持久、實時渲染的 3D 世界與模擬網絡，
能被近乎無限數量的用戶同步體驗，並保留身份、歷史、權利與支付連續性。
原文引句是："The Metaverse is an expansive network of persistent,
real-time rendered 3D worlds and simulations that can be experienced
synchronously by an effectively unlimited number of users."
這定義刻意不綁定 VR 頭盔：手機或電腦上的持久 3D 世界也可屬於其中，
關鍵是同步、持久與經濟連續性，而非某一件硬件。

核心特性有五：持久性（Persistent）、實時 3D 渲染、同步體驗、
無限用戶、經濟體系。五者缺一，體驗就退化：
沒有持久性只是多人遊戲房間；沒有同步只是單機 3D；
沒有經濟體系則資產與勞動無法累積。

### 2.2 Cathy Hackl（Metaverse 教母）

Cathy Hackl 的實務定義是：Metaverse = Web3 + Spatial Computing + XR + 區塊鏈。
三大技術支柱為 XR（VR/AR/MR）、Web3（區塊鏈 / NFT / DAO）、
Spatial Computing（空間運算）。
這定義對品牌經理有用，因為它直接對應預算項目：設備、鏈上資產、空間體驗。
弱點是把技術清單當成用戶價值；用戶不會因為用了區塊鏈就自動回訪。

### 2.3 Meta（Mark Zuckerberg）

Meta 的說法是："An embodied internet where you're in the experience,
not just looking at it." 強調沉浸式、3D、社交。
這是平台公司的定義：互聯網由「看螢幕」變成「身處其中」，
社交圖譜與廣告庫存隨之搬入 3D 空間。
它與 Ball 的差別在於：Meta 預設由一家公司營運入口，
Ball 則要求跨世界連續性，兩者在互操作性上利益相反。

### 2.4 定義的歷史根源

Neal Stephenson (1992) 在小說《Snow Crash》創造 "Metaverse" 一詞，
描繪用戶以化身進入的虛擬城市；Edward Castronova (2005)
在《Synthetic Worlds》已用經濟學分析虛擬世界內的貨幣、生產與貿易，
證明虛擬資產價格會受真實供求影響。
Anton Korinek (2023) 則把討論拉回價值創造：體驗與連接，
而非單純炒賣稀缺地塊。三位作者合起來提醒我們：
文學想像、虛擬經濟實證、政策經濟學是三種不同證據。

```mermaid
flowchart TD
    A[Stephenson 1992 文學概念] --> B[Castronova 2005 虛擬經濟實證]
    B --> C[Ball 2022 持久同步世界定義]
    B --> D[Hackl 品牌與 Web3 實務定義]
    C --> E[Korinek 2023 體驗與連接價值]
    D --> E
    E --> F{有持續用戶與交易嗎}
    F -->|有| G[經濟體]
    F -->|沒有| H[行銷活動或投機市場]
```

## 3. Metaverse 7 大核心元素（Matthew Ball 框架）

1. 沉浸式體驗（Immersive UX）：VR / AR / XR，未來或有腦機接口。
2. 用戶生成內容（UGC）：Roblox、Fortnite 與創作者經濟。
3. 經濟體系（Economy）：虛擬商品、NFT、Token。
4. 社交互動（Social）：虛擬聚會、協作。
5. 可互操作性（Interoperability）：跨平台資產、統一身份。
6. 去中心化（Decentralization）：DAO、區塊鏈。
7. 基礎設施（Infrastructure）：GPU / 5G / 雲端。

七元素不是購物清單，而是一條因果鏈：基礎設施決定延遲與畫質，
畫質決定沉浸感，沉浸感與社交決定停留時間，
UGC 決定內容供給，經濟體系決定創作者是否留下來，
互操作性與去中心化決定價值被平台還是用戶拿走。

```mermaid
mindmap
  root((Metaverse 七元素))
    沉浸式體驗
      VR AR XR
      腦機接口
    UGC
      Roblox
      Fortnite
    經濟體系
      虛擬商品
      NFT Token
    社交互動
      聚會
      協作
    互操作性
      跨平台資產
      統一身份
    去中心化
      DAO
      區塊鏈
    基礎設施
      GPU
      5G 雲端
```

## 4. Metaverse vs Web3 vs Internet

| 項目 | Internet | Web3 | Metaverse |
|---|---|---|---|
| 出現年份 | 1990s | 2010s | 2020s |
| 維度 | 2D | 2D/3D | 3D |
| 擁有 | 公司 | 用戶 | 公司/DAO |
| 互動 | 點擊 | 交易 | 沉浸式 |
| 沉浸感 | 低 | 低 | 高 |
| 經濟 | 廣告 | Token | 雙重 |
| 代表 | Google, Meta | Ethereum, Uniswap | Roblox, Meta |
| 投資規模 | US$數萬億 | US$1,000 億+ | US$5,000 億+（預計 2030）|

這表要批判地讀：「擁有」一欄最含糊。買了 NFT 只代表鏈上記錄屬於你，
不代表你擁有圖片版權、平台伺服器或遊戲規則；
平台停運，資產的用途可以歸零。所有權必須拆成四層：
記錄所有權、使用權、收益權、治理權，四者經常不在同一人手上。

## 5. Metaverse 商業模式（Cathy Hackl 4 大模式）

### 5.1 沉浸式商務（Immersive Commerce）

虛擬商店 + 試穿；例子包括 Nike Nikeland on Roblox、
Gucci Garden on Roblox、Balenciaga Fortnite collaboration。
原文預計 2030 年市場 US$2,000 億。
經濟邏輯是把「逛街的社交與展示」搬到邊際成本近零的空間，
但轉化率仍要與普通電商比較：3D 試穿若不能減少退貨或提高客單價，
就只是昂貴的廣告位。

### 5.2 沉浸式娛樂（Immersive Entertainment）

演唱會 + 表演 + 遊戲；Travis Scott Fortnite 有 12.3M 觀眾，
另有 Ariana Grande Fortnite 與 Decentraland Metaverse Festival。
觸及全球觀眾、零距離，是它相對實體場館的真正優勢：
場館容量不再是瓶頸，瓶頸變成平台分發與注意力競爭。

### 5.3 沉浸式學習（Immersive Learning）

VR 課堂 + 培訓；例子有 ENGAGE（VR 教育）、Spatial（虛擬會議）、
Osso VR（外科手術培訓），覆蓋教育、醫療與企業培訓。
學習場景的價值最可量度：培訓時間、錯誤率、技能保留率，
比品牌曝光更容易做對照實驗。

### 5.4 沉浸式工作（Immersive Work）

VR 會議 + 虛擬總部；例子有 Meta Horizon Workrooms、Microsoft Mesh、
Accenture 60,000 VR 頭盔，代表遠程協作新模式。
但工作場景要與 Zoom、Teams 的低摩擦競爭：
戴頭盔開一小時會的疲勞與暈動，是採用率的硬約束。

```mermaid
sequenceDiagram
    participant U as 用戶
    participant P as 平台
    participant C as 創作者
    participant B as 品牌
    U->>P: 進入虛擬空間並停留
    B->>P: 支付場地與曝光費用
    C->>P: 上架虛擬商品與體驗
    U->>C: 購買商品或門票
    P->>C: 分成後結算
    P->>B: 提供參與與轉化數據
```

## 6. Metaverse 對經濟嘅影響

### 6.1 市場規模預測

| 來源（發表年份） | 目標年份 | 數字 | 口徑與狀態 |
|---|---|---|---|
| Bloomberg Intelligence（2021） | 2024 | 約 US$8,000 億 | 較窄口徑，主要計遊戲、現場娛樂、社交商務與廣告等市場機會；這是 2021 年高峰期的預測，不是已實現收入 |
| McKinsey《Value creation in the metaverse》（2022 年 6 月） | 2030 | US$4–5 萬億（上限約 US$5 萬億） | 自下而上計消費者與企業用例的經濟影響，電商佔 US$2.0–2.6 萬億；屬影響估算，不是單一市場的銷售額 |
| Citi GPS《Metaverse and Money》（2022 年 3 月） | 2030 | US$8–13 萬億 | 廣義 total addressable market（TAM），假設 Metaverse 成為下一代互聯網、用戶可達約 50 億；口徑最闊，不能與窄口徑直接比較 |
| Goldman Sachs（2021 年 12 月報告，經 2022 年報道引述） | 長期／2030 前後情景 | 樂觀情景約 US$12.5 萬億 | 情景而非基準預測：假設約 70% 數字經濟轉入 Metaverse 且規模再擴大；引用時必須寫明是 bullish scenario |

> **更正記錄（2026-12-13 返工）**：舊版把「Bloomberg 2030 年 US$2.5 萬億」列作確定預測，但核查後未能找到 Bloomberg Intelligence 以該年份與數字發表的原始報告；US$2.5 萬億較常見於 Goldman Sachs 區間的下限或二手轉述。為免誤引，舊數字已刪除，改列 Bloomberg Intelligence 2021 年約 US$8,000 億（2024 年）這一可核實說法，其餘三家亦補回發表年份與口徑。

四個數字相差逾十倍，說明分歧不在算術而在定義：
是否把遊戲、電商、廣告、硬件、企業軟件全部計入，
計的是銷售額、經濟影響還是 TAM，目標年份與情景又是否相同。
引用時必須同時交代「邊年發表、計甚麼、邊個情景」，
否則數字只是修辭。尤其 2021–2022 年的預測發表於行業高峰，
之後 NFT 與虛擬土地市場大幅收縮，這些數字應讀作當年的情景假設，
而非今日仍有效的共識。

### 6.2 7 大行業應用

| 行業 | 應用 | 案例 |
|---|---|---|
| 遊戲 | UGC + 虛擬商品 | Roblox, Fortnite |
| 社交 | 虛擬聚會 | Meta Horizon, VRChat |
| 教育 | 沉浸式學習 | ENGAGE, Spatial |
| 醫療 | 手術模擬 | Osso VR |
| 零售 | 虛擬商店 | Nike, Gucci |
| 辦公 | 虛擬總部 | Meta Horizon Workrooms |
| 金融 | 虛擬資產 | Decentraland, Sandbox |

### 6.3 創作者經濟

更正後數字：Roblox 2024 年 developer exchange fees 約 US$9.228 億（公司財務披露口徑）；舊版 US$3.5 億與披露不符，已刪除。
Fortnite 走 UGC 模式（Unreal Editor for Fortnite）；
YouTube 是廣告分成模式延伸；Patreon 是訂閱模式。
四者代表四種收入來源：平台分成、工具生態、廣告、訂閱。
創作者真正關心的是可預測性：分成比例會否被平台單方面更改，
演算法分發是否穩定，資產能否帶走。

創作者淨收入可用下式拆解，抽成與獲客成本是兩個最常被忽略的漏斗：

$$R_{creator}=GMV \times (1-\tau_{platform})-C_{production}-C_{acquisition}$$

網絡效應的粗略上界常用 Metcalfe 關係表達，但真實價值受活躍率打折：

$$V \approx k \cdot (aN)^2,\quad 0<a\le 1$$

其中 $N$ 是註冊用戶，$a$ 是活躍比例；只報註冊數會系統性高估價值。
市場規模預測則應寫成可審計的乘法，而非單一數字：

$$TAM = Users \times AdoptionRate \times ARPU \times Frequency$$

任何一項假設翻倍，TAM 就翻倍；預測分歧正源於此。

```mermaid
pie title 四種創作者收入來源示意
    "平台分成" : 35
    "廣告" : 30
    "訂閱" : 20
    "虛擬商品直銷" : 15
```

## 7. 香港 Metaverse 應用

### 7.1 政府 + 公共服務

Cyberport 設 Web3 + Metaverse Hub；數碼港培育本地 Metaverse 項目；
智慧城市把 5G + IoT + Metaverse 整合。
政府角色應是基建、標準與監管清晰度，而非替市場選贏家。

### 7.2 金融 + 商業

HSBC 探索 Metaverse 金融服務；Animoca Brands 是本地 Metaverse 龍頭，
為 Sandbox 母公司，投資 Web3 + Metaverse 項目；2022 年 1 月 18 日公司公布完成約 US$3.589 億融資，投前估值逾 US$50 億（Animoca Brands 官方公布，2022），同年 7 月追加融資時估值約 US$59 億。
香港大學開設 Metaverse 相關課程。
Animoca 的意義在於它把香港連接到全球虛擬資產資本與 IP 授權網絡，
但估值不等於現金流，2022 年正是行業高點，引用時要標明年份。

### 7.3 娛樂 + 文化

香港迪士尼探索 Disney Metaverse；海洋公園做沉浸式體驗；
本地歌手探索虛擬演出。文化場景的優勢是 IP 與現場體驗結合，
風險是把一次性打卡活動誤當長期社群。

### 7.4 挑戰

人才短缺、監管不明、投機泡沫、用戶接受度，是原文列出的四項。
四者互相放大：監管不明推高融資成本，人才短缺推高製作成本，
投機泡沫又令真實用戶卻步。

```mermaid
timeline
    title 香港 Metaverse 相關節點
    2022 : Web3 政策宣言與 Animoca 估值高點
    2023 : SFC VASP 牌照制度生效
    2024 : e-HKD 試驗推進
    2025 : 穩定幣條例生效
    2030 : 原文市場規模預測目標年
```

## 8. 4 大挑戰 + 解決方法

### 8.1 技術挑戰

硬件門檻高（VR 頭盔 US$300-1,000）、網絡延遲（需要 5G/6G）、
計算力需求；解決方向是硬件普及 + 5G + 雲端渲染。
延遲有硬上限：頭部轉動到畫面更新若太慢會引發暈動，
這是生理約束，不是行銷可以繞過的。

$$Latency_{total}=Latency_{input}+Latency_{network}+Latency_{render}+Latency_{display}$$

### 8.2 經濟挑戰

投機泡沫（NFT 2021-2022 崩盤）、流動性不足、估值難；
解決方向是監管 + 實用應用 + 投資者教育。
虛擬土地價格由預期租金與轉售預期組成，後者一旦消失，
價格會跌回使用價值，這正是泡沫破裂的機制。

### 8.3 社會挑戰

沉迷 + 心理健康、數字鴻溝、身份認同；
解決方向是數碼健康 + 普及 + 教育。
沉浸感愈強，廣告與行為操縱愈難被察覺，兒童保護尤其重要。

### 8.4 監管挑戰

虛擬資產監管（VASP + 穩定幣）、數據私隱（PDPO）、跨境稅務；
解決方向是國際協調 + 明確規則。
虛擬世界內的收入在哪個司法管轄區課稅、虛擬盜竊如何定性，
至今仍是灰區。

```mermaid
quadrantChart
    title 挑戰的影響與可控程度
    x-axis 可控程度低 --> 可控程度高
    y-axis 影響低 --> 影響高
    quadrant-1 優先處理
    quadrant-2 需要國際協調
    quadrant-3 監察
    quadrant-4 快速改善
    硬件價格: [0.75, 0.70]
    網絡延遲: [0.55, 0.85]
    投機泡沫: [0.30, 0.90]
    數字鴻溝: [0.60, 0.65]
    跨境稅務: [0.25, 0.60]
```

## 9. 重要概念比較

### 9.1 虛擬土地 4 大平台

| 平台 | 公司 | 區塊鏈 | 總地塊 |
|---|---|---|---|
| Decentraland | Decentraland Foundation | Ethereum | 90,601 |
| Sandbox | Animoca Brands | Ethereum | 166,464 |
| Otherside | Yuga Labs | Ethereum | 200,000 |
| Spatial | Spatial Labs | Polygon | 開放 |

地塊總數是人造稀缺：平台隨時可增發新地圖稀釋舊地價值，
所以稀缺性取決於平台承諾與治理，而非物理定律。

### 9.2 VR 頭盔市場（2025）

| 公司 | 產品 | 價錢 | 銷量（2024）|
|---|---|---|---|
| Meta | Quest 3 | US$499 | 800 萬+ |
| Apple | Vision Pro | US$3,499 | 50 萬+ |
| Sony | PSVR2 | US$549 | 600 萬+ |
| Pico | Pico 4 | US$429 | 100 萬+ |
| HTC | Vive XR | US$899 | 50 萬+ |

價格帶顯示市場分層：Quest 以補貼換裝機量，Vision Pro 以高價賣空間運算，
兩者賭的是完全不同的採用曲線。

## 10. Capstone Paper 連結

AF5640 為 Capstone 提供五條線索：沉浸式金融（Metaverse + Trading）、
虛擬資產（NFT + 虛擬土地）、創作者經濟（平台經濟延伸）、
香港動漫（Animoca Brands 案例）、未來工作（OpenClaw + Metaverse）。
寫 Capstone 時每條線索都要落到可量度變量：交易量、留存率、
創作者收入分佈、監管事件，而非停留在概念圖。

必記關鍵詞：Metaverse、Matthew Ball 7 大元素、Cathy Hackl 4 大商業模式、
UGC / Creator Economy、Roblox / Fortnite / Decentraland、VR / AR / XR / MR、
Spatial Computing、虛擬土地 / NFT、Animoca Brands、Web3 + Metaverse、沉浸式商務。

## 11. 5 個核心心智模型

### 核心心智模型 1：經濟體而非場景
先問有沒有重複交易與收入分配，再問畫面是否漂亮；
場景可以租，經濟體需要制度。

### 核心心智模型 2：活躍用戶而非註冊用戶
價值由同時在線與回訪決定，註冊數只是上限；
用 $aN$ 而非 $N$ 估值。

### 核心心智模型 3：所有權四層拆分
記錄、使用、收益、治理四層分開看，
避免把 NFT 收據誤當完整產權。

### 核心心智模型 4：平台抽成即稅率
抽成決定創作者供給彈性；抽成太高，優質創作者會遷移或停產，
與稅收的拉弗曲線邏輯相同。

### 核心心智模型 5：預測即假設乘積
市場規模等於用戶、採用率、ARPU、頻率的乘積；
質疑預測就是逐項質疑假設。

## 12. 3 個根本分歧

### 根本分歧 1：中心化平台還是去中心化協議
Meta 模式靠補貼硬件與統一體驗換規模；
Web3 模式靠資產可攜與 DAO 治理換信任。
分歧核心是誰有權改規則、抽多少成。

### 根本分歧 2：稀缺炒賣還是體驗價值
虛擬土地與 NFT 價格曾由轉售預期驅動；
Korinek (2023) 主張長期價值來自體驗與連接。
兩者對同一資產給出完全不同的估值。

### 根本分歧 3：頭盔必需還是多終端並存
Ball 的定義不綁硬件，Meta 與 Apple 則押注頭戴設備。
若手機已能提供足夠社交與交易，頭盔只是高端入口而非門票。

## 13. 10 條深度問題

- 深度問題 1：若平台停運，虛擬資產的四層所有權還剩甚麼？
- 深度問題 2：為何四家機構 2030 年預測可相差五倍？
- 深度問題 3：創作者分成多少才足以留住優質供給？
- 深度問題 4：沉浸式商務如何證明比普通電商更能轉化？
- 深度問題 5：虛擬土地的人造稀缺靠甚麼維持可信度？
- 深度問題 6：延遲與暈動如何限制工作場景的採用？
- 深度問題 7：香港的監管清晰度如何轉化為真實競爭優勢？
- 深度問題 8：網絡效應在虛擬世界為何可能反轉為擁擠成本？
- 深度問題 9：兒童與弱勢用戶在沉浸環境需要甚麼額外保護？
- 深度問題 10：甚麼證據出現時，我們應判定 Metaverse 論述失敗？

## 14. Deep Dive 專題

### Deep Dive 1：Travis Scott 演唱會的單位經濟
12.3M 觀眾同時進入 Fortnite，邊際場館成本近零，
收入來自皮膚、表情與品牌曝光而非門票。
它證明分發規模，卻不證明用戶願意為虛擬土地付費；
把演唱會成功外推到地產市場是範疇錯誤。
單位經濟上要分開三條收入線：一次性皮膚與表情銷售、
品牌贊助曝光、以及演唱會後玩家的留存與回訪。
邊際場館成本近零不代表總成本近零——藝人授權、製作、
伺服器擴容與客服都是固定或半固定成本，要攤分到每位觀眾才知賺蝕。
Lehdonvirta (2009) 指出虛擬物品需求來自功能、享樂與社交三種屬性；
演唱會皮膚賣的主要是社交屬性（「我有去過」的身份訊號），
這解釋了為何它能在活動結束後仍保留價值，
也提醒我們：身份訊號的價值依賴社群共識，共識散了價值就散。
覆核問題：活動後 30 日，參與者的回訪率與消費是否高於未參與的對照組？
沒有這組數字，12.3M 只是觸及量，不是經濟證據。

### Deep Dive 2：Roblox 創作者分成與供給彈性
Roblox 2024 年 developer exchange fees 約 US$9.228 億，約佔同年收入 US$36.02 億的 25.6%。
要評估生態健康，還需看收入中位數而非總額：
若頭部 1% 拿走大部分，長尾創作者仍會流失。
2024 年總分成約 US$9.228 億，但分佈極度傾斜：
公開報道引述的公司經濟影響數據顯示，2024 年 DevEx 參與者
中位數收入約 US$1,575，而頭部 10 名創作者平均約 US$3,390 萬，
頭部 1,000 名平均約 US$82 萬——總額增長與典型創作者收入是兩回事。
供給彈性因此要分層看：頭部工作室對抽成與演算法變化最敏感，
因為他們有遷移能力；長尾創作者的退出更多源於收入低於機會成本。
Castronova (2005) 早已指出虛擬經濟的收入分佈會複製現實的冪律；
平台若只宣傳總分成而不披露中位數，就是用總額掩蓋分佈。
評估生態健康的三個指標：中位數收入、新創作者 12 個月存活率、
以及收入前 1% 佔比的變化方向。

### Deep Dive 3：NFT 2021-2022 崩盤的傳導鏈
流動性收縮先打擊轉售預期，再打擊抵押品價值，
最後令以 NFT 為收入的項目現金流斷裂。
教訓是把資產價格與經營收入分開記帳。
傳導鏈可拆四步：第一，宏觀流動性收緊令投機資金撤出；
第二，轉售預期消失，NFT 地板價與虛擬土地價格急跌；
第三，以 NFT 為抵押或收入來源的項目（遊戲獎勵、土地租金、
品牌授權分成）現金流同步收縮；第四，項目裁員或停運，
進一步削弱資產的使用價值，形成負反饋。
Korinek (2023，Brookings Metaverse economics 系列) 強調
Metaverse 的價值創造來自放寬物理稀缺、創造新體驗，
而非把稀缺人工搬進虛擬世界再炒賣；
崩盤正好驗證：靠人造稀缺定價的部分最先消失，
靠真實使用（遊戲、社交、創作工具）的部分留了下來。
記帳原則：經營收入用現金流估值，投機資產用壓力情景估值，
兩者混在一起，繁榮期會高估、衰退期會爆煲。

### Deep Dive 4：Animoca Brands 與香港定位
Animoca 以 Sandbox 與投資組合連接 IP、遊戲與虛擬資產，
2022 年 1 月融資投前估值逾 US$50 億（官方公布）、7 月追加融資估值約 US$59 億。香港優勢在普通法、金融基建與監管試點，
弱點在本地用戶規模小，必須做跨境生意。
估值要讀作融資事件而非市場定價：2022 年 1 月逾 US$50 億是
私募投前估值，7 月約 US$59 億是追加融資時的隱含估值，
兩者都發生在 NFT 高峰前後，不能當作今日的可變現價值。
Animoca 的資產負債表邏輯是「投資組合 + IP 授權 + 自有平台」：
Sandbox 的土地與代幣收入隨市場週期波動，
投資組合的未實現收益更隨幣價起伏，
所以它的估值彈性遠高於一般遊戲公司。
對香港的啟示不在估值數字，而在功能定位：
香港提供普通法合約、融資渠道與監管試點（VASP、穩定幣框架），
用戶與收入則主要來自海外——這是「監管與資本在港、市場在外」模式。
風險亦在此：海外監管或幣價逆轉時，本地就業與稅基的緩衝有限。

### Deep Dive 5：頭盔補貼戰的博弈
Quest 3 定價 US$499、Vision Pro US$3,499，
前者買裝機量與商店抽成，後者賣硬件毛利與生態鎖定。
勝負取決於內容供給是否跟上裝機量，而非單一規格。
這是典型的雙邊市場冷啟動問題（Rochet & Tirole, 2003）：
用戶因內容而買硬件，開發者因裝機量而做內容，
補貼的作用是先把一邊推過臨界點。
Quest 的低價補貼買的是商店抽成與廣告的長期現金流，
Vision Pro 的高價則把風險轉嫁給早期採用者與開發者，
賭的是空間運算的生產力場景而非遊戲。
判斷補貼是否值得，要看每台補貼換來的終身價值：
$$LTV = \sum_{t} \frac{商店抽成_t + 廣告_t + 訂閱_t}{(1+r)^t} - 硬件補貼$$
若用戶買了頭盔卻在三個月後閒置，補貼就是沉沒成本。
所以真正的領先指標不是出貨量，而是月活躍設備與
每台設備的內容消費時數；這兩項不公開時，出貨數字要打折讀。

## 15. 詳解

### 詳解 1
平台停運後，鏈上記錄仍在，但使用權依賴伺服器與客戶端，
收益權依賴買家，治理權依賴社區能否分叉重建。
所以資產殘值約等於社區重建能力，而非購買價。

### 詳解 2
預測口徑不同：有的只計虛擬商品，有的計入硬件、廣告與企業軟件。
用 TAM 乘法逐項對照用戶、採用率、ARPU 與頻率，
五倍差距通常來自採用率與口徑，而非計算錯誤。

### 詳解 3
分成要覆蓋製作成本、獲客成本與機會成本。
用 $R_{creator}$ 公式反推：GMV 不變時抽成每升 10 個百分點，
創作者淨收入同比例下跌，邊緣創作者先退出。

### 詳解 4
需要對照實驗：同一商品在 2D 頁面與 3D 試穿的轉化率、退貨率、
客單價隨機分組比較。沒有對照組的訪客數，
如 Nikeland 的流量，只能證明好奇心，不能證明銷售增量。

### 詳解 5
人造稀缺靠平台公開承諾、治理投票與聲譽成本維持。
若平台增發地塊的收益大於聲譽損失，承諾就不可信，
理性買家應為此折價。

### 詳解 6
總延遲由輸入、網絡、渲染、顯示四段相加，
任何一段超標都會引發不適。工作場景要求長時間佩戴，
容忍度遠低於短時遊戲，所以採用曲線更慢。

### 詳解 7
VASP 與穩定幣規則降低合規不確定性，
令銀行、託管與保險願意服務相關企業。
優勢要落到牌照處理時間、融資成本與人才流入等指標才算成立。

### 詳解 8
用戶太多會造成伺服器擁擠、騷擾增加、內容質量下降，
邊際用戶價值可由正轉負。分區、審核與社群治理成本隨規模上升，
網絡效應不是單調遞增的。

### 詳解 9
沉浸環境收集眼動、動作與生理數據，
廣告操縱更隱蔽。需要年齡驗證、預設私隱、消費上限、
家長控制與獨立審計，而非只靠用戶協議。

### 詳解 10
若多年後活躍用戶、創作者中位收入與重複交易仍停滯，
而投入只靠補貼維持，就應判定論述失敗。
預先寫下失敗條件，才能避免事後搬龍門。

## 15.5 學者錨點（Scholarly Anchors）

| 學者與年份 | 貢獻 | 對本章的約束 |
|---|---|---|
| Stephenson (1992) | 小說《Snow Crash》首創 Metaverse 一詞 | 概念源頭是文學想像，不是技術規格；引用時分清想像與產品 |
| Castronova (2005) | 《Synthetic Worlds》：虛擬經濟可作真實經濟研究 | 虛擬收入分佈與通脹要用經濟學工具量度，不能只看總額 |
| Lehdonvirta (2009) | 虛擬物品需求的功能／享樂／社交屬性 | 解釋皮膚、土地、收藏品為何有人買，也預示共識散失時價值如何消失 |
| Rochet & Tirole (2003) | 雙邊市場定價理論 | 頭盔補貼與平台抽成要用雙邊邏輯分析，不能只看硬件毛利 |
| Korinek (2023) | Brookings「Metaverse economics」系列：價值來自放寬物理稀缺 | 區分真實價值創造與人造稀缺炒賣，是本章估值的判準 |

## 16. 資源 Resources

市場規模與估值數字來源（發表年份已標明，引用時連口徑一併引用）：

- Bloomberg Intelligence (2021)：Metaverse 市場機會約 US$8,000 億（2024 年，窄口徑）
- McKinsey & Company (2022). *Value creation in the metaverse*. 2030 年影響上限約 US$5 萬億
- Citi GPS (2022 年 3 月). *Metaverse and Money: Decrypting the Future*. 2030 年 TAM US$8–13 萬億（廣義口徑）：https://www.citigroup.com/global/insights/metaverse-and-money_20220330
- Goldman Sachs (2021 年 12 月報告，2022 年報道引述)：樂觀情景約 US$12.5 萬億（情景假設，非基準預測）
- Animoca Brands (2022 年 1 月 18 日官方公布)：融資約 US$3.589 億，投前估值逾 US$50 億：https://www.animocabrands.com/animoca-brands-raises-usd358888888-at-usd5b-valuation-to-grow-the-open-metaverse
- Roblox 公司財務披露：2024 年 developer exchange fees 約 US$9.228 億

- Brookings Metaverse: https://www.brookings.edu/topic/metaverse/
- Cathy Hackl: https://www.cathyhackl.com/
- Matthew Ball: https://www.matthewball.vc/
- Roblox: https://www.roblox.com/
- Decentraland: https://decentraland.org/
- Sandbox: https://www.sandbox.game/
- Animoca Brands: https://www.animocabrands.com/
- Meta Horizon: https://www.meta.com/horizon/

*Reference: 3個月速成 PolyU MSc 自學計劃 — Week 10 AF5640*
