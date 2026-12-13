# Week 2: AF5637 Microeconomics — Game Theory 博弈論

## PolyU MSc Weekend Self-Study | Weekend 2 of 12

**Subject:** AF5637 Microeconomics (Game Theory)
**Resource:** MIT OCW 14.01SC Unit 5
**Goal:** 博弈論核心完成、Problem Set 5 準確率 80%+、香港寡頭案例分析

> 修正原文兩處簡化：一、香港地產商「高價均衡」不能直接等同納殊均衡，
> 樓價高企更源於土地供給受限與產品差異化，而非單純合謀式定價；
> 二、銀行減息競爭不是教科書囚徒困境的直接套用，存貸息差、風險與監管約束
> 令收益結構遠比 2×2 矩陣複雜。本指南保留三個香港案例，但給出正確機制。

---

## 1. 關鍵概念雙語表 Bilingual Key Concepts

| English | 中文 | 一句定義 |
|---|---|---|
| Game theory | 博弈論 | 研究策略互動的數學框架 |
| Player | 玩家／參與者 | 作決策的主體 |
| Strategy | 策略 | 玩家在所有可能情況下行動的完整計劃 |
| Payoff | 收益 | 策略組合下玩家得到的效用或利潤 |
| Payoff matrix | 收益矩陣 | 表格列出各策略組合的收益 |
| Dominant strategy | 優勢策略 | 無論對手如何行動都是最佳的策略 |
| Dominated strategy | 劣勢策略 | 永遠不比另一策略好的策略 |
| Nash equilibrium | 納殊均衡 | 每人都在對手策略下作最佳反應 |
| Best response | 最佳反應 | 給定對手策略下收益最高的策略 |
| Prisoner's dilemma | 囚徒困境 | 個人理性導致集體次優的經典博弈 |
| Mixed strategy | 混合策略 | 以機率分佈隨機選擇純策略 |
| Pure strategy | 純策略 | 確定性地選擇一個行動 |
| Repeated game | 重複博弈 | 同一博弈重複進行，未來可懲罰背叛 |
| Tit-for-tat | 以牙還牙 | 對手合作則合作、背叛則報復的策略 |
| Subgame perfect equilibrium | 子博弈完美均衡 | 每個子博弈中都是納殊均衡 |
| Backward induction | 逆向歸納 | 由最後一步倒推最優行動 |
| Credible threat | 可信威脅 | 執行威脅符合威脅者自身利益 |
| Oligopoly | 寡頭壟斷 | 少數大廠商互相依存的市場 |
| Cournot competition | 古諾競爭 | 同時選擇產量的數量競爭 |
| Bertrand competition | 伯特蘭競爭 | 同時選擇價格的價格競爭 |
| Stackelberg competition | 斯塔克爾伯格競爭 | 領導者先行、跟隨者後應的序貫競爭 |
| Focal point | 焦點 | 無溝通下玩家自然協調到的選項 |
| Signalling | 訊號傳遞 | 有資訊一方以行動揭示類型 |
| Screening | 篩選 | 無資訊一方設計合約令對方自選 |

---

## 2. 五個核心心智模型 Five Core Mental Models

### 心智模型 1：你的最優取決於對手 Interdependence

壟斷者只需看需求曲線；寡頭必須猜對手反應。博弈論的全部困難在於
「我預測你預測我……」的無限迴歸，均衡概念是截斷迴歸的方法。

### 心智模型 2：均衡是互相最佳反應 Mutual Best Response

John Nash（1950）證明有限博弈必有（混合策略）均衡。
均衡不是「最好結果」，只是「無人想單方面偏離」的穩定點——可以很差（囚徒困境）。

### 心智模型 3：承諾改變博弈 Commitment Changes the Game

先行、可信威脅、產能投資都是把未來行動綁死，令對手被迫調整。
Thomas Schelling（1960）《衝突的策略》指出：限制自己選擇權有時反而增強談判力。

### 心智模型 4：重複令合作可能 Repetition Enables Cooperation

一次博弈中背叛是優勢策略；無限重複且重視未來時，懲罰威脅可支撐合作。
Robert Axelrod（1984）電腦錦標賽顯示以牙還牙的簡單策略表現出色。

### 心智模型 5：資訊結構決定結果 Information Structure

誰知道什麼、何時知道，改變均衡集合。John Harsanyi（1967–68）把不完全資訊
轉化為「自然先抽類型」的貝葉斯博弈；Reinhard Selten（1965）以子博弈完美
剔除不可信威脅支撐的均衡。

