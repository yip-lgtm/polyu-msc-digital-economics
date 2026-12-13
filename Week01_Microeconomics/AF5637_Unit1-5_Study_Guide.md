# Week 1: AF5637 Microeconomics — Unit 1–5 Study Guide 微觀經濟學導讀

## PolyU MSc Weekend Self-Study | Weekend 1 of 12

**Subject:** AF5637 Microeconomics（微觀經濟學）
**Resource:** MIT OCW 14.01SC Principles of Microeconomics
**Goal:** Unit 1–5 完成、Problem Set 準確率 80%+、完成香港案例分析
**使用方法:** 先讀心智模型，再做詳解題，最後用香港案例（港鐵、樓市、咖啡）驗證直覺。

> 本指南保留原文骨幹：供需、彈性、消費者／生產者剩餘、政府干預、均衡與消費者理論入門；
> 並修正原文兩個常見簡化：一、需求曲線向下不是定律，吉芬財（Giffen good）與炫耀性消費是例外；
> 二、稅負歸宿（tax incidence）由相對彈性決定，與法定納稅人是買方還是賣方無關。

---

## 1. 關鍵概念雙語表 Bilingual Key Concepts

| English | 中文 | 一句定義 |
|---|---|---|
| Demand curve | 需求曲線 | 其他條件不變下，價格與需求量之關係 |
| Supply curve | 供給曲線 | 其他條件不變下，價格與供給量之關係 |
| Equilibrium | 均衡 | 需求量等於供給量、無內生改變壓力之狀態 |
| Ceteris paribus | 其他條件不變 | 只讓一個變量變動的分析約定 |
| Price elasticity of demand (PED) | 需求價格彈性 | 需求量百分比變化除以價格百分比變化 |
| Income elasticity | 收入彈性 | 需求量對收入變化的敏感度 |
| Cross-price elasticity | 交叉價格彈性 | 一種財貨需求對另一種財貨價格的敏感度 |
| Consumer surplus (CS) | 消費者剩餘 | 願付價格高於實際支付的總和 |
| Producer surplus (PS) | 生產者剩餘 | 實際收取高於最低願供價格的總和 |
| Deadweight loss (DWL) | 無謂損失 | 交易量偏離有效率水準造成的總剩餘損失 |
| Tax incidence | 稅負歸宿 | 稅的經濟負擔實際落在誰身上 |
| Price ceiling | 價格上限 | 法定最高價，低於均衡價時造成短缺 |
| Price floor | 價格下限 | 法定最低價，高於均衡價時造成過剩 |
| Utility | 效用 | 消費者從消費組合得到的滿足程度 |
| Budget constraint | 預算約束 | 收入與價格限定可負擔的消費組合 |
| Indifference curve | 無異曲線 | 效用相同的消費組合軌跡 |
| Marginal rate of substitution | 邊際替代率 | 消費者願以一種財貨換另一種的比率 |
| Opportunity cost | 機會成本 | 選擇某方案而放棄的最佳替代方案價值 |
| Comparative statics | 比較靜態 | 比較外生變量改變前後的均衡 |
| Welfare economics | 福利經濟學 | 以總剩餘等準則評價市場結果的分支 |

---

## 2. 五個核心心智模型 Five Core Mental Models

### 心智模型 1：邊際思維 Marginal Thinking

決策不是「全部或全無」，而是比較下一單位的邊際收益與邊際成本。
港鐵加價 $1 的問題不是「市民是否需要港鐵」，而是「邊際乘客會否改乘巴士」。
Alfred Marshall（1890）《經濟學原理》把邊際分析系統化，奠定局部均衡框架。

### 心智模型 2：均衡是交點，也是預測機器 Equilibrium as Prediction

供需交點不是道德判斷，而是預測：外生衝擊移動哪條曲線、朝哪方向、幅度多大。
先分清「沿曲線移動（movement along）」與「曲線移動（shift）」，是所有題目的第一步。
Léon Walras（1874）提出一般均衡構想；Marshall 的局部均衡則逐個市場分析。

### 心智模型 3：彈性是「逃走的能力」 Elasticity as Escape Ability

