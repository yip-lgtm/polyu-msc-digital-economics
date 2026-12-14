# AI For Everyone 筆記 — Andrew Ng 課程的香港數字經濟版

> Coursera「AI For Everyone」by Andrew Ng | PolyU COMP5511 | Week 09 | 2026 年 6 月原文深化重寫
> Coursera's "AI For Everyone" by Andrew Ng | PolyU COMP5511 | Week 09 | an in-depth rewrite of the original text, June 2026
> 定位：給非工程背景決策者的 AI 素養課；本筆記把四個模組對接到香港銀行、Web3 平台與 AF5944 Capstone。
> Positioning: an AI literacy course for decision-makers without an engineering background; these notes connect the four modules to Hong Kong banks, Web3 platforms, and the AF5944 Capstone.

## 導讀：這門課教的不是寫模型，而是判斷

Andrew Ng 設計 AI For Everyone 的前提是：AI 轉型的瓶頸不在算法，而在組織——管理者不懂 AI 能做什麼、做不到什麼、項目如何推進、社會後果如何處理。四個模組正對應四種判斷：Module 1 概念判斷（AI／ML／DL 分清）、Module 2 項目判斷（五步流程）、Module 3 組織判斷（試點、Build vs Buy、角色）、Module 4 社會判斷（倫理五原則與監管）。讀筆記時每節問自己：這個判斷用在香港 Web3 平台或 OpenClaw 上，結論是什麼？

Andrew Ng designed AI For Everyone on the premise that the bottleneck in AI transformation is not algorithms but the organisation — managers do not understand what AI can do, what it cannot do, how projects should be advanced, or how the social consequences should be handled. The four modules correspond exactly to four kinds of judgement: Module 1, conceptual judgement (telling AI, ML, and DL apart); Module 2, project judgement (the five-step process); Module 3, organisational judgement (pilots, Build vs Buy, and roles); and Module 4, social judgement (the five ethical principles and regulation). As you read these notes, ask yourself at each section: if this judgement were applied to a Hong Kong Web3 platform or to OpenClaw, what would the conclusion be?

## Module 1: What is AI? 什麼是 AI

AI 是機器展示的智能行為總稱；Machine Learning 從數據學習規律；Deep Learning 以多層神經網絡學習表示；Data Science 從數據提取洞見；Generative AI 創造文字、圖像、音樂等新內容。四者是巢狀與交叉關係，不是同義詞：DL 是 ML 的子集，數據科學與 ML 大幅重疊但目標不同（洞見 vs 預測），生成式 AI 是 DL 的應用方向。

AI is the umbrella term for intelligent behaviour displayed by machines; Machine Learning learns patterns from data; Deep Learning learns representations with multi-layer neural networks; Data Science extracts insights from data; and Generative AI creates new content such as text, images, and music. The four stand in nested and overlapping relationships rather than being synonyms: DL is a subset of ML, data science overlaps heavily with ML but has a different goal (insight versus prediction), and generative AI is an application direction of DL.

| 項目 | AI | Machine Learning | Deep Learning |
|---|---|---|---|
| 定義 | 智能行為總稱 | 從數據學習 | 多層神經網絡 |
| 例子 | 專家系統、推薦 | 線性回歸、決策樹 | CNN、RNN、Transformer |
| 數據需求 | 不一定 | 中等 | 大量 |
| 計算力 | 低 | 中 | 高（GPU／TPU） |

三種學習範式：Supervised 監督式以標籤數據預測結果（如垃圾郵件分類）；Unsupervised 非監督式以無標籤數據發現模式（如客戶分群）；Reinforcement 強化學習以試錯最大化獎勵（如 AlphaGo、自動駕駛）。選範式先看有沒有標籤、獎勵能否定義，而不是看哪個最時髦。

There are three learning paradigms: Supervised learning predicts outcomes from labelled data (for example, spam classification); Unsupervised learning discovers patterns in unlabelled data (for example, customer segmentation); and Reinforcement learning maximises rewards through trial and error (for example, AlphaGo and autonomous driving). When choosing a paradigm, look first at whether labels exist and whether a reward can be defined, rather than at which approach is most fashionable.

現實應用遍布金融（信用評分、欺詐檢測、算法交易）、醫療（影像診斷、藥物研發）、零售（推薦、動態定價）、製造（預測性維護、品質控制）、交通（自駕、路線優化）、教育（個人化學習、自動評分）。限制同樣明確：數據飢餓、偏見放大、可解釋性差、邊界情況出錯、訓練成本高。能同時說出應用與限制，才算入門。

