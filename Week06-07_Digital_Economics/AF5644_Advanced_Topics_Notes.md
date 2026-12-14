# AF5644 Advanced Topics in Digital Economics — 數字經濟進階專題

> PolyU MSc Digital Economics｜Week 06–07 核心筆記深化版
> 主線：平台如何組織市場、數據如何變成資產、AI 如何改寫競爭、監管如何回應權力、Token 如何重組激勵、數字貿易如何重塑香港定位。

PolyU MSc Digital Economics | Week 06–07 core notes, expanded edition. Main thread: how platforms organize markets, how data becomes an asset, how AI rewrites competition, how regulation responds to power, how tokens reorganize incentives, and how digital trade reshapes Hong Kong's positioning.

## 導讀：六個模組其實是一條因果鏈

傳統產業經濟學先問「廠商生產甚麼、成本多少、價格多少」；數字經濟先問「誰連接誰、誰掌握數據、誰制定規則」。平台降低搜尋與交易成本，網絡效應把規模變成護城河，數據反饋迴路把使用量變成更準確的匹配與預測，AI 再把預測自動化。當這條鏈成熟，競爭焦點便由邊際成本轉向生態控制：入口、身份、支付、評價、演算法排序與數據可攜性。監管、Web3 與數字貿易都是對同一問題的不同回應——權力集中之後，社會要求可問責；技術社群嘗試以協議與 Token 分散治理；城市則爭奪跨境數據與資本的節點位置。香港的課題不是複製矽谷或深圳，而是把普通法、國際金融、內地連接與可信規則組合成差異化節點。

Traditional industrial economics first asks "what do firms produce, how much does it cost, and what is the price"; digital economics first asks "who connects whom, who holds the data, and who sets the rules". Platforms lower search and transaction costs, network effects turn scale into a moat, data feedback loops turn usage into more accurate matching and prediction, and AI then automates prediction. When this chain matures, the focus of competition shifts from marginal cost to ecosystem control: entry points, identity, payments, ratings, algorithmic ranking, and data portability. Regulation, Web3, and digital trade are different responses to the same problem — after power becomes concentrated, society demands accountability; technology communities try to disperse governance through protocols and tokens; and cities compete for a node position in cross-border data and capital. Hong Kong's task is not to copy Silicon Valley or Shenzhen, but to combine the common law, international finance, connection with the Mainland, and credible rules into a differentiated node.

## 關鍵概念中英對照表

| 中文概念 | English | 一句定義 |
|---|---|---|
| 市場組織者 | Market Organizer | 不直接生產全部產品，而制定匹配、定價與治理規則 |
| 管道經濟 | Pipeline Economy | 價值由上游線性流向下游，企業控制資產與渠道 |
| 直接網絡效應 | Direct Network Effects | 同邊用戶增加直接提高既有用戶價值 |
| 間接網絡效應 | Indirect / Cross-side Effects | 一邊用戶增加提高另一邊價值 |
| 雙邊市場 | Two-sided Market | 平台同時服務兩組互相依賴的參與者 |
| 雞蛋問題 | Chicken-and-Egg Problem | 雙方都等對方先加入，平台難以冷啟動 |
| 數據反饋迴路 | Data Feedback Loop | 更多使用產生更多數據，改善產品後吸引更多使用 |
| 多歸屬 | Multi-homing | 用戶同時使用多個競爭平台 |
| 自我優待 | Self-preferencing | 平台在排序、入口或條款上偏袒自家服務 |
| 相當程度市場權勢 | Substantial Market Power | 企業能相當程度獨立於競爭壓力行事 |
| 數據價值化 | Data Monetization | 把數據轉化為收入、成本節省或決策優勢 |
| 目的限制 | Purpose Limitation | 個人資料只可用於收集時所述或直接相關目的 |
| 代幣經濟學 | Tokenomics | 代幣供給、分配、激勵與治理規則的設計 |
| 資產代幣化 | Asset Tokenization | 把資產權益以可編程代幣形式記錄與轉移 |
| 中央銀行數字貨幣 | CBDC / e-HKD | 由中央銀行或金管局研究發行的數字貨幣安排 |
| 數字貿易 | Digital Trade | 以數字方式訂購、交付或促成的跨境貿易 |
| 贏家佔多數 | Winner-takes-most | 網絡與數據優勢令領先者取得不成比例份額 |
| 互操作性 | Interoperability | 不同系統可交換數據並共同運作 |

## 五個核心心智模型

### 心智模型 1：平台是規則制定者，不只是中介
中介撮合交易後便退場，平台卻持續決定誰可見、誰優先、抽成多少、爭議如何裁決、數據歸誰。Rochet 與 Tirole（2003）指出雙邊市場的關鍵是價格結構而非單一價格水平：向哪一邊收費會改變雙方參與量與總交易量。分析任何平台，先畫參與者，再標示補貼邊、收費邊、數據流與規則制定權；若只看佣金率，會漏掉排序權與封號權這類治理權力。

An intermediary exits after matching a transaction, whereas a platform continuously decides who is visible, who gets priority, how much commission is charged, how disputes are adjudicated, and to whom the data belongs. Rochet and Tirole (2003) point out that the key in two-sided markets is the price structure rather than a single price level: which side is charged changes the participation of both sides and the total transaction volume. When analysing any platform, first draw the participants, then mark the subsidised side, the charged side, the data flows, and the rule-making power; looking only at the commission rate will miss governance powers such as ranking power and the power to suspend accounts.

### 心智模型 2：網絡效應有方向、強度與飽和點
「用戶越多越好」過於粗糙。直接效應可能因擁擠、垃圾內容與同質化而轉負；間接效應取決於另一邊質量而非數量，例如外賣平台需要的是目標區域內準時餐廳與騎手，不是全國註冊數。Shapiro 與 Varian（1999）在《Information Rules》強調正反饋與鎖定，但正反饋並非永動機：當邊際新用戶帶來的匹配改善低於治理成本，網絡便進入飽和甚至負效應區。

