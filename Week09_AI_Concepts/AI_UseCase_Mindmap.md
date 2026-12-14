# AI Use-Case Mindmap — 香港虛擬資產交易平台的 AI 應用地圖

> Week 09 COMP5511 | 主題 A：AI 在香港虛擬資產交易平台的應用（2026 年 6 月原文深化重寫）
> Week 09 COMP5511 | Theme A: AI applications on Hong Kong virtual asset trading platforms (a deepened rewrite of the June 2026 original)
> 用途：AF5944 Capstone 的應用架構圖——OpenClaw AI Trading Agent、ICT Smart Money Concepts、Phase 1–3 採用路線圖、AI 倫理挑戰，全部在本圖定位。
> Purpose: the application architecture map for the AF5944 Capstone — the OpenClaw AI Trading Agent, ICT Smart Money Concepts, the Phase 1–3 adoption roadmap, and the ethical challenges of AI are all located on this map.

## 導讀：Mindmap 不是裝飾，是決策工具

一張好的 use-case 地圖回答三個問題：價值在哪裡（影響）、代價在哪裡（難度與風險）、先後次序如何（路線圖）。香港虛擬資產平台受 SFC VASP 牌照監管，AI 應用因此有雙重標準：商業上有效，監管上可解釋。本篇保留原文四大分支（風險管理與合規、用戶體驗、營運效率、挑戰與倫理）、五大 use case、優先級矩陣與四階段路線圖，並把每個節點深化到可寫進 Capstone 的程度。原文效益數字（AML 準確率 99%、人工成本降 70%、robo-advisor 成本降 80%、客服回應 5 分鐘降至 30 秒）屬供應商與案例宣稱量級，引用時須註明來源與場景，不可當普遍保證。

A good use-case map answers three questions: where the value lies (impact), where the cost lies (difficulty and risk), and in what order things should proceed (the roadmap). Hong Kong virtual asset platforms are regulated under the SFC's VASP licensing regime, so AI applications face a dual standard: they must be commercially effective and regulatorily explainable. This piece retains the original's four branches (risk management and compliance, user experience, operational efficiency, and challenges and ethics), its five major use cases, its priority matrix, and its four-phase roadmap, and deepens each node to a level that can be written into the Capstone. The benefit figures in the original (AML accuracy of 99%, manual costs down 70%, robo-advisor costs down 80%, and customer-service response times falling from 5 minutes to 30 seconds) are of the order claimed by vendors and case studies; when citing them, the source and scenario must be stated, and they must not be treated as universal guarantees.

## 原始 Mindmap（Mermaid，可於 GitHub 直接顯示）

```mermaid
mindmap
  root((AI 在香港虛擬資產交易平台))
    風險管理與合規
      異常交易檢測
        AML 反洗錢
        Wash Trading 識別
        Pump and Dump 預警
      KYC 自動化
        身份驗證
        證件 OCR
        面部識別
      市場操縱識別
        Spoofing 檢測
        Layering 檢測
        Front-running 預警
    用戶體驗優化
      智能客服
        多語言 Chatbot
        全天候支援
        情感分析
      Robo-advisor
        個人化投資建議
        風險評估
        資產配置
      市場情緒分析
        新聞分析
        社交媒體
        鏈上數據
    營運效率
      自動化報表
        監管報表
        交易報表
        風險報表
      智能路由
        交易撮合優化
        流動性分析
        滑點最小化
      預測性維護
        系統監控
        異常告警
        容量規劃
    挑戰與倫理
      算法偏見
        訓練數據偏見
        公平性審計
      數據私隱
        PDPO 合規
        跨境數據
        用戶同意
      監管不確定
        SFC 對 AI 態度
        沙盒機制
        解釋性要求
```

## 五大 Use Cases 詳述

### 1. AML／KYC 自動化（優先級最高）
實時交易監控加身份驗證，技術包括 NLP、異常檢測、計算機視覺（證件 OCR、面部識別）；原文案例為 HashKey 採用 Onfido、Sumsub 等供應商。價值在把合規從事後抽查變成事前攔截；挑戰在私隱、跨境數據與偏見——面部識別對不同族群的錯誤率差異是公平性審計的必查項。監管邏輯：這是牌照生存條件，所以影響最高、優先級五星。