```mermaid
flowchart TD
    A["辨識玩家與策略 Players and strategies"] --> B["寫收益矩陣 Payoff matrix"]
    B --> C["刪劣勢策略 Eliminate dominated"]
    C --> D["找最佳反應 Best responses"]
    D --> E{"有純策略納殊?"}
    E -->|有 Yes| F["納殊均衡 Nash equilibrium"]
    E -->|無 No| G["混合策略 Mixed strategy"]
    G --> F
```

```mermaid
mindmap
  root((Game Theory 博弈論))
    Simultaneous 同時
      Nash 納殊
      Cournot 古諾
      Bertrand 伯特蘭
    Sequential 序貫
      Stackelberg 領導者
      Backward induction 逆向歸納
    Repeated 重複
      Tit-for-tat 以牙還牙
      Folk theorem 民間定理
    Information 資訊
      Signalling 訊號
      Screening 篩選
```

---

## 3. 囚徒困境與優勢策略 Prisoner's Dilemma

標準收益（以年期／利潤計，數字越大越好）：

|  | 對手合作 Cooperate | 對手背叛 Defect |
|---|---|---|
| **我合作** | (3, 3) | (0, 5) |
| **我背叛** | (5, 0) | (1, 1) |

無論對手如何，背叛收益更高（5>3、1>0），背叛是嚴格優勢策略；
唯一納殊均衡是（背叛，背叛）=(1,1)，帕累托劣於（合作，合作）=(3,3)。
個人理性與集體理性的衝突，是卡特爾瓦解、軍備競賽、價格戰的共同結構。

John von Neumann 與 Oskar Morgenstern（1944）《博弈論與經濟行為》
奠定學科；Nash（1950）把均衡推廣至非零和博弈。

```mermaid
stateDiagram-v2
    [*] --> Cooperate
    Cooperate --> Defect: 對手背叛 Temptation
    Defect --> Punish: 報復 Punishment
    Punish --> Cooperate: 對手悔改 Forgiveness
    Cooperate --> Cooperate: 雙方合作 Mutual cooperation
```

## 4. 寡頭模型 Oligopoly Models

### 4.1 Cournot 數量競爭（1838）

兩廠同質產品、邊際成本 $c$、需求 $P = a - b(q_1+q_2)$。廠商 1 利潤：

$$
\pi_1 = \left[a - b(q_1+q_2) - c\right] q_1
\quad\Longrightarrow\quad
q_1 = \frac{a-c}{2b} - \frac{q_2}{2}
$$

反應函數斜率 $-1/2$：對手增產，我減產一半。對稱均衡每廠 $q^*=(a-c)/(3b)$，
總產量介乎壟斷與完全競爭之間。推廣至 $n$ 廠，價格成本邊際隨 $n$ 下降，
$n\to\infty$ 時趨向完全競爭——市場結構連續譜的數學表達。

### 4.2 Bertrand 價格競爭（1883）

同質產品、邊際成本相同時，削價至邊際成本是唯一納殊均衡（伯特蘭悖論）：
即使只有兩廠，結果如完全競爭。現實中產品差異化、產能約束、搜尋成本
令價格高於邊際成本——香港電訊月費戰從不跌至成本，正因網絡覆蓋與品牌差異化。

### 4.3 Stackelberg 序貫競爭（1934）

領導者先定產量，跟隨者在反應函數上應對。領導者利用承諾優勢增產，
總產量高於 Cournot、價格更低，先行者利潤更高。用逆向歸納求解：
先解跟隨者反應，再代入領導者利潤最大化。

$$
\max_{q_L}\ \left[a - b\left(q_L + \frac{a-c-bq_L}{2b}\right) - c\right] q_L
\quad\Longrightarrow\quad q_L^* = \frac{a-c}{2b},\ q_F^* = \frac{a-c}{4b}
$$

```mermaid
sequenceDiagram
    participant L as 領導者 Leader
    participant F as 跟隨者 Follower
    participant M as 市場 Market
    L->>M: 先定產量 Commit quantity
    F->>M: 觀察後反應 Best response
    M-->>L: 較高利潤 First mover profit
    M-->>F: 較低利潤 Follower profit
```

## 5. 混合策略與無純策略均衡

猜硬幣（matching pennies）無純策略納殊：每人隨機化令對手無差異。
混合均衡條件是「令對手在兩個純策略間無差異」的機率，而非令自己收益最大——
初學者最常犯的錯誤。足球射十二碼、稅務抽查、保安巡邏都是現實隨機化。