"The more users, the better" is too crude. Direct effects may turn negative because of congestion, spam content, and homogenisation; indirect effects depend on the quality rather than the quantity of the other side — for example, a food-delivery platform needs punctual restaurants and riders within the target area, not a nationwide registration count. Shapiro and Varian (1999), in *Information Rules*, emphasise positive feedback and lock-in, but positive feedback is not a perpetual-motion machine: when the matching improvement brought by a marginal new user is lower than the governance cost, the network enters saturation or even a negative-effects zone.

### 心智模型 3：數據價值取決於決策改變，而非儲存量
數據本身不是石油，石油燒掉便消失，數據可複製、可組合、會過期，價值高度情境化。一條數據只有在改變定價、推薦、風險審批、維修時機或產品設計時才產生經濟價值。Level 1 是成本與合規，Level 2 是內部決策工具，Level 3 才是可授權、可交易資產；跳級的前提是權利清晰、質量可驗證、用途合法，否則「資產」只是負債。

Data itself is not oil: oil disappears when burned, whereas data can be copied, combined, and expires, and its value is highly contextual. A piece of data generates economic value only when it changes pricing, recommendations, risk approval, maintenance timing, or product design. Level 1 is cost and compliance, Level 2 is an internal decision-making tool, and only Level 3 is a licensable, tradable asset; the prerequisite for skipping levels is clear rights, verifiable quality, and lawful use, otherwise the "asset" is merely a liability.

### 心智模型 4：AI 把預測成本壓低，競爭轉向互補資產
Agrawal、Gans 與 Goldfarb（2018）把 AI 經濟學核心概括為預測成本下降。預測便宜後，判斷、數據權利、分發入口、算力、品牌信任與責任承擔變得更稀缺。企業轉型因此不是買一套模型，而是重設計工作流程：哪個決策自動化、哪個保留人工覆核、錯誤成本由誰承擔、數據如何回流。沒有流程與責任設計，AI 只會更快地放大原有錯誤。

Agrawal, Gans and Goldfarb (2018) summarise the core of the economics of AI as a fall in the cost of prediction. Once prediction becomes cheap, judgement, data rights, distribution entry points, computing power, brand trust, and bearing responsibility become scarcer. Corporate transformation is therefore not buying a model, but redesigning workflows: which decision is automated, which retains human review, who bears the cost of errors, and how data flows back. Without process and responsibility design, AI will only amplify existing errors faster.

### 心智模型 5：監管對象由價格轉向結構與行為
零價格服務也可能損害競爭：平台可透過自我優待、綑綁、拒絕互操作、獨家協議與數據不對稱排除對手。判斷市場權勢要同時看份額、轉換成本、多歸屬程度、數據優勢與生態入口控制。香港《競爭條例》第二行為守則針對濫用相當程度市場權勢；理解它要把「大」與「濫用」分開，大本身不是違法，利用權勢排除競爭才是問題。

Zero-price services may also harm competition: a platform can exclude rivals through self-preferencing, bundling, refusal of interoperability, exclusive agreements, and data asymmetry. Judging market power requires looking simultaneously at market share, switching costs, the degree of multi-homing, data advantages, and control of ecosystem entry points. The Second Conduct Rule under Hong Kong's *Competition Ordinance* targets abuse of substantial market power; understanding it requires separating "being big" from "abuse" — being big is not itself unlawful, whereas using power to exclude competition is the problem.

## 形式模型：先把直覺寫成可檢查的關係

平台對買家與賣家的總價格與價格結構可寫為：

A platform's total price for buyers and sellers and its price structure can be written as:

$$P = p_B + p_S,\qquad \text{structure} = (p_B, p_S)$$

同一總價下，把補貼移向彈性較高或帶來較強跨邊效應的一邊，可能提高總交易量。用戶加入平台的效用可表示為：

Under the same total price, shifting the subsidy towards the side with higher elasticity or stronger cross-side effects may raise total transaction volume. The utility a user obtains from joining a platform can be expressed as:

$$U_i = v_i + \alpha n_{\text{same}} + \beta n_{\text{other}} - p_i - c_i$$

其中 $v_i$ 是獨立價值，$\alpha$ 與 $\beta$ 分別量度直接與間接網絡效應，$c_i$ 包括學習、轉換與私隱成本。當 $\beta$ 大而另一邊人數低時，冷啟動失敗；補貼的本質是暫時買下臨界規模。

Here $v_i$ is standalone value, $\alpha$ and $\beta$ measure direct and indirect network effects respectively, and $c_i$ includes learning, switching, and privacy costs. When $\beta$ is large but the number of people on the other side is low, cold start fails; the essence of a subsidy is temporarily buying critical mass.

數據投資的邊際價值應以決策改善衡量：

The marginal value of data investment should be measured by decision improvement:

$$\text{Value of Data} = E[\pi(\text{decision}\mid D)] - E[\pi(\text{decision}\mid \varnothing)] - C_{\text{collect}} - C_{\text{governance}}$$

若新增數據不改變任何決策，第一項差額接近零，再大的數據湖也沒有經濟價值。

If additional data changes no decision, the first difference term is close to zero, and no matter how large the data lake is, it has no economic value.

Token 激勵至少要同時檢查供給與需求吸收：

Token incentives must at least be checked simultaneously for supply and demand absorption:

$$P_t \approx \frac{\text{real demand for token services}_t}{\text{circulating supply}_t}$$

這只是會計式提醒而非定價定律：沒有真實服務需求、只靠新買家吸收解鎖供給的設計，價格支撐會隨增發與情緒逆轉而瓦解。