Real-world applications span finance (credit scoring, fraud detection, algorithmic trading), healthcare (medical imaging diagnosis, drug discovery), retail (recommendations, dynamic pricing), manufacturing (predictive maintenance, quality control), transport (self-driving, route optimisation), and education (personalised learning, automated grading). The limitations are equally clear: data hunger, amplification of bias, poor interpretability, errors on edge cases, and high training costs. Only when you can state both the applications and the limitations have you crossed the threshold of entry.

## Module 2: Building AI Projects 建造 AI 項目

五步流程：Scoping 界定範圍 → Data 數據 → Modeling 建模 → Deployment 部署 → Maintenance 維護。Scoping 問解決什麼問題、用 AI 是否合適、預期 ROI、替代方案；Data 問來源、質量、標註、私隱合規；Modeling 選算法、做特徵工程、訓練驗證測試、調參；Deployment 上線、A／B 測試、監控、處理異常；Maintenance 處理 model drift、更新數據、重新訓練。

The five-step process runs: Scoping → Data → Modeling → Deployment → Maintenance. Scoping asks what problem is to be solved, whether AI is suitable, what the expected ROI is, and what the alternatives are; Data asks about sources, quality, labelling, and privacy compliance; Modeling selects algorithms, does feature engineering, trains, validates and tests, and tunes parameters; Deployment goes live, runs A/B tests, monitors, and handles anomalies; and Maintenance deals with model drift, updates the data, and retrains.

AI 與傳統軟件的根本差別：邏輯由數據學習而非人工編寫；改進靠改數據重訓練而非改代碼；可解釋性低；邊界情況模糊。管理含義是：AI 項目不能用傳統軟件的規格書驗收，要用數據集與性能指標驗收。

The fundamental difference between AI and traditional software is this: the logic is learned from data rather than written by hand; improvement comes from changing the data and retraining rather than changing code; interpretability is low; and edge cases are fuzzy. The management implication is that an AI project cannot be accepted against a traditional software specification document; it must be accepted against datasets and performance metrics.

常見失敗五因：目標不清晰、數據質量差、期望過高、PoC 成功但部署失敗、維護不足任由 drift。五因中四因是管理問題而非技術問題，印證本課前提。

There are five common causes of failure: unclear objectives, poor data quality, excessive expectations, a successful PoC that fails in deployment, and inadequate maintenance that lets drift run unchecked. Four of the five causes are management problems rather than technical problems, which confirms the premise of this course.

## Module 3: Building AI in Your Company 企業 AI 轉型

試點原則：小規模開始、快速失敗快速學習、選 ROI 清晰的項目、累積成功案例再擴大。Build vs Buy：核心競爭力加有數據有人才選 Build，通用功能非核心求快選 Buy。香港行業成熟度（原文評估）：銀行高（AML、欺詐檢測、信用評分），保險、零售、物流中，政府與醫療低至中。成熟度差異主要由數據積累與監管壓力決定，而非行業智商。

The pilot principles are: start small, fail fast and learn fast, choose projects with a clear ROI, and accumulate success stories before scaling up. On Build vs Buy: choose Build when the capability is a core competence and you have the data and the talent; choose Buy for generic, non-core functions where speed matters. Hong Kong industry maturity (as assessed in the original text): banking is high (AML, fraud detection, credit scoring); insurance, retail, and logistics are medium; government and healthcare are low to medium. Differences in maturity are determined mainly by data accumulation and regulatory pressure, not by an industry's intelligence.

五個角色：Domain Expert 理解問題、Data Engineer 收集處理儲存數據、ML Engineer 訓練部署維護模型、ML Researcher 研究新算法、AI Product Manager 統籌優先級。小團隊可一人多角，但五種職能不可缺席，缺 Domain Expert 的項目最常見也最致命。

The five roles are: the Domain Expert, who understands the problem; the Data Engineer, who collects, processes, and stores data; the ML Engineer, who trains, deploys, and maintains models; the ML Researcher, who researches new algorithms; and the AI Product Manager, who coordinates priorities. In a small team one person can wear several hats, but none of the five functions can be absent; a project missing a Domain Expert is the most common and the most fatal case.