彈性高 = 有替代品、時間長、佔預算大，消費者容易逃走，賣方加價反而減收入。
彈性低 = 被綁住，稅負與加價主要由該方承擔。彈性因此同時決定收入、稅負與福利損失。

### 心智模型 4：剩餘是面積，效率是面積最大化 Surplus as Area

CS 是需求曲線下、價格上的面積；PS 是價格下、供給曲線上的面積。
任何政策都可翻譯成：哪塊面積轉移（transfer）、哪塊面積消失（DWL）。
轉移是分配問題，消失是效率問題，兩者不可混為一談。

### 心智模型 5：約束下最優化 Constrained Optimisation

消費者在預算約束下最大化效用，廠商在成本約束下最大化利潤。
最優條件幾乎永遠是「邊際收益 = 邊際成本」或「邊際替代率 = 價格比」。
John Hicks（1939）《價值與資本》把序數效用與無異曲線分析推向成熟。

```mermaid
flowchart TD
    A["外生衝擊 Exogenous shock"] --> B{"影響需求還是供給?"}
    B -->|需求| C["需求曲線移動 Shift D"]
    B -->|供給| D["供給曲線移動 Shift S"]
    C --> E["新均衡 New equilibrium P star Q star"]
    D --> E
    E --> F["比較靜態 Comparative statics"]
    F --> G["福利分析 CS PS DWL"]
```

```mermaid
mindmap
  root((Microeconomics 微觀))
    Demand 需求
      Elasticity 彈性
      Surplus 剩餘
    Supply 供給
      Cost 成本
      Tax 稅
    Government 政府
      Ceiling 上限
      Floor 下限
    Consumer 消費者
      Utility 效用
      Budget 預算
```

---

## 3. Unit 1 供需 Supply and Demand

需求函數寫成 $Q_d = D(P, Y, P_s, P_c, T, N, E)$：價格、收入、替代品價、互補品價、偏好、人口、預期。
供給函數寫成 $Q_s = S(P, w, r, Tech, Tax, E)$：價格、工資、資本成本、技術、稅、預期。
只有自身價格變化造成沿曲線移動；其餘任何變量變化都令整條曲線移動。

線性例子：需求 $Q_d = a - bP$，供給 $Q_s = c + dP$，均衡解如下。

$$
a - bP^* = c + dP^* \quad\Longrightarrow\quad P^* = \frac{a-c}{b+d}, \qquad Q^* = \frac{ad+bc}{b+d}
$$

香港例子：新界北都會區公布後，市場預期未來供應增加，現時買家需求可能左移；
但同一消息令發展商預期地價上升、收購土地，土地供給行為又不同——同一事件可同時移動兩條曲線，
淨效果要看幅度，不能只憑方向下結論。

```mermaid
sequenceDiagram
    participant Shock as 衝擊 Shock
    participant Market as 市場 Market
    participant Price as 價格 Price
    Shock->>Market: 收入上升 Income rises
    Market->>Market: 需求右移 Demand shifts right
    Market->>Price: 短缺推高價格 Shortage bids price up
    Price->>Market: 沿供給曲線增量 Quantity supplied rises
    Market-->>Shock: 新均衡 New equilibrium
```

## 4. Unit 2 彈性 Elasticity

$$
\varepsilon_d = \frac{\%\Delta Q_d}{\%\Delta P} = \frac{dQ_d}{dP}\cdot\frac{P}{Q_d} < 0
$$

取絕對值判讀：$|\varepsilon_d|>1$ 富彈性、$=1$ 單位彈性、$<1$ 缺乏彈性。
總收入 $TR = P \times Q$ 與彈性的關係：

$$
\frac{dTR}{dP} = Q\left(1 + \varepsilon_d\right)
$$

所以缺乏彈性時加價增收入，富彈性時加價減收入，單位彈性時收入極大。
注意彈性沿直線需求曲線逐點不同：中點以上富彈性、中點以下缺乏彈性，
「這條需求曲線是彈性的」是不完整的說法，必須指明在哪一點。