Real-time transaction monitoring plus identity verification, using technologies including NLP, anomaly detection, and computer vision (document OCR and facial recognition); the original's examples are HashKey's adoption of vendors such as Onfido and Sumsub. The value lies in turning compliance from after-the-fact sampling into interception before the event; the challenges lie in privacy, cross-border data, and bias — differences in facial-recognition error rates across different ethnic groups are a mandatory item in any fairness audit. The regulatory logic is that this is a condition for the licence's survival, so its impact is the highest and its priority is five stars.

### 2. Robo-advisor 個人化
個人化投資組合與風險評估，技術包括強化學習與優化算法；原文案例 Endowus、StashAway 香港版。價值在服務下沉與成本下降，讓小額用戶得到以往只有私人銀行客戶才有的配置服務；挑戰在信任、監管（建議是否構成受規管意見）與實際表現——牛市人人跑贏，熊市才見真章。

Personalised investment portfolios and risk assessment, using technologies including reinforcement learning and optimisation algorithms; the original's examples are the Hong Kong versions of Endowus and StashAway. The value lies in extending service down-market and reducing costs, giving small-sum users the allocation services once available only to private-banking clients; the challenges lie in trust, regulation (whether the advice constitutes regulated advice), and actual performance — in a bull market everyone outperforms, and only in a bear market is the true quality revealed.

### 3. Algorithmic Trading 算法交易
ICT Smart Money Concepts 規則加 AI 自動執行，技術包括時序預測、強化學習、NLP 情緒；原文案例即 Capstone 的 OpenClaw AI Trading Agent。價值在速度、紀律、全天候；挑戰在透明度、系統性風險（多個 agent 同向交易放大波動）與監管（市場操縱邊界）。這是五者中難度最高、與 Capstone 最直接相關的一項。

ICT Smart Money Concepts rules plus AI automated execution, using technologies including time-series forecasting, reinforcement learning, and NLP sentiment; the original's example is precisely the Capstone's OpenClaw AI Trading Agent. The value lies in speed, discipline, and round-the-clock operation; the challenges lie in transparency, systemic risk (multiple agents trading in the same direction amplifying volatility), and regulation (the boundary of market manipulation). Of the five, this is the most difficult and the one most directly relevant to the Capstone.

### 4. Chatbot 智能客服
LLM 加 RAG 加語音識別的全天候多語言服務；原文案例 ZA Bank 客服、HSBC Chatbot。價值在回應時間由分鐘級降至秒級；挑戰在複雜問題、情感場景（用戶虧損投訴時）與私隱。設計要點是升級路徑：機器人答不到時無縫轉人工，且不讓用戶重複陳述。

Round-the-clock multilingual service combining an LLM, RAG, and speech recognition; the original's examples are ZA Bank's customer service and the HSBC Chatbot. The value lies in response times falling from the order of minutes to the order of seconds; the challenges lie in complex questions, emotional scenarios (when a user complains about losses), and privacy. The key design point is the escalation path: when the robot cannot answer, it hands over seamlessly to a human, without making the user repeat their account.

### 5. Smart Contract Audit 智能合約審計
靜態分析、模式識別、LLM 輔助檢測漏洞；原文案例 CertiK、OpenZeppelin Defender。價值在速度與覆蓋；挑戰在新型攻擊與形式化驗證的完備性——AI 審計是放大器，不是保證書，審計報告的免責條款本身就是倫理文本。

Static analysis, pattern recognition, and LLM-assisted vulnerability detection; the original's examples are CertiK and OpenZeppelin Defender. The value lies in speed and coverage; the challenges lie in novel attacks and the completeness of formal verification — an AI audit is an amplifier, not a guarantee certificate, and the disclaimer clauses in an audit report are themselves an ethical text.

## 優先級矩陣與路線圖