This is only an accounting-style reminder rather than a pricing law: in a design with no real service demand that relies only on new buyers to absorb unlocked supply, price support will collapse as issuance increases and sentiment reverses.

```mermaid
flowchart LR
    A[降低搜尋與交易成本] --> B[更多雙邊參與者]
    B --> C[匹配質量上升]
    C --> D[交易與使用數據增加]
    D --> E[演算法與風控改善]
    E --> C
    E --> F[入口與規則控制增強]
    F --> G[監管與互操作壓力]
```

## 三個根本分歧

### 分歧 1：平台集中是效率還是權力問題？
**效率派最強論點：** 網絡效應與規模經濟是真實的，拆分平台會提高搜尋成本、破壞匹配質量，消費者享受零價格與一站式服務正是集中帶來的福利；Evans（2003）提醒多邊平台的定價與競爭分析不能套用單邊市場直覺。**權力派最強論點：** 平台同時是市場參與者與裁判，可用排序、數據與條款排除對手，短期低價掩蓋長期創新減少與商家依賴；Khan（2017）批評只看消費者價格會漏掉結構性權力。**判準：** 看多歸屬是否容易、商家利潤與選擇是否收縮、創新者能否在不被收購或封鎖下成長。

**The efficiency camp's strongest argument:** network effects and economies of scale are real, splitting up a platform would raise search costs and destroy matching quality, and consumers' enjoyment of zero prices and one-stop services is precisely the welfare brought by concentration; Evans (2003) reminds us that pricing and competition analysis for multi-sided platforms cannot simply apply one-sided market intuition. **The power camp's strongest argument:** a platform is simultaneously a market participant and a referee, and can use ranking, data, and terms to exclude rivals, so short-term low prices conceal long-term reductions in innovation and merchant dependence; Khan (2017) criticises looking only at consumer prices for missing structural power. **Criterion:** look at whether multi-homing is easy, whether merchant profits and choices are shrinking, and whether innovators can grow without being acquired or blocked.

### 分歧 2：數據應自由流動還是以權利為先？
**流動派最強論點：** 數據組合產生新知識，過嚴限制會令中小企與研究者無法取得訓練資料，大企業反而憑自有數據更鞏固優勢；跨境流動亦是數字貿易與 AI 服務的基礎。**權利派最強論點：** 個人資料關乎自主與尊嚴，同意常在不對等下被迫給出，二次使用與推論可造成歧視，Zuboff（2019）所稱監控資本主義正是把行為數據轉成預測與塑造行為的權力。**判準：** 區分個人資料、匿名聚合數據與企業營運數據，以目的限制、最小化與可攜權分級治理，而非全開或全禁。

**The flow camp's strongest argument:** combining data generates new knowledge, and overly strict restrictions would leave small and medium-sized enterprises and researchers unable to obtain training data, so large firms would instead consolidate their advantage through their own data; cross-border flow is also the foundation of digital trade and AI services. **The rights camp's strongest argument:** personal data concerns autonomy and dignity, consent is often given under compulsion in unequal relationships, and secondary use and inference can cause discrimination; what Zuboff (2019) calls surveillance capitalism is precisely turning behavioural data into power to predict and shape behaviour. **Criterion:** distinguish personal data, anonymised aggregate data, and corporate operational data, and govern them in tiers through purpose limitation, minimisation, and portability rights, rather than opening everything or banning everything.

### 分歧 3：Web3 是去中心化解放還是監管套利？
**解放派最強論點：** 可編程資產與開放協議降低結算與跨境轉移摩擦，Token 可把用戶、創作者與流動性提供者的激勵寫入規則，減少平台任意改規則的風險。**懷疑派最強論點：** 多數項目治理仍集中於基金會、巨鯨與中心化交易所，波動、詐騙、洗錢與消費者損失真實存在，「去中心化」常是行銷語言。**判準：** 查實際控制權、儲備與審計、代碼升級權、持幣集中度與牌照責任，而非白皮書口號。

**The liberation camp's strongest argument:** programmable assets and open protocols reduce settlement and cross-border transfer friction, and tokens can write the incentives of users, creators, and liquidity providers into rules, reducing the risk of platforms arbitrarily changing the rules. **The sceptics' strongest argument:** governance of most projects remains concentrated in foundations, whales, and centralised exchanges, volatility, fraud, money laundering, and consumer losses are real, and "decentralisation" is often marketing language. **Criterion:** check actual control, reserves and audits, code upgrade rights, concentration of token holdings, and licensing responsibility, rather than white-paper slogans.

## Module 1 平台經濟與網絡效應

管道企業擁有資產並控制價值鏈，平台企業擁有關係圖與規則。Uber 不擁有車隊、Airbnb 不擁有房源、支付平台不生產商品，但它們控制身份驗證、信譽評分、定價算法與糾紛處理。Parker、Van Alstyne 與 Choudary（2016）在《Platform Revolution》把核心互動視為平台設計單位：參與者、價值單位與過濾器三者缺一，規模只會帶來噪音。香港市場細小，本地平台難以靠人口取勝，更適合做區域垂直平台，例如跨境專業服務、金融科技合規、物流協調與大灣區生活服務，把信任與規則做成產品。

Pipeline firms own assets and control the value chain, whereas platform firms own the relationship graph and the rules. Uber does not own a vehicle fleet, Airbnb does not own housing stock, and payment platforms do not produce goods, but they control identity verification, reputation ratings, pricing algorithms, and dispute handling. Parker, Van Alstyne and Choudary (2016), in *Platform Revolution*, treat the core interaction as the unit of platform design: if any one of participants, value units, and filters is missing, scale will only bring noise. Hong Kong's market is small, so local platforms can hardly win on population and are better suited to regional vertical platforms, such as cross-border professional services, fintech compliance, logistics coordination, and Greater Bay Area lifestyle services, turning trust and rules into the product.