收入彈性 $\varepsilon_Y>0$ 為正常財、$<0$ 為劣等財、$>1$ 為奢侈品。
交叉彈性 $>0$ 為替代品（港鐵與巴士）、$<0$ 為互補品（咖啡與奶）。
供給彈性短期通常小（產能固定）、長期大（可建廠、入行），樓市是極端例子：
香港短期土地供給幾乎垂直，需求衝擊幾乎全數反映在價格。

```mermaid
pie title 彈性決定因素 Elasticity determinants
    "替代品多寡 Substitutes" : 40
    "時間長短 Time horizon" : 25
    "預算佔比 Budget share" : 20
    "必需程度 Necessity" : 15
```

## 5. Unit 3 消費者與生產者剩餘 Surplus and Efficiency

$$
CS = \int_0^{Q^*} \left[D^{-1}(q) - P^*\right] dq, \qquad PS = \int_0^{Q^*} \left[P^* - S^{-1}(q)\right] dq
$$

自由市場均衡在「無外部性、完全競爭、資訊對稱」下最大化 $CS+PS$，
這是福利經濟學第一定理的局部版本。條件不成立時，結論不成立——
這正是後續單元（外部性、壟斷、資訊不對稱）存在的理由。

Arthur Pigou（1920）《福利經濟學》提出以稅／補貼矯正外部性；
Ronald Coase（1960）〈社會成本問題〉反駁：若產權清晰且交易成本低，
私人談判可自行達至有效率結果，稅未必需要。兩者分歧見第 8 節。

港鐵案例：票價上調、需求缺乏彈性（通勤無替代），CS 大幅轉移至 PS（港鐵收入），
DWL 相對小；樓市案例：供給受限令 PS 暴升，但那主要是稀缺租金的轉移，
不代表社會創造了同等新價值。

```mermaid
stateDiagram-v2
    [*] --> Equilibrium
    Equilibrium --> Taxed: 徵稅 Tax imposed
    Taxed --> DWL: 交易量下降 Quantity falls
    Equilibrium --> Ceiling: 價格上限 Price ceiling
    Ceiling --> Shortage: 短缺 Shortage
    Equilibrium --> Floor: 價格下限 Price floor
    Floor --> Surplus: 過剩 Surplus
    DWL --> [*]
    Shortage --> [*]
    Surplus --> [*]
```

## 6. Unit 4 政府干預 Government Intervention

從量稅 $t$ 令買方付價 $P_b$ 與賣方收價 $P_s$ 之間出現楔子：

$$
P_b - P_s = t, \qquad \text{買方承擔比例} = \frac{\varepsilon_s}{\varepsilon_s - \varepsilon_d}
$$

彈性越低的一方承擔越多，與法律規定誰交稅無關。
DWL 近似為 $\frac{1}{2} t \Delta Q$，隨稅率平方上升——稅率加倍，DWL 約變四倍，
這是「小稅小扭曲、大稅大扭曲」的數學根源。

價格上限（租管）低於均衡價：短缺、排隊、質素下降、黑市、錯配（大單位被小家庭佔用）。
價格下限（最低工資）高於均衡價：供給過剩；但勞動市場若有買方壟斷（monopsony），
最低工資反而可能同時增加就業與工資——教科書結論依賴市場結構假設。

```mermaid
classDiagram
    class Policy {
        +String name
        +Float wedge
        +computeDWL()
    }
    class Tax {
        +Float rate
        +incidence()
    }
    class PriceCeiling {
        +Float maxPrice
        +shortage()
    }
    class PriceFloor {
        +Float minPrice
        +surplus()
    }
    Policy <|-- Tax
    Policy <|-- PriceCeiling
    Policy <|-- PriceFloor
```

## 7. Unit 5 均衡穩定性與消費者理論入門

均衡存在不等於穩定：蛛網模型（cobweb）中若供給反應滯後且彈性大於需求，
價格會發散震盪。農產品、航運運力、晶片產能都是現實例子。

消費者問題的標準寫法：

$$
\max_{x,y}\ U(x,y) \quad \text{s.t.} \quad P_x x + P_y y \le Y
\qquad\Longrightarrow\qquad MRS_{xy} = \frac{MU_x}{MU_y} = \frac{P_x}{P_y}
$$