採用障礙：數據孤島、人才短缺、私隱顧慮（PDPO＋GDPR）、監管不明（金融醫療尤甚）、文化阻力（員工怕被取代）。香港政策背景：2017《香港智慧城市藍圖》、2022《創新及科技發展藍圖》、創新及科技基金（ITF）約 HK$200 億、數碼港 AI／Web3 Hub、InnoHK 平台。

Adoption barriers include data silos, talent shortages, privacy concerns (PDPO plus GDPR), unclear regulation (especially in finance and healthcare), and cultural resistance (employees fearing replacement). The Hong Kong policy background comprises the 2017 Hong Kong Smart City Blueprint, the 2022 Hong Kong Innovation and Technology Development Blueprint, the Innovation and Technology Fund (ITF) of about HK$20 billion, the Cyberport AI/Web3 Hub, and the InnoHK platform.

## Module 4: AI and Society AI 與社會

正面影響：生產力提升、新工作、醫療突破、教育個人化；負面：就業取代、私隱侵犯、算法偏見、數字鴻溝。倫理五原則：Fairness 公平、Transparency 透明、Privacy 私隱、Accountability 問責、Safety 安全。與 Week 8 銜接：數據倫理對訓練數據、算法倫理對模型偏見、平台責任對應用責任、Web3 倫理對 AI 加 Crypto。

The positive impacts are productivity gains, new jobs, medical breakthroughs, and personalised education; the negative ones are job displacement, privacy invasion, algorithmic bias, and the digital divide. The five ethical principles are Fairness, Transparency, Privacy, Accountability, and Safety. The link back to Week 8 runs as follows: data ethics maps to training data, algorithmic ethics to model bias, platform responsibility to application responsibility, and Web3 ethics to AI plus Crypto.

香港 Web3 影響：算法交易（ICT Smart Money 加 AI）、AI Trading Agent（OpenClaw 加 Python）、AML／KYC 自動化、Robo-advisor、智能合約審計、DAO 治理。整合案例：Numerai（數據科學家加對沖基金加區塊鏈）、SingularityNET（去中心化 AI 服務市場）、Ocean Protocol（數據代幣化）、Render Network（GPU 渲染去中心化）、Fetch.ai（AI 代理經濟）。

The impact on Hong Kong Web3 includes algorithmic trading (ICT Smart Money plus AI), AI Trading Agents (OpenClaw plus Python), AML/KYC automation, robo-advisors, smart contract auditing, and DAO governance. Integrated cases include Numerai (data scientists plus hedge funds plus blockchain), SingularityNET (a decentralised AI services marketplace), Ocean Protocol (data tokenisation), Render Network (decentralised GPU rendering), and Fetch.ai (an AI agent economy).

EU AI Act 對照香港：不可接受風險禁止（社會評分、實時人臉識別）、高風險嚴格要求（招聘、貸款、執法、醫療）、有限風險披露（ChatBot）、極低風險無要求（垃圾過濾）、罰則最高 €35M 或 7% 營業額；香港暫無統一法規。此對照是 Capstone 監管章節的現成框架。

Setting the EU AI Act against Hong Kong: unacceptable-risk uses are prohibited (social scoring, real-time facial recognition); high-risk uses face strict requirements (recruitment, lending, law enforcement, healthcare); limited-risk uses require disclosure (chatbots); minimal-risk uses have no requirements (spam filtering); and penalties reach up to €35M or 7% of turnover; Hong Kong as yet has no unified legislation. This comparison is a ready-made framework for the Capstone's regulation chapter.

## 學術錨點 Scholars

- **Ng (2018)** AI For Everyone 課程本身及「AI 是新電力」的轉型論述。
  **Ng (2018)** — the AI For Everyone course itself and the transformation argument that "AI is the new electricity."
- **LeCun, Bengio & Hinton (2015)** Nature 深度學習綜述，三位圖靈獎得主的學科宣言。
  **LeCun, Bengio & Hinton (2015)** — the Nature deep learning review, a disciplinary manifesto by the three Turing Award laureates.
- **Vaswani et al. (2017)** Transformer 論文《Attention Is All You Need》，現代 LLM 的架構源頭。
  **Vaswani et al. (2017)** — the Transformer paper "Attention Is All You Need," the architectural origin of modern LLMs.
- **Silver et al. (2016)** AlphaGo Nature 論文，強化學習的里程碑證據。
  **Silver et al. (2016)** — the AlphaGo Nature paper, milestone evidence for reinforcement learning.