定價上，補貼彈性高、跨邊效應強的一邊，向獲得較高剩餘且替代選擇少的一邊收費。收入模式包括交易佣金、訂閱、廣告與增值服務；每種模式都塑造行為：佣金鼓勵交易量但可能壓榨商家，廣告鼓勵注意力最大化，訂閱鼓勵留存與質量，增值服務則把免費入口與付費專業功能分層。分析 monetization 時要問：平台被激勵去最大化甚麼？那個指標與用戶長期利益是否一致？

In pricing, subsidise the side with high elasticity and strong cross-side effects, and charge the side that obtains higher surplus and has fewer alternatives. Revenue models include transaction commissions, subscriptions, advertising, and value-added services; each model shapes behaviour: commissions encourage transaction volume but may squeeze merchants, advertising encourages maximising attention, subscriptions encourage retention and quality, and value-added services layer a free entry point against paid professional functions. When analysing monetization, ask: what is the platform incentivised to maximise? Is that metric consistent with users' long-term interests?

```mermaid
sequenceDiagram
    participant U as 用戶
    participant P as 平台
    participant M as 商家
    U->>P: 搜尋與下單
    P->>P: 排序與風險檢查
    P->>M: 派單與條款
    M-->>U: 交付服務
    U-->>P: 評價與行為數據
    P-->>M: 結算扣除佣金
```

## Module 2 數據經濟與價值化

數據三層次要配合治理成熟度。Level 1 儲存、安全、備份與 PDPO 合規是成本中心；Level 2 推薦、預測維護、信貸風控與需求預測把數據變成決策工具；Level 3 數據授權、廣告定向、模型訓練數據與數據市場把數據變成可交易資產。由 Level 2 走向 Level 3 最常失敗於權利鏈：收集時的目的是否涵蓋出售、同意是否可撤回、去識別化是否可逆、買方二次使用如何審計。香港挑戰包括 PDPO 規管、跨境流動、政府與私營數據孤島、人才短缺與公眾私隱敏感；解法不是放寬一切，而是可信數據空間、標準 API、聯邦學習與清晰責任分工。

The three levels of data must be matched with governance maturity. Level 1 storage, security, backup, and PDPO compliance is a cost centre; Level 2 recommendations, predictive maintenance, credit risk control, and demand forecasting turn data into a decision-making tool; Level 3 data licensing, advertising targeting, model-training data, and data marketplaces turn data into a tradable asset. Moving from Level 2 to Level 3 most often fails on the rights chain: whether the purpose at collection covers sale, whether consent can be withdrawn, whether de-identification is reversible, and how a buyer's secondary use is audited. Hong Kong's challenges include PDPO regulation, cross-border flows, government and private-sector data silos, talent shortages, and public privacy sensitivity; the solution is not to relax everything, but trusted data spaces, standard APIs, federated learning, and a clear division of responsibility.

```mermaid
erDiagram
    USER ||--o{ CONSENT : gives
    USER ||--o{ DATA_RECORD : generates
    PLATFORM ||--o{ DATA_RECORD : governs
    DATA_RECORD }o--|| PURPOSE : limited_by
    PLATFORM ||--o{ MODEL : trains
    MODEL ||--o{ DECISION : informs
```

## Module 3 數字轉型與 AI 經濟學

AI 影響分三層：任務層自動化重複工作，職業層重組技能組合，市場層強化贏家佔多數。Acemoglu 與 Restrepo（2019）區分自動化與新任務創造：技術既取代勞工，也創造需要人類的新任務，淨就業效果取決於兩者速度與制度。Autor（2015）亦指出自動化與勞工常是互補而非純替代。對香港而言，金融、物流、專業服務與醫療行政有大量文件與合規流程，AI 價值在審核、摘要、異常偵測與客戶服務，但高責任決策需人工問責。企業轉型次序應是流程盤點、數據權利、試點衡量、風險控制、規模推廣；跳過衡量便無法分辨生產力提升與成本轉嫁。

AI's impact divides into three layers: at the task layer it automates repetitive work, at the occupation layer it reorganises skill combinations, and at the market layer it strengthens winner-takes-most. Acemoglu and Restrepo (2019) distinguish automation from new-task creation: technology both displaces labour and creates new tasks requiring humans, and the net employment effect depends on the speed of both and on institutions. Autor (2015) likewise points out that automation and labour are often complements rather than pure substitutes. For Hong Kong, finance, logistics, professional services, and medical administration have large volumes of document and compliance processes, and AI's value lies in review, summarisation, anomaly detection, and customer service, but high-responsibility decisions require human accountability. The sequence for corporate transformation should be process inventory, data rights, pilot measurement, risk control, and scaled rollout; skipping measurement makes it impossible to distinguish productivity improvement from cost shifting.

```mermaid
stateDiagram-v2
    [*] --> ManualProcess
    ManualProcess --> DataReady: 流程與數據盤點
    DataReady --> Pilot: 小範圍試點
    Pilot --> Measured: 效益與錯誤率達標
    Pilot --> Redesign: 未達標
    Redesign --> Pilot
    Measured --> Scaled: 治理與培訓完成
    Scaled --> [*]
```

## Module 4 反壟斷與監管

平台壟斷特徵包括零價格、數據優勢、自我優待、獨家協議、綑綁與拒絕互操作。App Store 抽成爭議的核心不是百分比本身，而是分發入口是否可替代、開發者能否告知用戶其他付款方式、平台是否同時經營競爭服務。搜尋自我優待則要證明排序偏離相關性並排除對手，而非只證明自家產品排第一。中國對阿里巴巴、美團等平台的執法顯示規模不能豁免規則；香港競爭事務委員會處理 Foodpanda 與 Deliveroo 獨家條款案，則示範以承諾修訂條款恢復商家多歸屬的路徑。有效救濟應針對行為與互操作，而非只罰款後維持原結構。