Eugen Slutsky（1915）把價格效應分解為替代效應與收入效應：
替代效應永遠與價格反向，收入效應方向取決於正常／劣等財；
吉芬財需要劣等且收入效應壓過替代效應，現實中極罕見但理論上重要，
因為它證明需求定律需要額外條件、不是邏輯必然。

Paul Samuelson（1947）《經濟分析基礎》把比較靜態與最優化方法系統化，
是現代微觀「寫模型、求一階條件、做比較靜態」範式的源頭。

```mermaid
gantt
    title Week 1 學習排程 Study schedule
    dateFormat  YYYY-MM-DD
    section Units
    Unit1 供需 SupplyDemand :a1, 2026-05-09, 1d
    Unit2 彈性 Elasticity :a2, after a1, 1d
    Unit3 剩餘 Surplus :a3, after a2, 1d
    Unit4 干預 Intervention :a4, after a3, 1d
    Unit5 消費者 Consumer :a5, after a4, 1d
```

---

## 8. 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：市場均衡是否等於社會最優？

- **效率派最強論點：** 在完全競爭、無外部性、資訊對稱下，價格傳遞稀缺訊號，
  均衡最大化總剩餘；任何干預只會製造 DWL。Friedrich Hayek（1945）強調價格是
  分散知識的匯總機制，中央規劃者不可能掌握同等資訊。
- **市場失靈派最強論點：** 現實市場充滿外部性、公共財、壟斷與資訊不對稱，
  定理的前提幾乎從不成立；Pigou（1920）式矯正稅與監管因此有正當性。
- **判準：** 先診斷失靈來源與大小，再比較干預成本與失靈成本，而非原則性站隊。

### 分歧 2：分配公平應否用價格管制達成？

- **管制派最強論點：** 租管、糧食價格上限即時保護弱勢，政治上可見、行政上簡單；
  在供給短期完全無彈性時，管制主要轉移租金、DWL 很小。
- **反管制派最強論點：** 管制扭曲訊號，長期令供給萎縮、質素下降、錯配與黑市；
  直接現金轉移（lump-sum transfer）在同等財政成本下福利更高。
- **判準：** 區分短期租金轉移與長期供給反應；香港租管歷史正顯示長期效應主導。

### 分歧 3：消費者是否理性最大化效用？

- **理性派最強論點：** 顯示性偏好（Samuelson, 1938）只需選擇一致性，
  不需假設消費者真的計算效用；模型預測力在市場層面仍然良好。
- **行為派最強論點：** Daniel Kahneman 與 Amos Tversky（1979）前景理論顯示
  損失趨避、參考點依賴系統性違反理性公理，影響儲蓄、保險與定價設計。
- **判準：** 市場聚合預測可用理性模型；產品設計與政策助推（nudge）須計入行為偏差。

```mermaid
timeline
    title 微觀思想史 Micro milestones
    1874 : Walras 一般均衡
    1890 : Marshall 局部均衡
    1915 : Slutsky 分解
    1920 : Pigou 外部性
    1939 : Hicks 價值與資本
    1960 : Coase 社會成本
    1979 : Kahneman Tversky 前景理論
```

---

## 9. 十條深度理解問題 Ten Deep Questions

1. 為什麼「價格上升令需求下降」與「需求上升令價格上升」不矛盾？
2. 直線需求曲線上彈性逐點不同，對定價策略有何含義？
3. 為何稅負歸宿與法定納稅人無關？用彈性公式證明。
4. DWL 為何隨稅率平方上升？這對「寬稅基、低稅率」有何啟示？
5. 港鐵加價的 CS 損失中，多少是轉移、多少是 DWL？如何估算？
6. 樓價高企主要是 PS 轉移還是 DWL？土地供給彈性扮演什麼角色？
7. 價格上限在供給完全無彈性時是否有效率？長期呢？
8. 最低工資在完全競爭與買方壟斷市場的結論為何相反？
9. Slutsky 分解如何解釋吉芬財的理論可能性與現實罕見？
10. 無異曲線最優條件 $MRS = P_x/P_y$ 的經濟直覺是什麼？角點解何時出現？