| Use Case | 影響 | 難度 | 優先級 |
|---|---|---|---|
| AML／KYC | 高 | 中 | 最高 |
| Algorithmic Trading | 高 | 高 | 高 |
| Robo-advisor | 中 | 中 | 中 |
| Chatbot | 中 | 低 | 中 |
| Smart Contract Audit | 中 | 中 | 中 |

Phase 1（0–6 個月）基礎建設：KYC 自動化、Chatbot 客服、交易監控——先保牌照與基本服務。Phase 2（6–12 個月）用戶體驗：Robo-advisor、個人化推薦、市場情緒分析——再做增長。Phase 3（12–18 個月）進階功能：Algorithmic Trading、Smart Contract Audit、DAO 治理輔助——後上高風險高價值。Phase 4（18 個月以上）前沿：AI 預測市場、去中心化 AI、AI 代理經濟——最後探索未定型領域。次序的邏輯是風險遞增、監管確定性遞減。

Phase 1 (0–6 months), foundation building: KYC automation, Chatbot customer service, and transaction monitoring — first secure the licence and basic services. Phase 2 (6–12 months), user experience: robo-advisors, personalised recommendations, and market sentiment analysis — then pursue growth. Phase 3 (12–18 months), advanced functions: algorithmic trading, smart contract audits, and DAO governance assistance — next deploy the high-risk, high-value items. Phase 4 (beyond 18 months), the frontier: AI market prediction, decentralised AI, and the AI agent economy — finally explore unsettled territory. The logic of the ordering is that risk increases step by step while regulatory certainty decreases.

## 製作工具（原文保留）

draw.io（免費開源）、Miro（協作）、PowerPoint（簡單直接）、Xmind（專業 mindmap）、Markdown Mermaid（純文字，本篇採用）。選工具的原則是可版本控制與可協作審閱，圖的價值在討論過程而非最終圖片。

draw.io (free and open source), Miro (collaboration), PowerPoint (simple and direct), Xmind (professional mindmaps), and Markdown Mermaid (plain text, adopted in this piece). The principle for choosing a tool is that it supports version control and collaborative review; the value of the diagram lies in the discussion process rather than in the final image.

## 學術錨點 Scholars

- **Russell & Norvig (2021)**《Artificial Intelligence: A Modern Approach》第四版，AI 方法分類的標準參照。
  **Russell & Norvig (2021)**, *Artificial Intelligence: A Modern Approach*, fourth edition, the standard reference for classifying AI methods.
- **Goodfellow, Bengio & Courville (2016)**《Deep Learning》，異常檢測與表示學習的技術基礎。
  **Goodfellow, Bengio & Courville (2016)**, *Deep Learning*, the technical foundation for anomaly detection and representation learning.
- **Jumper et al. (2021)** AlphaFold2 論文示範 AI 在專業領域的驗證標準——use case 宣稱應以同等嚴謹度檢驗。
  **Jumper et al. (2021)**: the AlphaFold2 paper demonstrates the validation standard for AI in a professional domain — use-case claims should be examined with the same rigour.
- **Acemoglu & Restrepo (2020)** 自動化與就業的任務模型，評估平台 AI 對合規與客服崗位的影響。
  **Acemoglu & Restrepo (2020)**: the task model of automation and employment, for assessing the impact of platform AI on compliance and customer-service roles.
- **Shiller (2015)**《Irrational Exuberance》第三版，市場情緒分析的行為金融基礎。
  **Shiller (2015)**, *Irrational Exuberance*, third edition, the behavioural-finance foundation for market sentiment analysis.

## 量化框架 Equations

異常檢測的精確率與召回率取捨決定合規成本：

The trade-off between precision and recall in anomaly detection determines the cost of compliance:

$$\text{Precision} = \frac{TP}{TP+FP}, \quad \text{Recall} = \frac{TP}{TP+FN}$$

AML 場景漏報代價遠高於誤報，故閾值偏向高召回，再以人工覆核消化誤報。

In the AML scenario, the cost of a missed detection far exceeds that of a false alarm, so the threshold leans towards high recall, with human review then digesting the false alarms.

Robo-advisor 的均值—方差配置核心：