Features of platform monopoly include zero prices, data advantages, self-preferencing, exclusive agreements, bundling, and refusal of interoperability. The core of the App Store commission controversy is not the percentage itself, but whether the distribution entry point is substitutable, whether developers can inform users of other payment methods, and whether the platform simultaneously operates a competing service. Search self-preferencing, in turn, requires proving that ranking deviates from relevance and excludes rivals, not merely proving that the platform's own product ranks first. China's enforcement against platforms such as Alibaba and Meituan shows that scale does not exempt firms from the rules; the Hong Kong Competition Commission's handling of the exclusive-terms case involving Foodpanda and Deliveroo demonstrates a path of restoring merchant multi-homing through commitments to amend terms. Effective remedies should target conduct and interoperability, rather than merely imposing fines while preserving the original structure.

## Module 5 Web3、加密資產與 Token 經濟

Token 類型要按權利實質分類：Utility Token 提供服務使用權，Security Token 帶投資回報權益，Governance Token 帶投票權，Payment Token 用於支付與結算；名稱不決定法律性質，經濟實質與行銷方式才決定。香港框架包括證監會虛擬資產交易平台牌照、穩定幣監管發展與金管局 e-HKD 研究。資產代幣化的真價值在縮短結算、分割權益與自動合規，前提是底層資產權利、託管、估值與贖回可信；把不良資產切細上鏈不會令它變好。DeFi 機會與風險同源：智能合約自動執行減少中介，也把錯誤與攻擊變成即時不可逆損失。

Token types should be classified by the substance of their rights: a Utility Token provides a right to use a service, a Security Token carries investment-return rights, a Governance Token carries voting rights, and a Payment Token is used for payment and settlement; the name does not determine the legal nature — economic substance and marketing methods do. Hong Kong's framework includes the Securities and Futures Commission's virtual asset trading platform licences, the development of stablecoin regulation, and the Hong Kong Monetary Authority's e-HKD research. The real value of asset tokenization lies in shortening settlement, fractionalising rights, and automating compliance, on the premise that the underlying asset rights, custody, valuation, and redemption are credible; slicing a bad asset finely and putting it on-chain will not make it better. DeFi's opportunities and risks share the same source: smart contracts' automatic execution reduces intermediaries, but also turns errors and attacks into immediate, irreversible losses.

```mermaid
classDiagram
    class Token {
        +supply
        +rights
        +transferRules
    }
    class UtilityToken
    class SecurityToken
    class GovernanceToken
    class PaymentToken
    Token <|-- UtilityToken
    Token <|-- SecurityToken
    Token <|-- GovernanceToken
    Token <|-- PaymentToken
```

## Module 6 數字貿易與香港定位

數字貿易令服務可跨境即時交付，數據流成為生產要素，比較優勢由勞動與資本擴展至制度、數據、生態與信任。香港優勢是普通法、國際金融中心、與內地連接及「一國兩制」；挑戰是人才、數據跨境限制及新加坡與杜拜競爭。策略上深化 CEPA 數字貿易安排、參與區域數字貿易規則、打造「內地數據加香港規則加國際資本」的樞紐，前提是數據分類與跨境機制清晰到企業可執行。若規則只宣示開放而審批不可預測，樞紐只會停留在口號。

Digital trade allows services to be delivered cross-border instantly, data flows become a factor of production, and comparative advantage expands from labour and capital to institutions, data, ecosystems, and trust. Hong Kong's advantages are the common law, its status as an international financial centre, connection with the Mainland, and "one country, two systems"; its challenges are talent, cross-border data restrictions, and competition from Singapore and Dubai. Strategically, it should deepen CEPA digital trade arrangements, participate in regional digital trade rules, and build a hub of "Mainland data plus Hong Kong rules plus international capital", on the premise that data classification and cross-border mechanisms are clear enough for firms to implement. If the rules merely proclaim openness while approvals are unpredictable, the hub will remain a slogan.

```mermaid
mindmap
  root((香港數字樞紐))
    制度
      普通法
      可預測監管
    資本
      國際金融中心
      代幣化資產
    數據
      跨境機制
      私隱保障
    人才
      AI與合規
      產品與工程
    連接
      大灣區
      國際市場
```

## Deep Dive 1：冷啟動不是燒錢比賽，而是密度設計
平台冷啟動失敗常因追求註冊量而非互動密度。外賣要在一個區域、一個時段同時有足夠餐廳、騎手與訂單；專業服務平台要在一個垂直領域有可信供給。策略包括單邊工具先行（先給商家好用的軟件，再開市場）、地理或社群收窄、補貼關鍵邊、邀請制保證質量。補貼要設退出條件：當自然復購與口碑帶來的新用戶足以維持密度，補貼應轉向質量與留存，否則買來的交易在停補貼後消失，證明產品沒有獨立價值。

Platform cold-start failure often stems from pursuing registration volume rather than interaction density. Food delivery needs, within one area and one time period, enough restaurants, riders, and orders simultaneously; a professional-services platform needs credible supply in one vertical field. Strategies include leading with a single-sided tool (first giving merchants useful software, then opening the marketplace), narrowing geographically or by community, subsidising the critical side, and using invitation-only access to guarantee quality. Subsidies should have exit conditions: when natural repeat purchases and word of mouth bring enough new users to sustain density, subsidies should shift towards quality and retention; otherwise, transactions bought with subsidies will disappear once subsidies stop, proving the product has no standalone value.

## Deep Dive 2：推薦系統如何同時創造價值與權力
推薦降低搜尋成本，卻決定曝光分配。排序目標若是點擊率，內容會走向煽情；若是交易額，商家會被迫買廣告；若是長期滿意度，則需犧牲短期指標。平台權力正藏在目標函數裡。治理上應披露主要排序因素、提供用戶控制、審計自我優待，並把廣告與自然排序清楚分隔。對商家而言，理解排序等於理解新時代的貨架位置，只是貨架規則可被平台隨時改寫。