---

## 10. Deep Dive 深入探討

### Deep Dive 1：彈性的弧彈性與點彈性陷阱

兩點之間用中點法（arc elasticity）避免起點依賴；微積分點彈性用於局部分析。
考試常見陷阱：給出加價前後價格與數量，卻用起點做分母，兩個方向算出不同彈性。
中點法公式 $\varepsilon = \frac{\Delta Q/\bar Q}{\Delta P/\bar P}$ 對稱且唯一。

### Deep Dive 2：香港樓市的供給彈性與租金歸宿

香港住宅土地由政府批租、規劃程序長，短期供給彈性接近零。
需求衝擊（低息、資金流入）幾乎全數資本化為樓價，PS（發展商與業主）暴升，
租客與首置買家的 CS 被轉移走。增加土地供應是提高供給彈性的唯一根本方法；
需求管理措施（印花稅）只能改變歸宿分配，不能創造單位。

### Deep Dive 3：港鐵票價機制與可加可減公式

港鐵票價調整機制與通脹、工資指數及生產力因素掛鈎，本質是把價格上限公式化。
通勤需求缺乏彈性令加價收入效應強，但政治約束與替代交通（巴士、步行）構成長期彈性。
分析時要分開「短期被綁住」與「長期搬家／轉工」的彈性差異。

### Deep Dive 4：外部性、Pigou 稅與 Coase 談判的邊界

碳排放是負外部性：私人邊際成本低於社會邊際成本，市場產量過高。
Pigou 稅等於邊際外部損害時可達最優；但損害估算誤差大、稅率政治化。
Coase 方案需要產權清晰與低交易成本，面對數百萬排放者時談判不可行——
兩種工具的適用邊界由交易成本與人數決定，不是由意識形態決定。

### Deep Dive 5：資訊不對稱與逆向選擇

George Akerlof（1970）〈檸檬市場〉顯示：賣方知質素、買方不知時，
好貨被逐出市場，均衡交易量低於有效率水準，甚至市場崩潰。
二手車、保險、信貸皆然。解法包括訊號傳遞（保養、學歷）、篩選與強制披露——
這解釋了為何「自由市場」仍需要披露法規作為基礎設施。

---

## 11. 十條編號詳解 Worked Solutions

### 詳解 1：需求量變動 vs 需求變動

價格變動造成沿曲線移動（change in quantity demanded）；
收入、偏好等變動造成整條曲線移動（change in demand）。
「價格升、需求跌」是前者；「收入升、需求升、價格被推高」是後者，
因果方向不同，故不矛盾。畫圖時先標明哪條曲線動，是避免錯誤的第一步。

### 詳解 2：直線需求的彈性與定價

$Q = a - bP$ 的點彈性 $\varepsilon = -bP/(a-bP)$，價格越高彈性絕對值越大。
壟斷者永遠在富彈性區定價（邊際收入為正）；在缺乏彈性區加價同時增收入減成本，
不可能最優。零售促銷的邏輯：把價格降到單位彈性附近令收入最大，
再比較邊際成本決定是否值得。

### 詳解 3：稅負歸宿證明

楔子 $P_b - P_s = t$，均衡要求 $D(P_b) = S(P_s)$。對 $t$ 微分並用彈性定義，
得買方承擔比例 $\varepsilon_s/(\varepsilon_s-\varepsilon_d)$，只含彈性、不含法定納稅人。
直覺：逃不掉的一方付錢。香煙稅由吸煙者承擔、奢侈品稅多由生產者吸收，皆同理。

### 詳解 4：DWL 的平方律

$\Delta Q$ 與 $t$ 成正比，$DWL = \frac12 t \Delta Q$ 故與 $t^2$ 成正比。
推論：同一稅收目標下，寬稅基低稅率的總 DWL 低於窄稅基高稅率；
這是香港低稅率寬稅基（利得稅、薪俸稅）設計的效率理據之一，
但須與累進公平目標權衡。

### 詳解 5：港鐵加價的福利分解