The mean–variance allocation core of a robo-advisor:

$$\max_w \; w^T \mu - \frac{\lambda}{2} w^T \Sigma w$$

其中 lambda 為風險厭惡，問卷如何映射到 lambda 是產品倫理問題。

Here lambda is risk aversion, and how the questionnaire maps onto lambda is a product-ethics question.

滑點成本量化智能路由的價值：

Slippage cost quantifies the value of smart routing:

$$\text{Slippage} = \frac{P_{\text{exec}} - P_{\text{arrival}}}{P_{\text{arrival}}} \times 10^4 \; \text{(bps)}$$

## 圖解 Diagrams（除上方 Mindmap 外）

```mermaid
flowchart TD
    A[交易事件流] --> B{異常分數超閾值?}
    B -->|否| C[放行並記錄]
    B -->|是| D[凍結並人工覆核]
    D --> E{確認可疑?}
    E -->|是| F[提交可疑交易報告]
    E -->|否| G[放行並回饋標籤]
    G --> H[模型再訓練]
```

```mermaid
sequenceDiagram
    participant U as 用戶
    participant K as KYC系統
    participant V as 驗證供應商
    participant S as SFC監管
    U->>K: 上傳證件與自拍
    K->>V: OCR與面部比對
    V-->>K: 驗證結果與風險分
    K-->>U: 開戶成功或補件要求
    K->>S: 監管報表自動生成
```

```mermaid
gantt
    title 香港Web3平台AI採用路線圖
    dateFormat YYYY-MM
    section Phase1 基礎
    KYC與監控與客服 :2026-07, 6M
    section Phase2 體驗
    Robo-advisor與情緒 :2027-01, 6M
    section Phase3 進階
    算法交易與合約審計 :2027-07, 6M
    section Phase4 前沿
    預測市場與代理經濟 :2028-01, 6M
```

```mermaid
quadrantChart
    title Use Case影響與難度
    x-axis 低難度 --> 高難度
    y-axis 低影響 --> 高影響
    quadrant-1 先做高影響高難度需規劃
    quadrant-2 立即做
    quadrant-3 擱置
    quadrant-4 快速勝利
    AML-KYC: [0.5, 0.95]
    算法交易: [0.9, 0.9]
    Chatbot: [0.25, 0.55]
    Robo-advisor: [0.55, 0.6]
    合約審計: [0.6, 0.55]
```

```mermaid
stateDiagram-v2
    [*] --> 監控中
    監控中 --> 預警: 異常分數上升
    預警 --> 覆核中: 超過閾值
    覆核中 --> 已放行: 誤報
    覆核中 --> 已攔截: 確認操縱
    已放行 --> 監控中
    已攔截 --> [*]
```

## 中英對照雙語表 Bilingual Glossary

| 中文 | English | 精確定義 / Precise Definition | 本篇用法 / Use Here |
|---|---|---|---|
| 虛擬資產交易平台 | Virtual Asset Trading Platform | 受 SFC 發牌監管的加密資產交易所 | 應用場景 |
| 反洗錢 | AML | 偵測與申報可疑資金流動 | Use Case 1 |
| 認識你的客戶 | KYC | 身份驗證與風險評級 | Use Case 1 |
| 智能投顧 | Robo-advisor | 算法生成個人化投資組合 | Use Case 2 |
| 算法交易 | Algorithmic Trading | 規則與模型自動執行交易 | Use Case 3 |
| 檢索增強生成 | RAG | 以知識庫檢索支撐 LLM 回答 | Use Case 4 |
| 智能合約審計 | Smart Contract Audit | 檢測合約漏洞與風險 | Use Case 5 |
| 滑點 | Slippage | 執行價與到達價之差 | 路由價值 |
| 精確率／召回率 | Precision / Recall | 報警中真陽性比例／真陽性被抓比例 | AML 閾值 |
| 監管沙盒 | Regulatory Sandbox | 受控環境試驗創新產品 | 路線圖 |
| 洗售交易 | Wash Trading | 自買自賣製造假量 | 操縱識別 |
| 幌騙掛單 | Spoofing | 掛假單誤導市場後撤銷 | 操縱識別 |