- **Acemoglu & Restrepo (2020)** 自動化任務模型，就業影響的經濟學分析。
  **Acemoglu & Restrepo (2020)** — the automation task model, an economic analysis of employment effects.

## 量化框架 Equations

監督式學習的經驗風險最小化：
Empirical risk minimisation in supervised learning:

$$\theta^* = \arg\min_\theta \frac{1}{n} \sum_{i=1}^{n} L(f_\theta(x_i), y_i) + \lambda R(\theta)$$

強化學習的期望回報目標：
The expected-return objective in reinforcement learning:

$$J(\pi) = \mathbb{E}_\pi \left[ \sum_{t=0}^{\infty} \gamma^t r_t \right]$$

Model drift 的分布距離監控（PSI 概念式）：
Monitoring distribution distance for model drift (the PSI in conceptual form):

$$PSI = \sum_i (a_i - e_i) \ln \frac{a_i}{e_i}$$

其中 a 為實際分布、e 為預期分布；PSI 超閾值觸發再訓練，這是 Maintenance 步驟的量化觸發器。

Here a is the actual distribution and e is the expected distribution; when PSI exceeds its threshold it triggers retraining, making it the quantitative trigger for the Maintenance step.

## 圖解 Diagrams

```mermaid
flowchart LR
    A[Scoping 界定] --> B[Data 數據]
    B --> C[Modeling 建模]
    C --> D[Deployment 部署]
    D --> E[Maintenance 維護]
    E -->|drift偵測| B
```

```mermaid
mindmap
  root((AI For Everyone))
    Module1 概念
      AI ML DL
      三種學習
      應用與限制
    Module2 項目
      五步流程
      失敗五因
    Module3 轉型
      試點原則
      Build vs Buy
      五角色
    Module4 社會
      倫理五原則
      EU AI Act
      AI加Web3
```

```mermaid
sequenceDiagram
    participant M as 管理者
    participant D as 領域專家
    participant E as ML工程師
    participant U as 用戶
    M->>D: 界定問題與ROI
    D->>E: 提供數據與標籤定義
    E->>E: 建模與驗證
    E->>U: A/B測試上線
    U-->>E: 行為數據回饋
    E->>M: drift監控報告
```

```mermaid
quadrantChart
    title 香港行業AI成熟度與監管壓力
    x-axis 低監管壓力 --> 高監管壓力
    y-axis 低成熟度 --> 高成熟度
    quadrant-1 監管驅動成熟
    quadrant-2 市場驅動成熟
    quadrant-3 起步階段
    quadrant-4 合規負擔重
    銀行: [0.9, 0.9]
    零售: [0.3, 0.6]
    物流: [0.35, 0.55]
    醫療: [0.8, 0.4]
    政府: [0.6, 0.4]
```

```mermaid
stateDiagram-v2
    [*] --> 試點
    試點 --> 擴大: ROI驗證
    試點 --> 終止: 快速失敗
    擴大 --> 平台化: 累積案例
    平台化 --> 轉型完成
    終止 --> 試點: 換題目
    轉型完成 --> [*]
```

```mermaid
gantt
    title 香港AI政策里程碑
    dateFormat YYYY
    section 政策
    智慧城市藍圖 :2017, 1y
    創新及科技發展藍圖 :2022, 1y
    section 生態
    數碼港AI-Web3 Hub :2023, 2y
    InnoHK平台擴展 :2024, 2y
```

## 中英對照雙語表 Bilingual Glossary

| 中文 | English | 精確定義 / Precise Definition | 本篇用法 / Use Here |
|---|---|---|---|
| 人工智能 | Artificial Intelligence (AI) | 機器展示的智能行為總稱 | Module 1 |
| 機器學習 | Machine Learning (ML) | 從數據學習規律的方法 | Module 1 |
| 深度學習 | Deep Learning (DL) | 多層神經網絡學習表示 | Module 1 |
| 生成式人工智能 | Generative AI | 創造文字圖像等新內容 | Module 1 |
| 監督式學習 | Supervised Learning | 以標籤數據學習預測 | 三範式 |
| 強化學習 | Reinforcement Learning | 試錯最大化累積獎勵 | 三範式 |
| 界定範圍 | Scoping | 定義問題與成功標準 | 五步流程 |
| 模型漂移 | Model Drift | 數據分布變化使性能衰減 | 維護步驟 |
| 試點項目 | Pilot Project | 小規模驗證價值的項目 | 轉型策略 |
| 自建或外購 | Build vs Buy | 核心自建通用外購的決策 | 轉型策略 |
| 可解釋人工智能 | Explainable AI (XAI) | 決策理由可理解可申訴 | 倫理原則 |
| 反洗錢／認識客戶 | AML / KYC | 合規監控與身份驗證 | Web3 應用 |