設對手以機率 $p$ 選左，我選左收益 $3p+0(1-p)$、選右收益 $0p+2(1-p)$，
無差異條件給出均衡機率：

$$
3p = 2(1-p) \quad\Longrightarrow\quad p^* = \frac{2}{5}
$$

```mermaid
pie title 混合策略機率 Mixed strategy
    "選左 Left" : 40
    "選右 Right" : 60
```

## 6. 重複博弈與合作條件

無限重複囚徒困境、貼現因子 $\delta$、冷酷觸發策略（grim trigger）：
合作收益流 $3/(1-\delta)$，背叛一次得 5、其後每期 1，即 $5+\delta/(1-\delta)$。

$$
\frac{3}{1-\delta} \ge 5 + \frac{\delta}{1-\delta}
\quad\Longrightarrow\quad \delta \ge \frac{1}{2}
$$

只要夠重視未來（$\delta$ 夠大），合作可支撐。民間定理（folk theorem）進一步說：
$\delta$ 夠接近 1 時，幾乎任何高於懲罰水準的收益都可成為均衡——
解釋力強但預測力弱，是重複博弈理論的根本張力。

有限重複且期數已知時，逆向歸納令合作由最後一期向前瓦解；
現實中不確定終點、聲譽與多市場接觸令合作在有限關係中仍可維持。

```mermaid
gantt
    title 合作建立過程 Cooperation building
    dateFormat  YYYY-MM-DD
    section Phases
    試探合作 Probe :a1, 2026-05-10, 7d
    建立聲譽 Reputation :a2, after a1, 14d
    穩定合作 Stable :a3, after a2, 30d
    懲罰背叛 Punishment :a4, after a3, 7d
```

---

## 7. 香港寡頭案例 Hong Kong Oligopoly Cases

### 案例 1：地產商（長實、新地、恒地等）

正確機制：土地供應由政府控制且稀缺，發展商持有土地儲備，
推盤節奏是數量（Cournot 式）而非純價格競爭；樓盤地段、質素差異化令伯特蘭式削價不成立。
「跟價」現象可由共同成本衝擊（地價、建築費、利率）與差異化定價解釋，
無需假設合謀。競爭事務委員會執法下，明示合謀違法且風險高。

### 案例 2：銀行（匯豐、恒生、中銀香港）

最優惠利率（P）跟隨美國利率與資金成本，減息／加息多為共同衝擊反應。
真正的策略競爭在按揭回贈、存款利率與服務差異化；囚徒困境結構出現在
「大家都提高回贈搶客、息差齊齊收窄」的局部競爭，而非利率本身。
監管（金管局流動性與資本要求）改變收益矩陣，限制背叛幅度。

### 案例 3：電訊商（中國移動香港、3 香港、SmarTone、香港電訊）

5G 月費戰是重複博弈：減價搶客是背叛、對手跟減是報復，
最終價格回到差異化均衡（覆蓋、速度、品牌）。轉台成本與合約期令顧客鎖定，
降低背叛收益；號碼可攜（MNP）則降低鎖定、加劇競爭——
制度設計直接改變 $\delta$ 與背叛誘因。

```mermaid
classDiagram
    class Oligopolist {
        +Float marginalCost
        +bestResponse()
        +commit()
    }
    class Developer {
        +Float landBank
        +launchPace()
    }
    class Bank {
        +Float primeRate
        +mortgageRebate()
    }
    class Telecom {
        +Float monthlyFee
        +coverage()
    }
    Oligopolist <|-- Developer
    Oligopolist <|-- Bank
    Oligopolist <|-- Telecom
```

---

## 8. 三個根本分歧 Three Fundamental Disagreements

### 分歧 1：納殊均衡是否好的預測工具？

- **支持派最強論點：** 均衡是信念一致性的最低要求；實驗與實地證據（拍賣、定價）
  在高利害、重複學習環境下接近納殊預測。Nash（1950）的存在性保證框架普遍適用。
- **批評派最強論點：** 多重均衡時理論不作選擇；有限理性與行為偏差令真實行為
  系統性偏離（最後通牒博弈的公平拒絕）。均衡精煉（Selten, 1965）是修補而非解決。
- **判準：** 高利害、規則清晰、玩家老練時信納殊；一次性、公平感強的情境要加行為模型。

### 分歧 2：合謀應否被容忍以穩定市場？

- **容忍派最強論點：** 寡頭默契定價避免毀滅性價格戰、保障投資與服務質素；
  航空、電訊等高固定成本行業，邊際成本定價無法回收投資。