## 五個核心心智模型 Five Core Mental Models

### 核心心智模型 1：合規先行 Compliance First

牌照是生存條件，AML／KYC 因此排第一而非最賺錢的算法交易。任何 use case 評估先問監管確定性，再問商業價值；次序錯了，公司可能在賺錢前先失去牌照。

The licence is a condition of survival, so AML/KYC ranks first rather than the most profitable algorithmic trading. Any use-case evaluation should ask first about regulatory certainty and only then about commercial value; get the order wrong, and the company may lose its licence before it makes any money.

### 核心心智模型 2：影響乘難度矩陣 Impact-Difficulty Matrix

優先級不是影響排序，而是影響除以難度與風險。Chatbot 影響中等但難度低，是快速勝利；算法交易影響高難度高，需要專門規劃與風控預算。

Priority is not a ranking by impact, but impact divided by difficulty and risk. A chatbot has medium impact but low difficulty, making it a quick win; algorithmic trading has high impact and high difficulty, requiring dedicated planning and a risk-control budget.

### 核心心智模型 3：人機分工 Human-in-the-Loop

AI 做篩選與排序，人做判斷與承擔。AML 高召回加人工覆核、客服機器人加人工升級、審計 AI 加形式化驗證，都是同一分工的變體：機器擴大覆蓋，人保留問責。

AI does the screening and ranking; humans make the judgements and bear the responsibility. High-recall AML plus human review, a customer-service robot plus human escalation, and audit AI plus formal verification are all variants of the same division of labour: machines expand coverage, while humans retain accountability.

### 核心心智模型 4：數據飛輪與偏見飛輪 Data Flywheel

更多用戶帶來更多數據，模型更準，吸引更多用戶——正向飛輪；但標籤偏見也會被飛輪放大。飛輪設計必須內建公平性審計，否則規模越大傷害越大。

More users bring more data, the model becomes more accurate, and that attracts more users — a positive flywheel; but labelling bias is also amplified by the flywheel. Flywheel design must build in fairness auditing, or the larger the scale, the greater the harm.

### 核心心智模型 5：監管沙盒思維 Sandbox Thinking

不確定領域先在沙盒小規模試，帶著數據與監管對話。SFC 沙盒機制讓創新與監管同步學習，比先上線後整改成本低得多。

In uncertain areas, trial first at small scale in the sandbox, and dialogue with the regulator armed with data. The SFC's sandbox mechanism lets innovation and regulation learn in step, at far lower cost than launching first and rectifying afterwards.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：自動化合規 vs 人工判斷

- **立場甲：** 全自動 AML 速度快成本低，人工是瓶頸與不一致來源。
  **Position A:** Fully automated AML is fast and cheap; humans are a bottleneck and a source of inconsistency.
- **立場乙：** 異常的定義依賴情境，純模型會漏掉新型洗錢手法且無法向監管解釋。
  **Position B:** The definition of an anomaly depends on context; a pure model will miss novel money-laundering techniques and cannot explain itself to the regulator.
- **裁決關鍵：** 分層：模型篩選、人工作最終判斷、所有決策留審計軌跡。
  **Key to adjudication:** Layering — the model screens, humans make the final judgement, and every decision leaves an audit trail.

### 根本分歧 2：個人化建議 vs 投資者保護

- **立場甲：** Robo-advisor 讓專業配置平民化，是金融普惠。
  **Position A:** Robo-advisors democratise professional allocation; this is financial inclusion.
- **立場乙：** 問卷映射風險偏好粗糙，熊市時用戶恐慌贖回，建議責任不清。
  **Position B:** The questionnaire's mapping of risk preference is crude; in a bear market users redeem in panic, and responsibility for the advice is unclear.
- **裁決關鍵：** 適當性評估、壓力情境披露、建議邏輯可解釋，三者齊備才上線。
  **Key to adjudication:** Suitability assessment, stress-scenario disclosure, and explainable advice logic — launch only when all three are in place.