## 五個核心心智模型 Five Core Mental Models

### 核心心智模型 1：AI 是新電力 AI as Electricity

Ng 的核心比喻：電力改變每個行業不是靠電力公司，而是靠每個行業學會用電；AI 同理，價值在應用層而不在模型層。管理者任務是找用電場景，不是發明發電機。

Ng's core metaphor is that electricity changed every industry not through power companies but through every industry learning to use electricity; AI is the same, with the value lying in the application layer rather than the model layer. The manager's task is to find scenarios for using the power, not to invent the generator.

### 核心心智模型 2：數據是規格書 Data as Specification

傳統軟件用規格書定義行為，AI 用數據集定義行為。標籤定義含糊，模型行為必然含糊；驗收 AI 項目先驗收數據與指標。

Traditional software defines behaviour with a specification document, whereas AI defines behaviour with a dataset. If the label definitions are vague, the model's behaviour will inevitably be vague; when accepting an AI project, accept the data and the metrics first.

### 核心心智模型 3：試點飛輪 Pilot Flywheel

小試點成功帶來信譽、數據、人才與預算，支撐更大項目；失敗成本低且學習快。跳過試點直接大轉型，是把所有風險押在未驗證假設上。

A successful small pilot brings credibility, data, talent, and budget that support larger projects; the cost of failure is low and the learning is fast. Skipping the pilot and going straight to a large transformation means staking all the risk on unverified assumptions.

### 核心心智模型 4：Build vs Buy 邊界 Core vs Commodity

核心競爭力自建、通用功能外購。判斷標準是：這個能力若被競爭對手買到，我們是否失去優勢？不會失去的就買，會失去的才建。

Build core competences in-house and buy generic functions externally. The test is: if a competitor could buy this capability, would we lose our advantage? Buy what would not cost us that advantage; build only what would.

### 核心心智模型 5：倫理是設計約束 Ethics as Constraint

公平、透明、私隱、問責、安全不是上線後檢查表，而是 Scoping 階段就寫入的約束；事後補倫理的成本是事前設計的數倍。

Fairness, transparency, privacy, accountability, and safety are not a post-launch checklist but constraints written in at the Scoping stage; the cost of bolting ethics on afterwards is several times the cost of designing it in beforehand.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：通用智能將至 vs 窄 AI 為主

- **立場甲：** AGI 派：規模擴大將自然湧現通用能力，規劃應以此為前提。
  **Position A:** the AGI camp — scaling up will naturally give rise to general capabilities, and planning should proceed on that premise.
- **立場乙：** 窄 AI 派：每個應用仍需專門數據與驗證，通用宣稱多為行銷。
  **Position B:** the narrow-AI camp — every application still needs its own dedicated data and validation, and claims of generality are mostly marketing.
- **裁決關鍵：** 以可驗證性能為準：預算投在已證明的窄應用，對通用能力保持期權而非押注。
  **The deciding criterion:** go by verifiable performance — invest the budget in proven narrow applications, and hold an option on general capability rather than placing a bet on it.

### 根本分歧 2：自動化消滅工作 vs 重組任務

- **立場甲：** 取代派：AI 直接消滅職業，就業淨損失。
  **Position A:** the displacement camp — AI directly eliminates occupations, producing a net loss of employment.
- **立場乙：** 任務派（Acemoglu & Restrepo 2020）：任務被自動化、職業被重組，新任務同時誕生。
  **Position B:** the task camp (Acemoglu & Restrepo 2020) — tasks are automated and occupations are reorganised, while new tasks are born at the same time.
- **裁決關鍵：** 看任務結構而非職業名稱，政策投在轉換支援與新任務培育。
  **The deciding criterion:** look at task structure rather than occupational titles, and invest policy in transition support and the cultivation of new tasks.

### 根本分歧 3：監管先行 vs 創新先行

- **立場甲：** EU 模式：先立法分級，創新在框架內進行。
  **Position A:** the EU model — legislate and classify by risk first, and let innovation proceed within the framework.