Recommendations lower search costs, yet determine the allocation of exposure. If the ranking objective is click-through rate, content will drift towards sensationalism; if it is transaction value, merchants will be forced to buy advertising; if it is long-term satisfaction, short-term metrics must be sacrificed. Platform power is hidden precisely in the objective function. In governance, the main ranking factors should be disclosed, user controls provided, self-preferencing audited, and advertising clearly separated from organic ranking. For merchants, understanding ranking is equivalent to understanding shelf position in the new era, except that the shelf rules can be rewritten by the platform at any time.

## Deep Dive 3：數據可攜性與互操作是競爭政策工具
用戶帶不走社交圖、評價與交易歷史，轉換成本便鎖定市場。數據可攜權讓用戶把資料轉至對手，互操作讓不同平台訊息互通，兩者都降低網絡效應的排他性。但互操作也帶來安全、垃圾訊息與責任邊界問題，設計上需要身份驗證、速率限制與濫用處理。政策目標不是消滅網絡效應，而是令網絡效應屬於用戶社群而非被單一企業獨佔。

If users cannot take away their social graph, ratings, and transaction history, switching costs lock in the market. Data portability rights let users transfer data to a rival, and interoperability lets messages flow between different platforms; both reduce the exclusivity of network effects. But interoperability also brings security, spam, and responsibility-boundary problems, and its design requires identity verification, rate limits, and abuse handling. The policy goal is not to eliminate network effects, but to make network effects belong to the user community rather than being monopolised by a single firm.

## Deep Dive 4：AI 代理與交易自動化的責任鏈
AI 交易代理把市場數據、策略訊號與下單執行連成自動迴路，效率提升同時放大模型錯誤、數據延遲與過度槓桿。治理要分層：數據來源授權、策略回測防過擬合、風險限額硬約束、異常停機、完整日誌與人工覆核。OpenClaw 一類代理的定位不應是「全自動賺錢」，而是可審計的決策輔助與執行系統；凡宣傳保證回報而無風險披露者，先按詐騙風險處理。

An AI trading agent links market data, strategy signals, and order execution into an automatic loop, and the efficiency gain simultaneously amplifies model errors, data latency, and excessive leverage. Governance should be layered: authorisation of data sources, backtesting of strategies to guard against overfitting, hard constraints from risk limits, abnormal-shutdown mechanisms, complete logs, and human review. The positioning of agents of the OpenClaw type should not be "fully automatic money-making", but an auditable decision-support and execution system; anyone promoting guaranteed returns without risk disclosure should first be treated as a fraud risk.

## Deep Dive 5：穩定幣與 e-HKD 的分工
私人穩定幣追求跨境支付效率與可編程性，風險在儲備質量、贖回與擠兌；CBDC 追求貨幣主權、結算安全與普惠，風險在私隱與銀行存款遷移。兩者不是簡單替代：批發 CBDC 可改善銀行間結算，零售安排則要處理匿名程度與離線支付。香港若發展穩定幣牌照與 e-HKD 研究並行，關鍵是儲備審計、贖回權與反洗錢規則清晰，令創新不靠監管空白生存。

Private stablecoins pursue cross-border payment efficiency and programmability, and their risks lie in reserve quality, redemption, and runs; CBDCs pursue monetary sovereignty, settlement safety, and financial inclusion, and their risks lie in privacy and migration of bank deposits. The two are not simple substitutes: wholesale CBDC can improve interbank settlement, while retail arrangements must handle the degree of anonymity and offline payment. If Hong Kong develops stablecoin licensing in parallel with e-HKD research, the key is that reserve audits, redemption rights, and anti-money-laundering rules are clear, so that innovation does not survive on regulatory gaps.

## 十條深度理解問題

1. 為何同一總價格下，價格結構改變能提高平台總交易量？ — Why can a change in price structure raise a platform's total transaction volume under the same total price?
2. 直接與間接網絡效應何時會由正轉負？ — When do direct and indirect network effects turn from positive to negative?
3. 補貼買來的是臨界規模還是虛假需求，如何用數據分辨？ — Do subsidies buy critical mass or false demand, and how can data distinguish between them?
4. 數據由決策工具升級為可交易資產時，權利鏈要補齊哪些環節？ — When data upgrades from a decision-making tool to a tradable asset, which links in the rights chain must be completed?
5. AI 令預測變便宜後，哪些互補資產變得更稀缺？ — After AI makes prediction cheap, which complementary assets become scarcer?
6. 零價格平台如何仍可能損害消費者與商家福利？ — How can a zero-price platform still harm consumer and merchant welfare?
7. 自我優待的舉證需要哪些反事實證據？ — What counterfactual evidence does proof of self-preferencing require?
8. Token 分類為何應看經濟實質而非名稱？ — Why should token classification look at economic substance rather than name?
9. 數據可攜性與互操作如何改變網絡效應的歸屬？ — How do data portability and interoperability change the ownership of network effects?
10. 香港做數字樞紐的差異化優勢，哪些是制度性的、哪些只是口號？ — Among Hong Kong's differentiated advantages as a digital hub, which are institutional and which are merely slogans?

## 編號詳解

### 詳解 1：價格結構決定參與
雙邊平台兩邊互相吸引，向彈性高的一邊降價可帶來另一邊願意付費的流量。總價相同，結構不同，參與組合與交易量便不同，這是 Rochet 與 Tirole（2003）的核心洞見。

The two sides of a two-sided platform attract each other, so cutting the price for the highly elastic side can bring traffic that the other side is willing to pay for. With the same total price but a different structure, the participation mix and transaction volume differ; this is the core insight of Rochet and Tirole (2003).