### 根本分歧 3：算法交易效率 vs 系統性風險

- **立場甲：** 算法提供流動性、收窄買賣差價、執行有紀律。
  **Position A:** Algorithms provide liquidity, narrow bid–ask spreads, and execute with discipline.
- **立場乙：** 多 agent 同向行為放大波動，閃崩與操縱邊界模糊。
  **Position B:** The same-direction behaviour of multiple agents amplifies volatility, and the boundary between flash crashes and manipulation is blurred.
- **裁決關鍵：** 倉位與速率限制、熔斷機制、策略登記與事後審計。
  **Key to adjudication:** Position and rate limits, circuit-breaker mechanisms, strategy registration, and after-the-fact auditing.

## 十個深度問題 Ten Deep Questions

1. **深度問題 1：AML 準確率 99% 是精確率還是召回率？基率極低時 99% 意味多少誤報？**
   **Deep Question 1: Is the 99% AML accuracy precision or recall? When the base rate is extremely low, how many false alarms does 99% imply?**
   - 思考路徑：用貝葉斯計算低基率下的誤報洪水，理解為何人工覆核不可省。
   Thinking path: use Bayesian calculation to work out the flood of false alarms under a low base rate, and understand why human review cannot be dispensed with.
2. **深度問題 2：面部識別錯誤率的族群差異如何審計？香港 PDPO 對生物特徵有何要求？**
   **Deep Question 2: How should ethnic-group differences in facial-recognition error rates be audited? What does Hong Kong's PDPO require regarding biometric features?**
   - 思考路徑：分群測試、同意與保存期限、替代驗證渠道。
   Thinking path: subgroup testing, consent and retention periods, and alternative verification channels.
3. **深度問題 3：Robo-advisor 的風險問卷如何映射到 lambda？映射錯誤誰負責？**
   **Deep Question 3: How does a robo-advisor's risk questionnaire map onto lambda? Who is responsible if the mapping is wrong?**
   - 思考路徑：追蹤問卷設計文獻與適當性監管要求。
   Thinking path: trace the questionnaire-design literature and the regulatory requirements on suitability.
4. **深度問題 4：OpenClaw 的 ICT 規則與 AI 學習如何分工？規則邊界由誰定？**
   **Deep Question 4: How do OpenClaw's ICT rules and AI learning divide the labour? Who sets the boundaries of the rules?**
   - 思考路徑：規則做風控外框、AI 做參數適應，寫清不可逾越的硬限制。
   Thinking path: rules form the risk-control outer frame and AI adapts the parameters; write down clearly the hard limits that must not be crossed.
5. **深度問題 5：Chatbot 在用戶大額虧損投訴時應如何設計情感與升級路徑？**
   **Deep Question 5: When a user complains about a large loss, how should a chatbot's emotional handling and escalation path be designed?**
   - 思考路徑：情感分析觸發人工、禁止機器人給投資建議的話術邊界。
   Thinking path: sentiment analysis triggers a human handover, and the script boundaries prohibit the robot from giving investment advice.
6. **深度問題 6：AI 合約審計漏掉新型攻擊時，審計報告的責任如何劃分？**
   **Deep Question 6: When an AI contract audit misses a novel attack, how is responsibility under the audit report apportioned?**
   - 思考路徑：免責條款、形式化驗證覆蓋範圍、漏洞賞金補位。
   Thinking path: disclaimer clauses, the coverage of formal verification, and bug bounties filling the gap.
7. **深度問題 7：市場情緒分析用社交媒體數據，操縱者能否反向利用？**
   **Deep Question 7: Market sentiment analysis uses social-media data — can manipulators exploit it in reverse?**
   - 思考路徑：機器人刷情緒、對抗樣本、數據來源可信度加權。
   Thinking path: bots inflating sentiment, adversarial examples, and weighting by the credibility of data sources.
8. **深度問題 8：智能路由最小化滑點與公平對待所有用戶是否衝突？**
   **Deep Question 8: Does smart routing's minimisation of slippage conflict with treating all users fairly?**
   - 思考路徑：訂單優先級、延遲優勢、最佳執行義務。
   Thinking path: order priority, latency advantages, and the duty of best execution.