- **立場乙：** 香港模式：先發展後補框架，以牌照與沙盒漸進監管。
  **Position B:** the Hong Kong model — develop first and fill in the framework afterwards, regulating progressively through licences and sandboxes.
- **裁決關鍵：** 按風險分：高風險領域監管先行，低風險領域創新先行，EU 分級思想可借用。
  **The deciding criterion:** split by risk — regulation first in high-risk areas, innovation first in low-risk areas; the EU's tiered thinking can be borrowed.

## 十個深度問題 Ten Deep Questions

1. **深度問題 1：生成式 AI 出現後，AI／ML／DL 巢狀圖需要如何修訂？**
   **Deep Question 1: After the arrival of generative AI, how should the nested AI/ML/DL diagram be revised?**
   - 思考路徑：把生成式定位為 DL 應用方向，討論基礎模型對分類的衝擊。
     Thinking path: position generative AI as an application direction of DL, and discuss the impact of foundation models on the classification.
2. **深度問題 2：監督式標籤由誰定義？標籤定義中的價值判斷如何審計？**
   **Deep Question 2: Who defines supervised labels, and how are the value judgements inside label definitions audited?**
   - 思考路徑：以貸款違約、內容違規標籤為例追溯定義權。
     Thinking path: trace the power to define labels using loan default and content-violation labels as examples.
3. **深度問題 3：Scoping 階段如何判斷問題不適合用 AI？**
   **Deep Question 3: At the Scoping stage, how do you judge that a problem is not suited to AI?**
   - 思考路徑：規則可解、數據不足、錯誤代價不可逆三種否決情形。
     Thinking path: three veto situations — the problem is solvable by rules, the data are insufficient, or the cost of error is irreversible.
4. **深度問題 4：PoC 成功但部署失敗的典型原因有哪些？**
   **Deep Question 4: What are the typical reasons a PoC succeeds but deployment fails?**
   - 思考路徑：數據分布差異、延遲、整合、用戶信任逐項拆。
     Thinking path: unpack, item by item, differences in data distribution, latency, integration, and user trust.
5. **深度問題 5：Model drift 分哪幾類？PSI 閾值如何設定？**
   **Deep Question 5: Into what categories does model drift fall, and how should PSI thresholds be set?**
   - 思考路徑：協變量漂移、概念漂移、標籤漂移與監控設計。
     Thinking path: covariate drift, concept drift, label drift, and the design of monitoring.
6. **深度問題 6：香港銀行 AI 成熟度高是數據、監管還是競爭驅動？**
   **Deep Question 6: Is the high AI maturity of Hong Kong banks driven by data, regulation, or competition?**
   - 思考路徑：三因素權重與其他行業對照。
     Thinking path: weigh the three factors and compare them against other industries.
7. **深度問題 7：五角色在三人初創如何兼任而不缺職能？**
   **Deep Question 7: How can the five roles be combined in a three-person startup without any function going missing?**
   - 思考路徑：職能清單對照人頭，指出不可兼任的制衡組合。
     Thinking path: set the function list against the headcount, and identify the check-and-balance combinations that must not be combined in one person.
8. **深度問題 8：數據孤島是技術問題還是激勵問題？**
   **Deep Question 8: Are data silos a technical problem or an incentive problem?**
   - 思考路徑：部門 KPI 與數據共享收益的錯位分析。
     Thinking path: analyse the misalignment between departmental KPIs and the benefits of sharing data.
9. **深度問題 9：倫理五原則衝突時如何排序？透明與私隱衝突的解法？**
   **Deep Question 9: When the five ethical principles conflict, how should they be ranked, and how is a conflict between transparency and privacy resolved?**
   - 思考路徑：分層透明、差分私隱等制度化解法。
     Thinking path: institutional solutions such as layered transparency and differential privacy.
10. **深度問題 10：Numerai 等 AI 加 Web3 案例的真實價值與代幣敘事如何分離？**
   **Deep Question 10: How can the real value of AI-plus-Web3 cases such as Numerai be separated from the token narrative?**
   - 思考路徑：收入來源、用戶留存、代幣必要性三問。
     Thinking path: three questions — the source of revenue, user retention, and whether the token is necessary.

## Deep Dive 深度專題

### Deep Dive 1：Transformer 為何改變一切

Vaswani et al. (2017) 的注意力機制讓模型並行處理長序列，規模擴大後湧現語言能力，LLM、RAG 客服、代碼審計全部源於此。理解注意力即理解現代生成式 AI 的能力與幻覺同源：它優化似真續寫而非事實查核。