- **反對派最強論點：** 合謀把剩餘由消費者轉移至廠商並製造 DWL；
  競爭法（香港《競爭條例》2015 年全面生效）禁止合謀定價正是此理。
- **判準：** 區分效率型協調（標準制定、聯營網絡）與價格合謀，前者可豁免、後者應禁止。

### 分歧 3：合作源於理性計算還是社會規範？

- **理性派最強論點：** 重複博弈與聲譽機制足以解釋合作，無需假設利他；
  Axelrod（1984）的以牙還牙在純自利玩家中勝出。
- **規範派最強論點：** 實驗中一次性匿名博弈仍有大量合作，
  公平與互惠偏好（Fehr 與 Schmidt, 1999 的不公平趨避模型）有獨立解釋力。
- **判準：** 長期商業關係用理性模型；平台設計與公共政策要同時設計規範與懲罰。

```mermaid
timeline
    title 博弈論思想史 Game theory milestones
    1838 : Cournot 數量競爭
    1883 : Bertrand 價格競爭
    1934 : Stackelberg 序貫競爭
    1944 : von Neumann Morgenstern
    1950 : Nash 均衡
    1960 : Schelling 衝突策略
    1984 : Axelrod 合作演化
```

---

## 9. 十條深度理解問題 Ten Deep Questions

1. 為何囚徒困境的納殊均衡帕累托劣於合作？優勢策略推理錯在哪一步？
2. Cournot 與 Bertrand 只差選擇變量，結果為何天差地遠？
3. 伯特蘭悖論在現實中被哪些因素化解？各舉香港例子。
4. Stackelberg 領導者為何增產反而有利？承諾的價值從何而來？
5. 混合策略均衡機率為何由「令對手無差異」決定？
6. 貼現因子 $\delta$ 的現實對應物是什麼？如何提高合作可持續性？
7. 有限重複博弈合作瓦解的逆向歸納論證，現實中為何常不成立？
8. 不可信威脅如何製造假均衡？子博弈完美如何剔除？
9. 地產商跟價是合謀證據嗎？還有哪些競爭性解釋？
10. 號碼可攜、轉台成本如何改變電訊博弈的收益結構？

---

## 10. Deep Dive 深入探討

### Deep Dive 1：反應函數與穩定性

Cournot 反應函數斜率絕對值小於 1，迭代最佳反應收斂至均衡；
斜率大於 1 的博弈（策略互補強）可能多重均衡與路徑依賴，
如技術標準之爭（VHS 對 Betamax）贏家通吃。策略替代與互補的區分
（Bulow、Geanakoplos 與 Klemperer, 1985）決定競爭是緩和還是加劇。

### Deep Dive 2：拍賣設計是應用博弈論

William Vickrey（1961）第二價格拍賣令說真話成為優勢策略；
香港土地拍賣、5G 頻譜拍賣的規則設計直接決定收入與分配效率。
Paul Milgrom 與 Robert Wilson 因拍賣理論獲 2020 年諾貝爾經濟學獎，
證明機制設計（mechanism design）是博弈論最成功的應用分支。

### Deep Dive 3：訊號與篩選——學歷與保險

Michael Spence（1973）訊號模型：學歷即使不提高生產力，
只要高能力者取得成本較低，仍可分離類型。保險市場則用篩選：
高自付額低保費與低自付額高保費的合約菜單令不同風險者自選。
兩者都是不完全資訊下「用成本差異換資訊」的設計。

### Deep Dive 4：平台雙邊市場的博弈

外賣平台、支付網絡有網絡外部性：用戶越多、價值越高，
前期補貼搶用戶是爭奪焦點均衡的投資。補貼戰的囚徒困境結構與
贏家通吃傾斜（tipping）並存，監管難題在於區分效率型補貼與掠奪性定價。

### Deep Dive 5：演化博弈與慣例形成

John Maynard Smith 與 George Price（1973）演化穩定策略（ESS）：
不需理性假設，只需「表現好的策略被模仿」。靠左行駛、貨幣接受、
語言慣例都是 ESS 式均衡——博弈論由此連接生物學與制度經濟學。

---

## 11. 十條編號詳解 Worked Solutions

### 詳解 1：囚徒困境的推理結構

每步推理都正確：對手合作時背叛得 5>3；對手背叛時背叛得 1>0。
問題在於雙方同時推理，結果（1,1）劣於雙方都「不理性」時的（3,3）。
出路不在改推理，而在改博弈：重複、合約、監管、聲譽改變收益矩陣。