9. **深度問題 9：Phase 次序若被競爭壓力打亂，先上算法交易後補合規有何後果？**
   **Deep Question 9: If competitive pressure disrupts the phase ordering, what are the consequences of launching algorithmic trading first and patching compliance later?**
   - 思考路徑：牌照風險、監管處分案例、補救成本。
   Thinking path: licence risk, regulatory sanction cases, and the cost of remediation.
10. **深度問題 10：去中心化 AI 與 PDPO 的數據控制者概念如何相容？**
   **Deep Question 10: How can decentralised AI be reconciled with the PDPO's concept of a data controller?**
   - 思考路徑：控制者缺位時的問責真空與沙盒試驗設計。
   Thinking path: the accountability vacuum when the controller is absent, and sandbox trial design.

## Deep Dive 深度專題

### Deep Dive 1：Wash Trading 識別的鏈上方法

自買自賣在鏈上留下地址聚類、資金循環、成交量與獨立地址數背離等痕跡。模型結合圖分析與時間模式識別，但操縱者用多錢包與跨平台分散對抗。偵測是軍備競賽，平台應公開方法論框架而不公開閾值，兼顧威懾與防博弈。

Buying from and selling to oneself leaves on-chain traces such as address clustering, fund cycling, and a divergence between trading volume and the number of independent addresses. Models combine graph analysis with temporal patterns to identify it, but manipulators counter with multiple wallets and dispersion across platforms. Detection is an arms race; a platform should publish its methodological framework but not its thresholds, balancing deterrence against gaming.

### Deep Dive 2：Spoofing 與 Layering 的訂單簿證據

假買單在成交前撤銷、層層掛單製造深度假象，證據在訂單生命週期而非成交記錄。監控系統因此要保存全量訂單事件，儲存與私隱成本隨之上升——合規數據本身需要治理。

Fake buy orders are cancelled before execution, and layer upon layer of orders manufactures an illusion of depth; the evidence lies in the order life cycle rather than in trade records. Monitoring systems must therefore retain the full stream of order events, and storage and privacy costs rise accordingly — compliance data itself needs governance.

### Deep Dive 3：情緒分析的行為金融根基

Shiller (2015) 的敘事經濟學說明價格由故事驅動，NLP 情緒是故事的量化代理。但情緒指標一旦被廣泛交易就會自我失效或被操縱，這是所有另類數據的宿命，Capstone 引用情緒訊號時須討論衰減。

Shiller's (2015) narrative economics shows that prices are driven by stories, and NLP sentiment is a quantitative proxy for those stories. But once a sentiment indicator is widely traded it will defeat itself or be manipulated; this is the fate of all alternative data, and when the Capstone cites sentiment signals it must discuss decay.

### Deep Dive 4：預測性維護與容量規劃

交易平台的宕機在波動日最致命，因為用戶最需要交易時系統最受壓。預測性維護用監控指標預警、容量規劃按極端行情而非平均流量設計，是營運效率分支中最被低估的風險投資。

A trading platform's downtime is most lethal on volatile days, because the system is under the greatest pressure precisely when users most need to trade. Predictive maintenance uses monitoring indicators to warn in advance, and capacity planning is designed for extreme market conditions rather than average traffic; within the operational-efficiency branch, this is the most underestimated risk investment.

### Deep Dive 5：DAO 治理輔助 AI 的邊界

AI 可摘要提案、模擬投票結果、偵測鯨魚異動，但不可代替投票本身，否則去中心化名存實亡。輔助與取代的邊界，是 Phase 3 設計的核心倫理問題。

AI can summarise proposals, simulate voting outcomes, and detect whale movements, but it must not replace voting itself, or decentralisation will exist in name only. The boundary between assisting and replacing is the core ethical question in Phase 3 design.

## 詳解 Detailed Explanations

### 詳解 1：KYC 的 OCR 與活體檢測

證件 OCR 提取欄位、活體檢測防照片攻擊、面部比對確認本人；三步缺一，身份驗證即有缺口。