### 詳解 2：網絡效應會飽和與轉負
擁擠、垃圾內容、匹配質量下降與治理成本上升會抵銷新用戶價值。健康平台追求的是高質量互動密度，不是無限註冊量。

Congestion, spam content, declining matching quality, and rising governance costs will offset the value of new users. A healthy platform pursues high-quality interaction density, not unlimited registration volume.

### 詳解 3：用留存分辨真假需求
停補貼後復購率、自然獲客比例與單位經濟是否改善，是分辨臨界規模與燒錢假象的指標。補貼應有預設退出與轉向質量投資的條件。

The repeat-purchase rate after subsidies stop, the share of organic customer acquisition, and whether unit economics improve are indicators for distinguishing critical mass from a money-burning illusion. Subsidies should have preset exit conditions and conditions for shifting towards quality investment.

### 詳解 4：權利鏈決定數據能否交易
收集目的、同意範圍、去識別化強度、二次使用審計與撤回機制缺一不可。權利不清的數據出售會把收入變成訴訟與聲譽負債，八達通事件正是前車之鑑。

Collection purpose, scope of consent, strength of de-identification, audit of secondary use, and withdrawal mechanisms are all indispensable. Selling data whose rights are unclear turns revenue into litigation and reputational liabilities; the Octopus incident is a cautionary precedent.

### 詳解 5：判斷與信任變稀缺
預測便宜後，目標設定、風險承擔、數據權利、分發入口與品牌信任成為瓶頸。AI 競爭最終是流程與治理競爭。

After prediction becomes cheap, goal-setting, risk-bearing, data rights, distribution entry points, and brand trust become the bottlenecks. AI competition is ultimately competition in processes and governance.

### 詳解 6：零價格不等於無損害
平台可在商家端提高抽成、降低曝光公平、收集更多數據或排除創新對手，消費者短期免費、長期面對選擇減少與質量下降。

A platform can raise commissions on the merchant side, reduce fairness of exposure, collect more data, or exclude innovative rivals, so consumers are free in the short term but face reduced choice and declining quality in the long term.

### 詳解 7：自我優待需要反事實
要比較在中立排序下對手本應獲得的曝光與交易，並排除質量差異解釋。只截圖證明自家排第一不足以構成濫用。

One must compare the exposure and transactions rivals should have obtained under neutral ranking, and rule out quality-difference explanations. Merely taking a screenshot proving one's own product ranks first is insufficient to constitute abuse.

### 詳解 8：Token 看實質權利
若買家合理預期靠發行方努力獲利，即使名為功能代幣也可能具證券性質。分類要看權利、行銷與實際用途。

If buyers reasonably expect to profit from the issuer's efforts, even a token named a utility token may have securities characteristics. Classification should look at rights, marketing, and actual use.

### 詳解 9：可攜性把鎖定還給用戶
用戶可帶走數據與信譽，平台便要靠服務質量留人而非靠轉換成本。互操作進一步令社群價值跨平台延續。

When users can take their data and reputation with them, platforms must retain people through service quality rather than switching costs. Interoperability further allows community value to continue across platforms.

### 詳解 10：香港優勢在可信規則
普通法、金融基建與內地連接是制度資產；若數據跨境與牌照審批不可預測，優勢無法變現。樞紐成敗取決於規則可執行性。

The common law, financial infrastructure, and connection with the Mainland are institutional assets; if cross-border data flows and licence approvals are unpredictable, the advantages cannot be monetised. A hub's success or failure depends on the enforceability of its rules.

## 總結表與 Capstone 連結

| 主題 | 核心洞見 | 香港啟示 |
|---|---|---|
| 平台經濟 | 規則與匹配決定勝負 | 做區域垂直平台 |
| 數據價值化 | 價值在決策改變 | 分級治理與可信數據空間 |
| AI 經濟學 | 預測便宜、判斷稀缺 | 金融與物流流程改造 |
| 反壟斷 | 權力在結構與行為 | 互操作與商家多歸屬 |
| Web3 | Token 是權利與激勵載體 | 牌照清晰的代幣化樞紐 |
| 數字貿易 | 比較優勢制度化 | 內地數據、香港規則、國際資本 |

AF5644 對 Capstone 的支援：平台理論用於香港 Web3 平台定位，數據價值化用於數字資產分析，AI 經濟學用於交易代理定位，反壟斷框架用於監管環境，Tokenomics 用於激勵設計，數字貿易用於跨境策略。寫 Capstone 時每引用一個概念，都要落到可觀察指標：參與量、留存、抽成、錯誤率、審計覆蓋或牌照狀態，避免概念堆砌。

AF5644's support for the Capstone: platform theory is used for Hong Kong Web3 platform positioning, data monetization for digital asset analysis, AI economics for trading-agent positioning, the antitrust framework for the regulatory environment, Tokenomics for incentive design, and digital trade for cross-border strategy. When writing the Capstone, every concept cited should be grounded in an observable indicator: participation volume, retention, commission, error rate, audit coverage, or licence status, avoiding mere stacking of concepts.

## 參考學者與來源

- Rochet, J.-C. & Tirole, J. (2003). Platform Competition in Two-Sided Markets.
- Evans, D. S. (2003). The Antitrust Economics of Multi-Sided Platform Markets.
- Shapiro, C. & Varian, H. R. (1999). Information Rules.
- Parker, G., Van Alstyne, M. & Choudary, S. P. (2016). Platform Revolution.
- Agrawal, A., Gans, J. & Goldfarb, A. (2018). Prediction Machines.
- Acemoglu, D. & Restrepo, P. (2019). Automation and New Tasks.
- Khan, L. M. (2017). Amazon's Antitrust Paradox.
- Zuboff, S. (2019). The Age of Surveillance Capitalism.
- 香港個人資料私隱專員公署、競爭事務委員會、證監會、金管局公開資料。

## 附錄 A：案例對照練習