The attention mechanism of Vaswani et al. (2017) lets models process long sequences in parallel, and at scale language capability emerges from it; LLMs, RAG customer service, and code auditing all originate here. To understand attention is to understand that the capability and the hallucinations of modern generative AI share a source: it optimises for plausible continuation rather than fact-checking.

### Deep Dive 2：AlphaGo 與強化學習的適用邊界

Silver et al. (2016) 證明在規則清晰、獎勵明確、可無限自我對弈的環境，強化學習可超越人類。現實商業環境三條件皆缺，故強化學習在交易與投顧的應用必須加硬風控外框，OpenClaw 設計正是此課。

Silver et al. (2016) proved that in environments with clear rules, explicit rewards, and unlimited self-play, reinforcement learning can surpass humans. Real commercial environments lack all three conditions, so applying reinforcement learning in trading and investment advice requires a hard risk-control outer frame; the design of OpenClaw is exactly this lesson.

### Deep Dive 3：數據標註的隱形勞動

標籤背後是大量人工判斷，質量、一致性、標註者偏見直接進入模型。Data 步驟的預算與倫理審查應包含標註勞動條件，這是常被忽略的 S 支柱議題。

Behind the labels lies a large amount of human judgement, and its quality, consistency, and annotator bias pass directly into the model. The budget and ethics review for the Data step should include annotators' labour conditions, an often-overlooked issue under the S pillar.

### Deep Dive 4：A／B 測試在 AI 部署的特殊性

AI 系統會學習用戶反應，用戶也會適應系統，實驗組與對照組互相污染。部署監控需同時看性能指標與行為改變，短期指標上升可能掩蓋長期信任流失。

AI systems learn from user reactions, and users also adapt to the system, so the experimental and control groups contaminate each other. Deployment monitoring must watch both performance metrics and behavioural change; a short-term rise in the metrics may conceal a long-term loss of trust.

### Deep Dive 5：香港 AI 政策的執行落差

藍圖與基金是投入，成熟度是產出；政府與醫療低至中成熟度說明採購、數據共享、人才三瓶頸未解。Capstone 引用政策時應區分宣佈與落地證據。

Blueprints and funds are inputs, whereas maturity is the output; the low-to-medium maturity of government and healthcare shows that the three bottlenecks of procurement, data sharing, and talent remain unresolved. When citing policy in the Capstone, distinguish announcements from evidence of implementation.

## 詳解 Detailed Explanations

### 詳解 1：專家系統的教訓

規則型 AI 在窄領域可靠但維護昂貴、邊界脆弱；今日規則加 AI 混合架構是吸收教訓後的回歸。

Rule-based AI is reliable in narrow domains but expensive to maintain and fragile at the boundaries; today's hybrid rule-plus-AI architectures are a return that has absorbed that lesson.

### 詳解 2：特徵工程的地位變化

DL 減少手工特徵，但金融等表格數據領域特徵工程仍是性能關鍵，不可一概而論。

DL reduces hand-crafted features, but in tabular-data domains such as finance, feature engineering remains the key to performance, so no blanket generalisation holds.

### 詳解 3：訓練驗證測試三分

測試集只用於最終評估，反覆調參看測試等於作弊；紀律是性能宣稱可信的前提。

The test set is used only for final evaluation; repeatedly tuning parameters while watching the test set is cheating, and discipline is the precondition for performance claims to be credible.

### 詳解 4：ROI 估算的陷阱

只算節省人力不算數據、維護、合規成本，ROI 系統性高估；全成本核算是 Scoping 必修。

Counting only saved labour while ignoring data, maintenance, and compliance costs systematically overstates ROI; full-cost accounting is compulsory at Scoping.

### 詳解 5：人才短缺的應對

培養內部領域專家加外購通用能力，往往比搶 ML 研究員更可行；五角色不必全職。

Cultivating internal domain experts and buying in generic capability is often more feasible than competing for ML researchers; the five roles need not all be full-time.

### 詳解 6：文化阻力的處理

讓員工參與試點設計、公開自動化邊界、把節省時間投向高價值任務，阻力多源於不確定而非懶惰。

Let employees take part in designing the pilot, make the boundaries of automation public, and direct the time saved towards higher-value tasks; resistance mostly stems from uncertainty rather than laziness.

### 詳解 7：私隱合規的設計點