設加價 $\Delta P$、乘客量由 $Q_0$ 跌至 $Q_1$。CS 損失約為
$\Delta P \cdot Q_1 + \frac12 \Delta P (Q_0-Q_1)$：前項是轉移給港鐵的矩形，
後項是 DWL 三角形。需求越缺乏彈性，$Q_0-Q_1$ 越小，DWL 佔比越低，
爭議主要是分配（誰付錢）而非效率。

### 詳解 6：樓價的轉移與損失

供給垂直時，需求右移令價格上升、數量不變，CS 損失全數轉為 PS，無 DWL 三角形。
真正的效率損失來自供給本身被限制在低於邊際成本等於願付價格的水準：
未建成的單位、擠迫居住、長通勤，才是 DWL。政策焦點應是放寬供給約束，
而非只壓價格訊號。

### 詳解 7：價格上限的短長期

短期供給無彈性（存量固定），上限主要轉移租金、短缺有限；
長期供給可退出（不維修、不新建、轉用途），短缺擴大、質素下降、錯配加劇。
結論：上限可作緊急短期工具，必須配夕陽條款與供給措施，否則長期代價主導。

### 詳解 8：最低工資與市場結構

完全競爭：工資下限高於均衡令勞動需求減少、供給增加，出現失業缺口。
買方壟斷：僱主壓低工資與僱用量以壓低邊際勞動成本；適度下限可同時推高工資與就業，
直至競爭水準。實證分歧多源於各地市場結構不同，而非理論誰對誰錯。

### 詳解 9：Slutsky 分解與吉芬財

$$
\frac{\partial x}{\partial P_x} = \underbrace{\frac{\partial h_x}{\partial P_x}}_{<0\ \text{替代效應}} - \underbrace{x\frac{\partial x}{\partial Y}}_{\text{收入效應}}
$$

正常財收入效應同向加強；劣等財收入效應反向。吉芬財需劣等且佔預算大、
替代品少，令收入效應壓過替代效應。主糧在貧困地區曾有接近案例，
但現代超市環境下幾乎不存在——理論價值在於劃清需求定律的適用條件。

### 詳解 10：MRS 等於價格比的直覺

$MRS$ 是消費者主觀交換率，$P_x/P_y$ 是市場交換率。兩者不等時，
消費者可透過市場交易以低於主觀價值的成本換取更高滿足，必會調整；
相等時無套利空間，達最優。角點解出現在偏好極端或價格比超出 MRS 範圍時，
如完全不買某財貨，此時不等式代替等式。

---

## 12. 香港迷你項目與完成清單 HK Mini Project

1. **港鐵票價分析：** 用彈性估算加價的收入與 CS 轉移，寫明彈性假設來源。
2. **樓價與供給：** 畫垂直供給曲線，分解轉移與 DWL，討論土地供應政策。
3. **咖啡與收入：** 收入上升令正常財需求右移，比較 Starbucks 與茶餐廳的收入彈性差異。

- [ ] Unit 1–5 手寫筆記完成
- [ ] Problem Set 1 準確率 80%+
- [ ] 三個香港案例圖表與 200 字分析
- [ ] 能默寫彈性、稅負歸宿、Slutsky 三條公式並解釋直覺

## 參考文獻 References

- Marshall, A. (1890). *Principles of Economics*.
- Walras, L. (1874). *Éléments d'économie politique pure*.
- Slutsky, E. (1915). On the theory of the budget of the consumer.
- Pigou, A. C. (1920). *The Economics of Welfare*.
- Hicks, J. R. (1939). *Value and Capital*.
- Hayek, F. A. (1945). The use of knowledge in society. *American Economic Review*.
- Samuelson, P. A. (1947). *Foundations of Economic Analysis*.
- Coase, R. H. (1960). The problem of social cost. *Journal of Law and Economics*.
- Akerlof, G. A. (1970). The market for lemons. *Quarterly Journal of Economics*.
- Kahneman, D., & Tversky, A. (1979). Prospect theory. *Econometrica*.
- MIT OCW 14.01SC: https://ocw.mit.edu/courses/14-01sc-principles-of-microeconomics-fall-2011/