Document OCR extracts the fields, liveness detection guards against photo attacks, and facial comparison confirms the person themselves; if any of the three steps is missing, identity verification has a gap.

### 詳解 2：異常檢測的閾值治理

閾值調低召回升誤報升，調高相反；閾值變更應有審批與記錄，因為它等於改變合規標準。

Lowering the threshold raises recall and raises false alarms; raising it does the opposite. Threshold changes should be subject to approval and record-keeping, because they amount to changing the compliance standard.

### 詳解 3：監管報表自動化

報表口徑與監管定義對齊、生成過程可重現、異常值自動標記，人工只處理例外。

The reporting definitions align with the regulatory definitions, the generation process is reproducible, outliers are flagged automatically, and humans handle only the exceptions.

### 詳解 4：流動性分析

深度、買賣差價、訂單簿不平衡度決定大單衝擊成本，路由算法據此拆單。

Depth, the bid–ask spread, and order-book imbalance determine the impact cost of a large order, and the routing algorithm splits orders accordingly.

### 詳解 5：情感分析的用途邊界

用於客服升級與產品改進正當，用於針對脆弱用戶推銷高風險產品則越界。

Using it for customer-service escalation and product improvement is legitimate; using it to pitch high-risk products to vulnerable users crosses the line.

### 詳解 6：個人化推薦的適當性

推薦算法若只優化交易量，會把用戶推向高頻高風險；目標函數必須包含適當性約束。

If a recommendation algorithm optimises only trading volume, it will push users towards high frequency and high risk; the objective function must include a suitability constraint.

### 詳解 7：跨境數據與 PDPO

用戶數據出境、供應商雲端位置、監管調閱權，三者在選型時就要寫進合約。

User data leaving the jurisdiction, the location of the vendor's cloud, and the regulator's right of access — all three must be written into the contract at the selection stage.

### 詳解 8：解釋性要求的實作

給監管的解釋、給用戶的解釋、給工程師的解釋是三種粒度，同一模型需三套輸出。

The explanation for the regulator, the explanation for the user, and the explanation for the engineer are three levels of granularity; the same model needs three sets of output.

### 詳解 9：沙盒申請的準備

試驗範圍、用戶保護、退出機制、數據回報計劃，沙盒不是免責區而是受控試驗區。

Trial scope, user protection, exit mechanisms, and a data-reporting plan — the sandbox is not an exemption zone but a controlled trial zone.

### 詳解 10：Mindmap 的版本管理

圖隨路線圖更新而修訂，保留歷史版本才能在 Capstone 中展示決策演化。

The diagram is revised as the roadmap is updated; retaining historical versions is what allows the Capstone to show the evolution of decisions.

## 與 Capstone（AF5944）的連結

OpenClaw AI Trading Agent 對應算法交易 use case；ICT Smart Money Concepts 是規則與 AI 混合的實例；香港 Web3 市場對應 Phase 1–3 路線圖；挑戰與倫理分支對應 Capstone 倫理章節。寫作時以本圖為架構、五大 use case 為證據、優先級矩陣為論證，結構即完整。

The OpenClaw AI Trading Agent corresponds to the algorithmic-trading use case; ICT Smart Money Concepts is an instance of rules mixed with AI; the Hong Kong Web3 market corresponds to the Phase 1–3 roadmap; and the challenges-and-ethics branch corresponds to the Capstone's ethics chapter. In writing, take this diagram as the architecture, the five major use cases as the evidence, and the priority matrix as the argument, and the structure is complete.

## 資源 Resources

SFC https://www.sfc.hk/ ；PCPD https://www.pcpd.org.hk/ ；draw.io https://app.diagrams.net/ ；Miro https://miro.com/ 。

SFC https://www.sfc.hk/ ; PCPD https://www.pcpd.org.hk/ ; draw.io https://app.diagrams.net/ ; Miro https://miro.com/ .

*Reference: 3 個月速成 PolyU MSc 自學計劃 — Week 9 COMP5511 Mindmap（原文 2026 年 6 月）*