收集最小化、用途限定、保存期限、用戶權利，四點在 Data 步驟寫明而非上線前補。

Data minimisation in collection, limitation of purpose, retention periods, and user rights: these four points should be written down at the Data step rather than patched in before launch.

### 詳解 8：公平性審計實作

分群性能報告、閾值影響分析、申訴渠道，三件套構成最低審計標準。

Segmented performance reports, threshold impact analysis, and an appeals channel: this trio constitutes the minimum audit standard.

### 詳解 9：生成內容披露

有限風險類別要求披露 AI 生成，客服與行銷內容應主動標示以維護信任。

The limited-risk category requires disclosure of AI generation, so customer-service and marketing content should be proactively labelled to maintain trust.

### 詳解 10：課程與 Capstone 銜接

Module 2 五步對 OpenClaw 開發流程、Module 4 五原則對倫理章節、EU 對照對監管章節。

The five steps of Module 2 map to the OpenClaw development process, the five principles of Module 4 to the ethics chapter, and the EU comparison to the regulation chapter.

## Capstone Paper 連結（AF5944）

AI 加 Trading 是 OpenClaw 的技術基礎；AI 倫理是其透明與公平論證；AI 加 Web3 是香港市場案例；AI 政策是香港對 EU 監管對比；AI 採用障礙是香港 Web3 公司挑戰。五條連結對應 Capstone 五個章節的理論支撐。

AI plus Trading is OpenClaw's technical foundation; AI ethics supplies its transparency and fairness arguments; AI plus Web3 provides the Hong Kong market cases; AI policy is the Hong Kong-versus-EU regulatory comparison; and AI adoption barriers are the challenges facing Hong Kong Web3 companies. These five links correspond to the theoretical support for the Capstone's five chapters.

## 必記關鍵詞

AI／ML／DL、Supervised／Unsupervised／Reinforcement、Scoping／Data／Modeling／Deployment／Maintenance、Algorithmic Bias／Fairness、Explainable AI (XAI)、AML／KYC、Generative AI／LLM、EU AI Act、DAO 加 AI、ICT Smart Money 加 AI、Model Drift。

AI/ML/DL, Supervised/Unsupervised/Reinforcement, Scoping/Data/Modeling/Deployment/Maintenance, Algorithmic Bias/Fairness, Explainable AI (XAI), AML/KYC, Generative AI/LLM, the EU AI Act, DAO plus AI, ICT Smart Money plus AI, and Model Drift.

## 資源 Resources

Coursera AI For Everyone https://www.coursera.org/learn/ai-for-everyone ；Andrew Ng https://www.andrewng.org/ ；DeepLearning.AI https://www.deeplearning.ai/ ；HK AI Lab https://www.hkailab.com/ 。

Coursera AI For Everyone https://www.coursera.org/learn/ai-for-everyone; Andrew Ng https://www.andrewng.org/; DeepLearning.AI https://www.deeplearning.ai/; HK AI Lab https://www.hkailab.com/.

*Reference: 3 個月速成 PolyU MSc 自學計劃 — Week 9 COMP5511*

*Reference: the 3-month accelerated PolyU MSc self-study plan — Week 9 COMP5511*

## 附錄：自測清單 Self-Test

- 能否分清 AI、ML、DL、數據科學、生成式 AI？
  Can you tell AI, ML, DL, data science, and generative AI apart?
- 能否按標籤與獎勵條件選學習範式？
  Can you choose a learning paradigm according to the label and reward conditions?
- 能否默寫五步流程並指出每步的驗收標準？
  Can you write out the five-step process from memory and state the acceptance criteria for each step?
- 能否解釋 PoC 成功但部署失敗的三個原因？
  Can you explain three reasons why a PoC can succeed while deployment fails?
- 能否用 Build vs Buy 邊界判斷一個能力？
  Can you use the Build vs Buy boundary to judge a capability?
- 能否列出五角色並指出缺席後果？
  Can you list the five roles and state the consequences of any one being absent?
- 能否說出倫理五原則與一個衝突解法？
  Can you name the five ethical principles and one way of resolving a conflict between them?
- 能否對照 EU AI Act 四級風險與香港現況？
  Can you set the EU AI Act's four risk tiers against Hong Kong's current situation?
- 能否把五步流程映射到 OpenClaw 開發？
  Can you map the five-step process onto OpenClaw development?
- 能否區分政策宣佈與落地證據？
  Can you distinguish a policy announcement from evidence of implementation?