### 詳解 2：數量 vs 價格競爭

數量承諾令價格由市場出清，削價誘因受產能限制，邊際加成得以維持；
價格競爭下削一分錢可奪全市場，誘因極強直至邊際成本。
現實廠商先建產能後定價，兩階段模型（Kreps 與 Scheinkman, 1983）
證明結果接近 Cournot——選擇變量的背後是承諾結構。

### 詳解 3：化解伯特蘭悖論的因素

產品差異化（SmarTone 覆蓋形象）、產能約束（頻譜上限）、
搜尋與轉換成本（合約、號碼）、重複互動（默契）。每項因素都削弱
「削價奪全市場」的機制，令價格高於邊際成本的均衡成立。

### 詳解 4：Stackelberg 承諾價值

領導者增產壓低價格，跟隨者最佳反應是減產；領導者以較低價格
換取較大市場份額，總利潤高於同時行動。承諾的價值在於改變對手預期：
若領導者事後可反悔，對手不會相信，優勢消失——可信性是全部關鍵。

### 詳解 5：混合策略的無差異原則

若我隨機化機率令對手某純策略嚴格較好，對手必選該策略，我便可再調整——
均衡要求對手無差異。我自己的收益由對手機率決定，反之亦然；
這是「均衡是信念一致」的最純粹表達。

### 詳解 6：貼現因子的現實對應

$\delta$ 綜合利率、關係存續機率、互動頻率與未來收益大小。
提高合作的方法：增加互動頻率（分期交付）、延長關係（長期合約）、
提高背叛偵測速度（透明定價）、多市場接觸（跨業務報復）。

### 詳解 7：有限重複與逆向歸納的落差

論證假設共同知識的理性與確定終點。現實中終點不確定、
對手類型不確定（可能有合作型玩家）、聲譽跨關係傳播，
令「最後一期背叛」推理失效。Kreps、Milgrom、Roberts 與 Wilson（1982）
聲譽模型形式化了這一點。

### 詳解 8：不可信威脅與子博弈完美

進入博弈中在位者威脅「你入我打價格戰」，但入侵後打價格戰傷害自己，
威脅不可信。Selten（1965）要求每個子博弈都是納殊均衡，
剔除靠不可信威脅支撐的「均衡」，預測入侵會發生——
除非在位者事先投資產能令威脅變可信。

### 詳解 9：跟價是否合謀

平行定價可源於共同成本衝擊、價格領導的焦點協調、差異化產品的策略互補。
競爭法要求「協議或協調行為」證據，單是平行行為不足；
額外因素（資訊交換、市場分割）才是關鍵。經濟學上，先排除共同衝擊解釋。

### 詳解 10：制度改變收益結構

號碼可攜降低轉換成本，提高背叛（減價搶客）收益、削弱鎖定租金；
合約期與手機補貼提高轉換成本，效果相反。政策制定者調節這兩個參數，
等於直接調節競爭強度——制度設計就是博弈設計。

---

## 12. 完成清單 Checklist

- [ ] 手寫收益矩陣、優勢策略、納殊均衡筆記
- [ ] Problem Set 5 準確率 80%+
- [ ] 三個香港寡頭案例各寫收益結構與均衡預測
- [ ] 能推導 Cournot 反應函數與合作條件 $\delta \ge 1/2$

## 參考文獻 References

- Cournot, A. (1838). *Recherches sur les principes mathématiques de la théorie des richesses*.
- Bertrand, J. (1883). Review of Cournot and Walras. *Journal des Savants*.
- Stackelberg, H. von (1934). *Marktform und Gleichgewicht*.
- von Neumann, J., & Morgenstern, O. (1944). *Theory of Games and Economic Behavior*.
- Nash, J. (1950). Equilibrium points in n-person games. *PNAS*.
- Schelling, T. (1960). *The Strategy of Conflict*.
- Vickrey, W. (1961). Counterspeculation, auctions, and competitive sealed tenders. *Journal of Finance*.
- Selten, R. (1965). Spieltheoretische Behandlung eines Oligopolmodells. *Zeitschrift für die gesamte Staatswissenschaft*.
- Harsanyi, J. (1967–68). Games with incomplete information. *Management Science*.
- Spence, M. (1973). Job market signaling. *Quarterly Journal of Economics*.
- Axelrod, R. (1984). *The Evolution of Cooperation*.
- MIT OCW 14.01SC Unit 5: https://ocw.mit.edu/courses/14-01sc-principles-of-microeconomics-fall-2011/pages/unit-5-game-theory/