| 案例 | 補貼邊 | 收費邊 | 關鍵網絡效應 | 主要治理風險 |
|---|---|---|---|---|
| 外賣平台 | 消費者優惠 | 餐廳佣金 | 區域密度間接效應 | 獨家條款與騎手保障 |
| 應用商店 | 開發者工具 | 交易抽成 | 用戶與應用互吸 | 入口控制與自我優待 |
| 支付平台 | 商戶接入優惠 | 交易手續費 | 付款人與收款人互吸 | 數據使用與欺詐責任 |
| 社交平台 | 免費使用 | 廣告主 | 直接效應 | 注意力最大化與私隱 |
| 虛擬資產交易所 | 流動性獎勵 | 交易費 | 交易者與做市商互吸 | 託管、操縱與牌照 |
| 專業服務平台 | 專家入駐 | 客戶訂閱 | 信譽與匹配效應 | 資格審核與責任邊界 |

練習方法：每選一個案例，先寫參與者與價值流，再寫數據流，最後寫規則制定權。
Practice method: for each case chosen, first write the participants and value flows, then the data flows, and finally the rule-making power.
若三張圖畫不出來，代表理解仍停留在產品功能層，未進入平台經濟層。
If the three diagrams cannot be drawn, understanding remains at the product-function level and has not entered the platform-economics level.
再問三個反事實：停補貼會怎樣、開放互操作會怎樣、商家可多歸屬會怎樣。
Then ask three counterfactuals: what happens if subsidies stop, what happens if interoperability is opened up, and what happens if merchants can multi-home.
能回答反事實，才算掌握因果而非背誦名詞。
Only being able to answer the counterfactuals counts as mastering causality rather than reciting terminology.

## 附錄 B：考試答題框架

第一步界定市場與參與者，避免把平台當普通零售商。
Step one: define the market and the participants, avoiding treating the platform as an ordinary retailer.
第二步指出網絡效應方向與強度，並說明飽和或負效應可能。
Step two: identify the direction and strength of network effects, and explain the possibility of saturation or negative effects.
第三步分析價格結構與收入模式如何塑造行為激勵。
Step three: analyse how the price structure and revenue model shape behavioural incentives.
第四步檢查數據權利、合規與私隱成本，不把數據量等同價值。
Step four: check data rights, compliance, and privacy costs, without equating data volume with value.
第五步評估市場權勢證據：份額、轉換成本、多歸屬與入口控制。
Step five: assess the evidence of market power: market share, switching costs, multi-homing, and entry-point control.
第六步提出救濟或策略，並寫明可觀察的成功指標。
Step six: propose a remedy or strategy, and state observable success indicators.
第七步回到香港情境：市場規模、跨境連接、牌照與人才約束。
Step seven: return to the Hong Kong context: market size, cross-border connection, licensing, and talent constraints.
答題時每個主張配一個機制、一個例子、一個判準，結構即完整。
When answering, pair each claim with one mechanism, one example, and one criterion, and the structure is complete.

## 附錄 C：自我檢查清單

- 能否用一句話解釋價格結構與價格水平的分別？ — Can you explain in one sentence the difference between price structure and price level?
- 能否舉出直接效應轉負的真實情境？ — Can you give a real situation in which a direct effect turns negative?
- 能否分辨數據 Level 2 與 Level 3 的權利門檻？ — Can you distinguish the rights threshold between data Level 2 and Level 3?
- 能否說明 AI 預測成本下降後判斷為何更重要？ — Can you explain why judgement becomes more important after AI lowers the cost of prediction?
- 能否列出零價格平台損害競爭的三種機制？ — Can you list three mechanisms by which a zero-price platform harms competition?
- 能否按經濟實質分類四種 Token？ — Can you classify the four types of token by economic substance?
- 能否說明穩定幣儲備與贖回為何是監管核心？ — Can you explain why stablecoin reserves and redemption are the core of regulation?
- 能否把香港樞紐策略寫成可執行規則而非口號？ — Can you write Hong Kong's hub strategy as enforceable rules rather than slogans?
- 能否為 Capstone 每個概念配一個可觀察指標？ — Can you pair every Capstone concept with an observable indicator?
- 能否指出每個學者主張的適用邊界？ — Can you point out the applicable boundaries of each scholar's claims?

## 附錄 D：延伸閱讀路徑

先讀 Rochet 與 Tirole（2003）建立雙邊市場語言，
First read Rochet and Tirole (2003) to build the language of two-sided markets,
再讀 Evans（2003）理解多邊平台反壟斷的特殊性，
then read Evans (2003) to understand the particularities of antitrust for multi-sided platforms,
繼而以 Parker 等（2016）把理論落到平台設計，
next use Parker et al. (2016) to ground the theory in platform design,
以 Agrawal 等（2018）理解 AI 的預測經濟學，
use Agrawal et al. (2018) to understand the prediction economics of AI,
以 Khan（2017）與 Zuboff（2019）補上權力與私隱批判，
use Khan (2017) and Zuboff (2019) to add critiques of power and privacy,
最後對照香港競爭事務委員會、證監會與金管局文件，
and finally compare the documents of the Hong Kong Competition Commission, the Securities and Futures Commission, and the Hong Kong Monetary Authority,
把學術框架翻譯成本地可執行規則。
translating academic frameworks into locally enforceable rules.
閱讀時記錄每個框架忽略了甚麼：效率框架常忽略權力，
While reading, record what each framework ignores: efficiency frameworks often ignore power,
權利框架常低估數據組合價值，技術框架常低估制度成本。
rights frameworks often underestimate the value of combining data, and technology frameworks often underestimate institutional costs.
成熟的數字經濟分析，是同時持有三種視角而不被任何一種綁架。
Mature digital-economics analysis holds all three perspectives simultaneously without being held hostage by any one of them.
