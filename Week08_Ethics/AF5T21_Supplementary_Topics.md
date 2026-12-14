# AF5T21 補充主題：ESG、AI 倫理與 Web3 倫理 — 數字經濟的責任架構

> PolyU MSc | Week 08 Ethics | AF5T21 Supplementary Topics（2026 年 6 月版原文深化重寫）
> PolyU MSc | Week 08 Ethics | AF5T21 Supplementary Topics (a deepened rewrite of the June 2026 original).
> 定位：把 ESG、AI 倫理、Web3 倫理放在同一張責任地圖上，服務 AF5944 Capstone（ICT Smart Money Concepts、OpenClaw AI Trading Agent、香港 Web3 市場）。
> Positioning: ESG, AI ethics and Web3 ethics are placed on a single map of responsibility, in service of the AF5944 Capstone (ICT Smart Money Concepts, the OpenClaw AI Trading Agent, and Hong Kong's Web3 market).

## 導讀：為什麼三個主題必須一起學

初學者常把 ESG 當披露清單、AI 倫理當原則海報、Web3 倫理當騙案新聞。三者其實共享同一結構：**技術把決策權、風險與收益重新分配，而舊制度未及時重新分配責任**。數據中心用電把氣候成本外部化給公眾（E）；招聘模型把歷史歧視包裝成客觀分數（S）；DAO 把治理權按持幣量分配卻宣稱民主（G）。看懂「誰得益、誰承擔、誰能申訴、誰能改變規則」四問，就能跨主題遷移判斷。

Beginners often treat ESG as a disclosure checklist, AI ethics as a poster of principles, and Web3 ethics as news about scams. In fact, the three share one structure: **technology reallocates decision rights, risks and rewards, while older institutions have not yet reallocated responsibility in time**. Data-centre electricity externalises climate costs onto the public (E); hiring models dress historical discrimination up as objective scores (S); and DAOs allocate governing power by token holdings while claiming to be democratic (G). Once you can ask who benefits, who bears the burden, who can appeal, and who can change the rules, you can carry that judgement across topics.

原文事實骨架完整保留：全球數據中心約佔全球用電 1–2%、大型模型訓練可產生數百噸 CO₂、港交所自 2018 年起要求上市公司 ESG 披露、EU AI Act 四級風險與最高 €35M 或全球營業額 7% 罰則、香港 VASP 牌照 2023 年生效、穩定幣條例 2025 年生效、現貨 ETF 2024 年獲批、Bitcoin 年用電約 200 TWh 量級、Ethereum 轉 PoS 後能耗下降約 99.95%。這些數字會隨年份與統計口徑變動，引用時必須註明年份與邊界，不能把量級當精確常數。

The factual skeleton of the original is preserved in full: data centres worldwide account for roughly 1–2% of global electricity use, training a large model can produce hundreds of tonnes of CO₂, HKEX has required listed companies to disclose ESG information since 2018, the EU AI Act has four risk tiers with penalties of up to €35M or 7% of global turnover, Hong Kong's VASP licensing took effect in 2023, the stablecoin ordinance took effect in 2025, spot ETFs were approved in 2024, Bitcoin's annual electricity use is on the order of 200 TWh, and Ethereum's energy consumption fell by about 99.95% after its move to PoS. These figures shift with the year and the statistical boundary, so citations must state the year and scope; an order of magnitude must not be treated as an exact constant.

## 第一部分 ESG：從 CSR 善意到可審計的責任

### E 環境：數字經濟的物理底座
雲端與 AI 不是無重量的。數據中心用電、冷卻用水、GPU 製造與報廢、加密挖礦設備的電子廢棄物，構成完整的生命週期足跡。Algorand、Cardano 等以低能耗共識自居的鏈說明共識機制是設計選擇而非宿命；但「碳中和區塊鏈」必須追問：是真減排、購綠電憑證、還是買碳信用抵銷？三者的可信度完全不同。AI 訓練碳排更要分開訓練與推理：一次訓練數百噸的敘事醒目，但千萬用戶每日推理的累積往往更大。

Cloud computing and AI are not weightless. Data-centre electricity, cooling water, GPU manufacturing and disposal, and e-waste from crypto-mining equipment together form a complete life-cycle footprint. Chains such as Algorand and Cardano, which present themselves as low-energy-consensus systems, show that a consensus mechanism is a design choice rather than destiny; yet any claim of a “carbon-neutral blockchain” must be pressed on whether it rests on genuine emissions cuts, purchases of green-electricity certificates, or carbon-credit offsets, because the credibility of the three differs completely. AI carbon emissions also need training and inference separated: the story of hundreds of tonnes from one training run is striking, but the accumulated daily inference of tens of millions of users is often larger.

### S 社會：算法與平台如何分配機會
招聘、貸款、醫療 AI 的偏見直接決定誰得到工作、信貸與治療；外送員與司機等平台工作者缺乏社保與最低工資保障，是把需求波動風險轉嫁給個人的商業模式；老年人、貧困戶、偏遠地區的數字鴻溝決定誰能使用公共服務；假新聞、仇恨言論與深度偽造則侵蝕共同事實基礎。S 不是慈善，而是產品設計對機會分配的後果。

Bias in hiring, lending and medical AI directly decides who gets a job, credit and treatment; platform workers such as delivery riders and drivers lack social-security and minimum-wage protection, in a business model that shifts the risk of fluctuating demand onto individuals; the digital divide affecting older people, low-income households and remote areas decides who can use public services; and fake news, hate speech and deepfakes erode the shared basis of fact. S is not charity, but the consequence of product design for the distribution of opportunity.

### G 管治：誰監督監督者
數據治理、算法透明度（黑盒 vs 白盒）、平台自我優待與扼殺式收購、董事會對 AI 與網絡安全風險的監督，決定 E 與 S 的承諾是否可信。沒有 G，E 與 S 只是行銷文案。港交所 ESG 披露、數碼港對初創的 ESG 評估、政府綠色債券，都是把管治外部化的香港實踐。

Data governance, algorithmic transparency (black box versus white box), platform self-preferencing and killer acquisitions, and board oversight of AI and cybersecurity risks determine whether E and S commitments are credible. Without G, E and S are merely marketing copy. HKEX ESG disclosure, Cyberport's ESG assessments of start-ups, and government green bonds are all Hong Kong practices that externalise governance.

### ESG 與 CSR 的本質差別
CSR 範圍廣、自願、質性、偏影響力投資敘事；ESG 把環境、社會、管治拆成可量化指標、上市公司強制披露、第三方評級、機構投資者必看。差別不在善意多寡，而在**可比性與可問責性**：CSR 回答「我們做了什麼好事」，ESG 回答「我們的風險與影響能否被外部驗證」。

CSR is broad in scope, voluntary and qualitative, leaning towards narratives of impact investing; ESG breaks environment, society and governance into quantifiable indicators, mandatory disclosure by listed companies, third-party ratings, and material that institutional investors must examine. The difference lies not in how much goodwill there is, but in **comparability and accountability**: CSR answers “what good have we done?”, whereas ESG answers “can our risks and impacts be verified from outside?”.

## 第二部分 AI 倫理五大議題

1. **算法偏見 Algorithmic Bias**：模型放大既有社會偏見——招聘歧視女性、貸款歧視少數族裔、推薦助長假新聞。解法是多元訓練數據、公平性審計、多學科團隊，但三者都不能代替「這個決策應否自動化」的先行判斷。
   **Algorithmic Bias**: models amplify existing social prejudice — hiring that discriminates against women, lending that discriminates against ethnic minorities, and recommendations that fuel fake news. The remedies are diverse training data, fairness audits and multidisciplinary teams, but none of the three can substitute for the prior judgement of whether the decision should be automated at all.
2. **透明與可解釋 Transparency & Explainability**：「為什麼我被拒絕貸款？」GDPR 對自動決策的解釋要求、Explainable AI、Model Cards、Datasheets，都是把黑箱打開到可申訴程度的工具。
   **Transparency & Explainability**: “Why was my loan refused?” The GDPR's explanation requirements for automated decisions, Explainable AI, Model Cards and Datasheets are all tools for opening the black box far enough to allow an appeal.
3. **問責 Accountability**：Tesla Autopilot、Uber 自駕致命事故追問開發者、部署者、使用者、監管者誰負責。沒有事前寫明的責任鏈，事後只剩互相推諉；保險機制是把責任定價的手段。
   **Accountability**: Tesla Autopilot and Uber's fatal self-driving accident raise the question of whether the developer, the deployer, the user or the regulator is responsible. Without a chain of responsibility written down in advance, all that remains afterwards is mutual blame-shifting; insurance mechanisms are a means of putting a price on responsibility.
4. **就業取代 Job Displacement**：原文估計 30–40% 工作可能被自動化。再培訓責任由政府、企業、個人分擔，終身學習與 UBI（全民基本收入）是光譜兩端的回應。
   **Job Displacement**: the original estimates that 30–40% of jobs could be automated. Responsibility for retraining is shared by government, firms and individuals, while lifelong learning and UBI (universal basic income) are responses at opposite ends of the spectrum.
5. **私隱 Privacy**：訓練需要大量數據，與 PDPO／GDPR 衝突；聯邦學習讓數據不出本地、差分私隱在統計上模糊個體，是「可用不可見」的技術路線。
   **Privacy**: training needs large amounts of data, which conflicts with the PDPO and the GDPR; federated learning keeps data local and differential privacy blurs individuals statistically, forming a technical route that is “usable without being visible”.

香港視角：政府推動智慧城市、醫療與金融 AI，但尚無全面 AI 倫理統一法規；參考 EU AI Act 風險分類——不可接受（社會評分、實時人臉識別）、高風險（招聘、貸款、執法、醫療）、有限風險（聊天機器人、生成內容需披露）、極低風險（垃圾郵件過濾）——是目前最可操作的借鏡。EU 已立法並由歐盟 AI Office 執行，香港由創新及科技局統籌但暫無統一罰則，這個落差本身就是 Capstone 可研究的監管競爭議題。

From Hong Kong's perspective, the government promotes smart-city, medical and financial AI, but there is as yet no comprehensive, unified AI-ethics law; the EU AI Act's risk classification — unacceptable (social scoring, real-time facial recognition), high risk (hiring, lending, law enforcement, healthcare), limited risk (chatbots and generated content requiring disclosure), and minimal risk (spam filtering) — is currently the most workable reference. The EU has legislated and enforces through the European AI Office, while Hong Kong's Innovation and Technology Bureau coordinates without a unified penalty regime for now, and that gap is itself a regulatory-competition topic the Capstone can study.

## 第三部分 Web3 倫理五大議題

1. **投資者保護**：散戶與機構資訊不對等、加密貨幣高波動、PlusToken 與 FTX 等騙案與倒閉、rug pull 與不透明白皮書；解法是 KYC、適當性評估、投資者教育。
   **Investor protection**: information asymmetry between retail and institutional investors, highly volatile cryptocurrencies, scams and collapses such as PlusToken and FTX, rug pulls and opaque white papers; the remedies are KYC, suitability assessments and investor education.
2. **市場操縱**：Pump and Dump、Wash Trading（自買自賣造假量）、Spoofing（假買單）；鏈上分析與 RegTech 是對應的偵測工具。
   **Market manipulation**: pump and dump schemes, wash trading (buying from and selling to oneself to fabricate volume), and spoofing (fake buy orders); on-chain analytics and RegTech are the corresponding detection tools.
3. **DAO 治理**：一幣一票 vs 一人一票、鯨魚操縱、治理攻擊；The DAO 2016 與 Compound 提案攻擊是經典案例；二次方投票、委託投票、時間鎖是緩解設計。
   **DAO governance**: one coin, one vote versus one person, one vote, whale manipulation, and governance attacks; The DAO in 2016 and the Compound proposal attack are classic cases, while quadratic voting, delegated voting and timelocks are mitigating designs.
4. **智能合約風險**：The DAO 2016、Parity Wallet 2017、Poly Network 2021 說明「代碼即法律」在代碼有漏洞時等於「漏洞即法律」；形式化驗證、漏洞賞金、保險是三層防線。
   **Smart-contract risk**: The DAO (2016), Parity Wallet (2017) and Poly Network (2021) show that “code is law” becomes “the vulnerability is law” when the code contains flaws; formal verification, bug bounties and insurance form three lines of defence.
5. **環境影響**：PoW 高能耗 vs PoS 低能耗；轉 PoS、再生能源、碳信用是原文給出的路徑，但要區分真減排與抵銷敘事。
   **Environmental impact**: high-energy PoW versus low-energy PoS; moving to PoS, renewable energy and carbon credits are the paths given in the original, but genuine emissions reductions must be distinguished from offset narratives.

深層張力有四：去中心化是否等於無人負責；金融普惠（服務約 14 億無銀行戶口人口的正方論述）vs 投機賭場（散戶高虧損率的反方證據，原文引 Diem 研究指約五成散戶虧損）；匿名私隱權 vs 反洗錢；創新自由 vs 弱勢保護。香港的回答是漸進式牌照化：SFC VASP 牌照（2023）、現貨 ETF（2024）、穩定幣條例（2025）、沙盒試點、零售適當性評估與風險聲明——不是禁止，也不是放任，而是把活動拉進可監管邊界。

There are four deeper tensions: whether decentralisation means nobody is responsible; financial inclusion (the affirmative argument of serving roughly 1.4 billion people without bank accounts) versus a speculative casino (the opposing evidence of high retail loss rates, with the original citing Diem research indicating that about half of retail investors lose money); anonymous privacy rights versus anti-money-laundering; and freedom to innovate versus protection of the vulnerable. Hong Kong's answer is gradual licensing: SFC VASP licences (2023), spot ETFs (2024), the stablecoin ordinance (2025), sandbox pilots, and retail suitability assessments with risk statements — neither prohibition nor laissez-faire, but bringing the activity inside a regulable boundary.

## 第四部分 整合：AI × Web3 × ESG

AI 優化能源效率與智能電網（E）、預測社會風險與公平性審計（S）、監察合規與檢測欺詐（G）；Web3 提供碳信用代幣化與綠色債券（E）、去中心化金融包容（S）、DAO 治理透明（G）；兩者結合出現智能合約 AI 審計、去中心化 AI（數據、模型、治理三去中心化）、AI 預測市場。整合的倫理要點是：**兩個不透明系統疊加不會自動變透明**，AI 審計 DAO、DAO 治理 AI 都需要獨立的驗證層。

AI optimises energy efficiency and smart grids (E), predicts social risks and audits fairness (S), and monitors compliance and detects fraud (G); Web3 provides carbon-credit tokenisation and green bonds (E), decentralised financial inclusion (S), and transparent DAO governance (G); combining the two yields AI audits of smart contracts, decentralised AI (decentralising data, models and governance), and AI prediction markets. The ethical point of integration is that **stacking two opaque systems does not automatically produce transparency**, and both AI auditing DAOs and DAOs governing AI require an independent verification layer.

## 學術錨點 Scholars

- **Freeman (1984)**《Strategic Management: A Stakeholder Approach》提出利益相關者理論，是 ESG 與 Web3 中立平衡立場的理論源頭。
  **Freeman (1984)**, in *Strategic Management: A Stakeholder Approach*, proposed stakeholder theory, the theoretical source of the neutral, balancing stance in ESG and Web3.
- **Friedman (1970)**「企業的社會責任就是增加利潤」是 CSR／ESG 辯論的對立極，至今仍是股東至上論的經典文本。
  **Friedman (1970)** — “the social responsibility of business is to increase its profits” — is the opposite pole of the CSR/ESG debate and remains the classic text of shareholder primacy.
- **Rawls (1971)**《A Theory of Justice》正義論支撐「保護弱勢」的監管立場與差異原則。
  **Rawls (1971)**, in *A Theory of Justice*, supports the regulatory stance of protecting the vulnerable, together with the difference principle.
- **Ostrom (1990)**《Governing the Commons》證明社群可在無中央權威下治理共享資源，是 DAO 治理設計最重要的非加密學術參照。
  **Ostrom (1990)**, in *Governing the Commons*, showed that communities can govern shared resources without a central authority, making it the most important non-crypto academic reference for DAO governance design.
- **Barocas, Hardt & Narayanan (2019)**《Fairness and Machine Learning》把算法公平的形式定義與其不可能性結果系統化。
  **Barocas, Hardt & Narayanan (2019)**, in *Fairness and Machine Learning*, systematised the formal definitions of algorithmic fairness and their impossibility results.

## 量化框架 Equations

ESG 綜合評分是加權而非平均，權重本身即價值判斷：

An overall ESG score is weighted rather than averaged, and the weights themselves are a value judgement:

$$ESG = w_E \cdot E + w_S \cdot S + w_G \cdot G, \quad w_E+w_S+w_G=1$$

碳強度把排放除以產出，避免「規模大所以排放大」的狡辯：

Carbon intensity divides emissions by output, forestalling the excuse that emissions are large merely because the operation is large:

$$\text{Carbon Intensity} = \frac{\text{Scope 1+2+3 Emissions (tCO}_2\text{e)}}{\text{Revenue or Compute Output}}$$

公平性的人口均等差異量化模型對不同群體的放行率差距：

The demographic-parity difference in fairness quantifies the gap in positive-decision rates between groups:

$$\Delta_{DP} = \left| P(\hat{Y}=1 \mid A=0) - P(\hat{Y}=1 \mid A=1) \right|$$

DAO 投票集中度可用赫芬達爾指數量度鯨魚操縱程度：

Concentration in DAO voting can be measured with the Herfindahl index to gauge the degree of whale manipulation:

$$HHI = \sum_{i=1}^{n} s_i^2$$

其中 s_i 為第 i 名持幣者份額；HHI 越高，「去中心化」越名不副實。

Here s_i is the share of the i-th token holder; the higher the HHI, the more “decentralisation” is a name without substance.

## 圖解 Diagrams

```mermaid
mindmap
  root((數字經濟責任))
    ESG
      E 環境
      S 社會
      G 管治
    AI倫理
      偏見
      透明
      問責
      就業
      私隱
    Web3倫理
      投資者保護
      市場操縱
      DAO治理
      合約風險
      環境
```

```mermaid
flowchart TD
    A[新技術上線] --> B{誰得益?}
    B --> C{誰承擔風險?}
    C --> D{受害者能否申訴?}
    D -->|不能| E[先建申訴與補償機制]
    D -->|能| F{誰能改規則?}
    F --> G[寫明責任鏈後上線]
    E --> G
```

```mermaid
sequenceDiagram
    participant U as 用戶
    participant M as AI模型
    participant F as 機構
    participant R as 監管者
    U->>F: 申請貸款
    F->>M: 送入特徵
    M-->>F: 拒絕分數
    F-->>U: 拒絕通知
    U->>F: 要求解釋
    F->>R: 提交Model Card與審計
    R-->>U: 申訴裁決
```

```mermaid
quadrantChart
    title Web3議題定位
    x-axis 低監管需求 --> 高監管需求
    y-axis 低創新價值 --> 高創新價值
    quadrant-1 牌照化創新
    quadrant-2 自由探索
    quadrant-3 邊緣活動
    quadrant-4 嚴格限制
    穩定幣: [0.85, 0.7]
    DAO治理: [0.6, 0.8]
    PumpDump: [0.95, 0.1]
    碳信用代幣: [0.55, 0.75]
```

```mermaid
gantt
    title 香港Web3監管里程碑
    dateFormat YYYY
    section 牌照
    VASP牌照生效 :2023, 1y
    現貨ETF批准 :2024, 1y
    穩定幣條例生效 :2025, 1y
```

```mermaid
stateDiagram-v2
    [*] --> 自願披露
    自願披露 --> 強制披露: 港交所2018起
    強制披露 --> 第三方評級
    第三方評級 --> 投資決策整合
    投資決策整合 --> [*]
```

## 中英對照雙語表 Bilingual Glossary

| 中文 | English | 精確定義 / Precise Definition | 本篇用法 / Use Here |
|---|---|---|---|
| 環境社會管治 | ESG | 環境、社會、管治三維可量化責任框架 | 全文主軸 |
| 企業社會責任 | CSR | 自願、質性的企業善意與社區投入 | 與 ESG 對比 |
| 算法偏見 | Algorithmic Bias | 模型系統性不利某群體 | AI 議題一 |
| 可解釋人工智能 | Explainable AI (XAI) | 讓決策理由可被人類理解與申訴 | AI 議題二 |
| 聯邦學習 | Federated Learning | 數據留本地、只共享模型更新 | 私隱解法 |
| 差分私隱 | Differential Privacy | 加噪聲使個人影響有數學上限 | 私隱解法 |
| 去中心化自治組織 | DAO | 以智能合約與代幣投票治理的組織 | Web3 議題三 |
| 工作量證明／權益證明 | PoW / PoS | 以算力／質押取得記帳權的共識 | 環境議題 |
| 虛擬資產服務提供者 | VASP | 香港受 SFC 發牌的虛擬資產平台 | 香港監管 |
| 洗售交易 | Wash Trading | 自買自賣製造假成交量 | 市場操縱 |
| 利益相關者 | Stakeholder | 受企業決策影響或能影響企業者 | Freeman 理論 |
| 外部性 | Externality | 成本或收益落在決策者之外 | 核心模型一 |

## 五個核心心智模型 Five Core Mental Models

### 核心心智模型 1：外部性地圖 Externality Map

每項技術先畫四格：得益者、承擔者、申訴渠道、改規則者。數據中心得益者是雲客戶與股東，承擔者是電網與氣候，申訴渠道幾乎不存在，改規則者是披露制度與電價政策。四格有空格，就是倫理風險所在。此模型把 ESG、AI、Web3 三章壓成同一張檢查表，Capstone 分析 OpenClaw 時同樣適用：交易者得益、對手方與市場承擔、被操縱者能否申訴、SFC 能否改規則。

For every technology, first draw four boxes: who benefits, who bears the burden, what channel of appeal exists, and who can change the rules. For a data centre, the beneficiaries are cloud customers and shareholders, the bearers are the power grid and the climate, channels of appeal barely exist, and the rule-changers are disclosure regimes and electricity-pricing policy. An empty box is where the ethical risk sits. This model compresses the ESG, AI and Web3 chapters into a single checklist and applies equally when the Capstone analyses OpenClaw: the trader benefits, counterparties and the market bear the burden, can those manipulated appeal, and can the SFC change the rules?

### 核心心智模型 2：風險分級而非一刀切 Risk Tiering

EU AI Act 的智慧不在罰則而在分級：社會評分禁止、招聘貸款嚴管、聊天機器人披露、垃圾過濾放行。分級承認「AI」不是單一風險物種。把同一邏輯用於 Web3：穩定幣系統性風險最高故牌照最嚴，NFT 收藏風險較低故以消費者保護為主。反對分級者要回答：若不分級，替代方案是全禁還是全放？兩者代價都更高。

The wisdom of the EU AI Act lies not in its penalties but in its tiers: social scoring is banned, hiring and lending are tightly controlled, chatbots must disclose, and spam filtering is left alone. Tiering acknowledges that “AI” is not a single species of risk. Applying the same logic to Web3, stablecoins carry the highest systemic risk and therefore the strictest licensing, while NFT collecting carries lower risk and is handled mainly through consumer protection. Opponents of tiering must answer: without tiers, is the alternative banning everything or allowing everything? Both cost more.

### 核心心智模型 3：可審計性優先 Auditability First

承諾的價值等於外部驗證的容易程度。ESG 從 CSR 進化正是因為量化與第三方評級；Model Cards 與 Datasheets 讓模型可審計；鏈上透明讓交易可審計但身份不可。判斷任何倫理宣稱時問：第三方用什麼數據、什麼方法、多低成本能證偽它？不能證偽的倫理是修辭。

The value of a commitment equals how easily it can be verified from outside. ESG evolved out of CSR precisely because of quantification and third-party ratings; Model Cards and Datasheets make models auditable; on-chain transparency makes transactions auditable but not identities. When judging any ethical claim, ask what data and method a third party could use, and at how low a cost, to falsify it. Ethics that cannot be falsified is rhetoric.

### 核心心智模型 4：治理權與風險承擔對齊 Alignment of Control and Risk

一幣一票的問題是治理權按財富分配而風險由所有用戶承擔；平台工作者的問題是平台握有定價與派單權而收入波動由司機承擔；董事會監督 AI 是把風險重新對齊到有權改規則的人。Ostrom (1990) 的社群治理原則——邊界清晰、監督、漸進制裁——正是對齊的工程版本。

The problem with one coin, one vote is that governing power is allocated by wealth while risk is borne by all users; the problem for platform workers is that the platform holds pricing and dispatch power while drivers bear income volatility; board oversight of AI realigns risk onto the people with the power to change the rules. The community-governance principles of Ostrom (1990) — clear boundaries, monitoring, and graduated sanctions — are the engineering version of that alignment.

### 核心心智模型 5：設計即政策 Design as Policy

共識機制選 PoW 還是 PoS、推薦目標選停留時間還是滿意度、投票選一幣一票還是二次方投票——這些工程參數就是事實上的公共政策，只是未經立法程序。倫理審查因此必須前移到設計階段，事後合規只能修補。OpenClaw 的風控參數、止損規則、倉位上限，同樣是寫進代碼的政策。

Whether a consensus mechanism chooses PoW or PoS, whether a recommendation objective targets dwell time or satisfaction, and whether voting uses one coin, one vote or quadratic voting — these engineering parameters are public policy in fact, merely without a legislative process. Ethical review must therefore move forward to the design stage, since after-the-fact compliance can only patch. OpenClaw's risk-control parameters, stop-loss rules and position limits are likewise policy written into code.

## 三個根本分歧 Three Fundamental Disagreements

### 根本分歧 1：股東至上 vs 利益相關者

- **立場甲：** Friedman (1970)：企業在法律與倫理習俗內追求利潤即盡責，ESG 是管理層花股東的錢做慈善。
  **Position A:** Friedman (1970): a firm that pursues profit within the law and ethical custom has done its duty, and ESG is management spending shareholders' money on charity.
- **立場乙：** Freeman (1984)：企業價值由員工、客戶、社區、環境共同創造，忽略他們是把成本外部化。
  **Position B:** Freeman (1984): corporate value is created jointly by employees, customers, the community and the environment, and ignoring them externalises costs.
- **裁決關鍵：** 看外部性是否被定價：碳價、數據洩漏賠償、平台勞動保障若已內部化，兩派差距縮小；未定價時，股東至上等於補貼。
  **The decisive test:** whether externalities are priced — if carbon prices, data-breach compensation and platform labour protections are already internalised, the gap between the camps narrows; when they are unpriced, shareholder primacy amounts to a subsidy.

### 根本分歧 2：去中心化自由 vs 弱勢保護

- **立場甲：** 美德倫理與自由論：自我託管、匿名、無許可創新是個人賦權，虧損是學習成本。
  **Position A:** virtue ethics and libertarianism: self-custody, anonymity and permissionless innovation empower individuals, and losses are a cost of learning.
- **立場乙：** Rawls (1971) 正義論：資訊與財富極不對等時，放任等於讓強者收割弱者，適當性評估與 KYC 是底線。
  **Position B:** the theory of justice of Rawls (1971): where information and wealth are extremely unequal, laissez-faire lets the strong harvest the weak, so suitability assessments and KYC are the floor.
- **裁決關鍵：** 看參與者是否真正理解風險且損失可承受：機構級產品可自由，零售高槓桿產品需保護，香港牌照化正是此折衷。
  **The decisive test:** whether participants genuinely understand the risk and can bear the loss — institutional products can be free, retail high-leverage products need protection, and Hong Kong's licensing is exactly this compromise.

### 根本分歧 3：透明 vs 私隱與安全

- **立場甲：** 算法與鏈上全透明才能問責、偵測操縱、審計公平。
  **Position A:** only full transparency of algorithms and on-chain activity enables accountability, detection of manipulation, and fairness audits.
- **立場乙：** 全透明暴露個人數據、商業秘密與安全漏洞，差分私隱與選擇性披露才是成熟方案。
  **Position B:** full transparency exposes personal data, trade secrets and security vulnerabilities, so differential privacy and selective disclosure are the mature approach.
- **裁決關鍵：** 按對象分層：監管者看全量、公眾看聚合、個人看自己的決策理由；透明是分層的，不是全有全無。
  **The decisive test:** tier by audience — regulators see the full picture, the public sees aggregates, and individuals see the reasons for their own decisions; transparency is layered, not all-or-nothing.

## 十個深度問題 Ten Deep Questions

1. **深度問題 1：數據中心佔全球用電 1–2% 這個數字，邊界包含網絡與終端設備嗎？不同口徑結論差多少？**
   **Deep Question 1: Does the boundary of the figure that data centres use 1–2% of global electricity include networks and end-user devices, and how much do conclusions differ across definitions?**
   - 思考路徑：查 IEA 口徑，區分數據中心、傳輸網絡、終端三層，再判斷 AI 增長主要壓在哪一層。
     Thinking path: check the IEA's definitions, separate the three layers of data centres, transmission networks and end devices, then judge which layer AI growth mainly presses on.
2. **深度問題 2：「碳中和區塊鏈」用抵銷達成的宣稱，在什麼條件下算漂綠？**
   **Deep Question 2: Under what conditions does a “carbon-neutral blockchain” claim achieved through offsets count as greenwashing?**
   - 思考路徑：分真減排、綠電採購、碳信用三級證據，檢查信用額外性與重複計算。
     Thinking path: separate three levels of evidence — genuine reductions, green-electricity procurement, and carbon credits — and check credit additionality and double counting.
3. **深度問題 3：招聘 AI 公平性審計中，人口均等、機會均等、預測均等為何不能同時滿足？**
   **Deep Question 3: In fairness audits of hiring AI, why cannot demographic parity, equal opportunity and predictive parity be satisfied at the same time?**
   - 思考路徑：讀 Barocas et al. (2019) 不可能性結果，理解選哪個定義就是選價值立場。
     Thinking path: read the impossibility results of Barocas et al. (2019) and understand that choosing a definition is choosing a value stance.
4. **深度問題 4：貸款被拒的解釋要詳細到什麼程度才算可申訴，又不被申請人博弈？**
   **Deep Question 4: How detailed must an explanation of a loan refusal be to count as appealable, without letting applicants game it?**
   - 思考路徑：區分全局解釋、個案反事實解釋、特徵重要性，評估博弈風險。
     Thinking path: distinguish global explanations, case-level counterfactual explanations and feature importance, and assess the gaming risk.
5. **深度問題 5：Uber 自駕致命事故中，安全員、軟件、公司文化、監管各佔多少責任？**
   **Deep Question 5: In Uber's fatal self-driving accident, how much responsibility falls on the safety driver, the software, the company culture and the regulator respectively?**
   - 思考路徑：用責任鏈模型逐層拆，思考保險定價如何倒逼安全投入。
     Thinking path: unpack it layer by layer with the chain-of-responsibility model, and consider how insurance pricing forces investment in safety.
6. **深度問題 6：30–40% 工作可自動化是「任務」還是「職業」口徑？兩者政策含義差在哪？**
   **Deep Question 6: Is the claim that 30–40% of work can be automated measured in “tasks” or in “occupations”, and where do the policy implications differ?**
   - 思考路徑：任務口徑意味職業重組，職業口徑意味消失；再培訓設計完全不同。
     Thinking path: a task measure implies occupations are restructured, an occupation measure implies they disappear; retraining design differs completely.
7. **深度問題 7：聯邦學習真的保護私隱嗎？梯度洩漏攻擊說明了什麼？**
   **Deep Question 7: Does federated learning really protect privacy, and what do gradient-leakage attacks reveal?**
   - 思考路徑：查梯度反演研究，理解「數據不出本地」不等於「信息不洩漏」，需疊加差分私隱。
     Thinking path: look into gradient-inversion research and grasp that “data never leaves the device” does not mean “information does not leak”, so differential privacy must be layered on top.
8. **深度問題 8：一幣一票的 DAO 在 HHI 多高時應被視為中心化證券發行人？**
   **Deep Question 8: At what HHI should a one-coin-one-vote DAO be treated as a centralised securities issuer?**
   - 思考路徑：用投票集中度與實際提案通過記錄對照 Howey 測試思路。
     Thinking path: set voting concentration and the actual record of proposals passing against the reasoning of the Howey test.
9. **深度問題 9：香港無統一 AI 法是競爭優勢還是監管套利溫床？**
   **Deep Question 9: Is Hong Kong's lack of a unified AI law a competitive advantage or a breeding ground for regulatory arbitrage?**
   - 思考路徑：比較 EU 合規成本與香港牌照化路徑，看企業選址與事故處理實例。
     Thinking path: compare EU compliance costs with Hong Kong's licensing path, looking at where firms locate and how incidents are handled in practice.
10. **深度問題 10：OpenClaw 交易 Agent 若造成市場異常，責任鏈應事前如何寫明？**
   **Deep Question 10: If the OpenClaw trading agent causes a market anomaly, how should the chain of responsibility be written down in advance?**
   - 思考路徑：把開發者、部署者、資金方、交易所、監管五方寫進 Capstone 倫理章節。
     Thinking path: write the five parties — developer, deployer, funder, exchange and regulator — into the Capstone's ethics chapter.

## Deep Dive 深度專題

### Deep Dive 1：ESG 評級分歧為何如此之大

不同評級機構對同一公司的 ESG 分數相關性遠低於信用評級，原因是範圍（量什麼）、量度（如何量）、權重（多重要）三重分歧。理解這點就明白 ESG 不是物理量而是建構指標；投資者應看原始披露而非只看分數，企業則面對「為評級而優化」的誘因。港交所披露要求統一格式，正是降低範圍分歧的制度努力。

ESG scores from different rating agencies for the same company correlate far less than credit ratings do, because of a triple divergence of scope (what is measured), measurement (how it is measured) and weighting (how much it matters). Understanding this makes clear that ESG is not a physical quantity but a constructed indicator; investors should read the underlying disclosures rather than only the score, while firms face the incentive to optimise for the rating. HKEX's requirement of a uniform disclosure format is precisely an institutional effort to reduce scope divergence.

### Deep Dive 2：EU AI Act 風險分類的執行難題

分類看似清晰，執行卻要回答：通用大模型算哪一級？開源模型責任歸誰？高風險系統的數據治理要求如何驗證？最高 €35M 或 7% 營業額的罰則威懾力強，但中小企合規成本可能造成市場集中——監管本身有競爭後果。香港借鏡時應學分級思想而非照抄條文。

The classification looks clear, but enforcement must answer: which tier does a general-purpose large model fall into? Who bears responsibility for an open-source model? How are data-governance requirements for high-risk systems verified? Penalties of up to €35M or 7% of turnover deter strongly, yet compliance costs for small and medium-sized firms may concentrate the market — regulation itself has competitive consequences. Hong Kong should learn the tiering idea rather than copy the provisions.

### Deep Dive 3：The DAO 2016：代碼即法律的第一次破產

攻擊者利用遞迴提款漏洞捲走約三分之一資金，社群以硬分叉回滾交易挽救，卻分裂出 Ethereum Classic。此事證明：當損失夠大，社群會用社會共識覆蓋代碼共識，「不可篡改」是有條件的。DAO 治理設計必須事前寫明緊急權力與時間鎖，否則危機時只能靠最中心化的方式解決。

An attacker exploited a recursive-withdrawal vulnerability to drain about one-third of the funds, and the community rescued the situation by rolling back transactions through a hard fork, splitting off Ethereum Classic in the process. The episode proves that when losses are large enough, the community overrides code consensus with social consensus, so “immutability” is conditional. DAO governance design must specify emergency powers and timelocks in advance, or a crisis can only be resolved in the most centralised way.

### Deep Dive 4：平台勞動：算法管理的新泰勒主義

派單、定價、評分、封號全由算法執行，工作者看不到規則卻被規則全天候管理。缺乏社保與最低工資保障使需求風險全數轉嫁。倫理問題不在算法效率，而在治理權與風險承擔錯位：平台握有全部控制權卻自稱中介。各地「僱員 vs 自僱」分類訴訟正是重新對齊的嘗試。

Dispatch, pricing, ratings and account bans are all executed by algorithms, so workers cannot see the rules yet are managed by them around the clock. The absence of social-security and minimum-wage protection shifts demand risk entirely onto them. The ethical problem is not algorithmic efficiency but the misalignment of governing power and risk-bearing: the platform holds all the control while calling itself an intermediary. Litigation in various places over “employee versus self-employed” classification is an attempt to realign the two.

### Deep Dive 5：AI 審計 Web3、Web3 治理 AI 的互信問題

AI 檢測智能合約漏洞（CertiK 式審計）速度快但可能漏掉新型攻擊；DAO 投票決定模型更新看似民主卻受鯨魚操縱。兩者互為監督時，誰驗證驗證者？答案是獨立層：形式化驗證、漏洞賞金、多方計算、公開審計記錄。整合案例的價值不在疊加 buzzword，而在寫清每一層的失效模式。

AI detection of smart-contract vulnerabilities (CertiK-style auditing) is fast but may miss novel attacks; DAO votes deciding model updates look democratic yet are subject to whale manipulation. When the two supervise each other, who verifies the verifier? The answer is an independent layer: formal verification, bug bounties, multiparty computation, and public audit records. The value of an integration case lies not in stacking buzzwords, but in spelling out each layer's failure mode.

## 詳解 Detailed Explanations

### 詳解 1：E 支柱的生命週期視角

從礦產、晶片製造、數據中心建設、運行用電、冷卻用水到報廢回收，任何只算運行電費的碳足跡都低估總量。電子廢棄物尤其被忽視：挖礦設備迭代快，報廢量與有毒物質處理是 E 的隱形部分。

From minerals, chip manufacturing, data-centre construction, operating electricity and cooling water to disposal and recycling, any carbon footprint that counts only the operating electricity bill understates the total. E-waste is especially neglected: mining equipment iterates quickly, and disposal volumes plus toxic-material handling are the hidden part of E.

### 詳解 2：S 支柱與數字鴻溝

接入鴻溝（有沒有網絡）、技能鴻溝（會不會用）、收益鴻溝（用得好不好）是三層。老年人與偏遠地區往往三層全缺，公共服務全數字化等於變相排除，保留線下渠道是 S 的底線設計。

The access divide (whether there is a network), the skills divide (whether one can use it) and the benefit divide (whether one uses it well) form three layers. Older people and remote areas often lack all three, so fully digitising public services amounts to exclusion by another name, and retaining offline channels is the baseline design of S.

### 詳解 3：G 支柱與扼殺式收購

大平台收購潛在競爭者後關閉產品，短期消費者無感，長期創新被扼殺。自我優待則是平台既做裁判又做選手。兩者都是 G 失效的市場版本，需要反壟斷而非自律。

Large platforms acquire potential competitors and then shut their products down; consumers notice nothing in the short term while innovation is strangled in the long term. Self-preferencing, meanwhile, makes the platform both referee and player. Both are market versions of G failure and require antitrust rather than self-discipline.

### 詳解 4：偏見的四個來源

歷史偏見（數據記錄歧視）、表徵偏見（樣本不全）、量度偏見（標籤本身有偏）、聚合偏見（同一模型套不同群體）。定位來源才知道修數據、修標籤還是修部署。

Historical bias (data recording discrimination), representation bias (incomplete samples), measurement bias (biased labels themselves), and aggregation bias (one model applied to different groups). Locating the source tells you whether to fix the data, the labels or the deployment.

### 詳解 5：Model Cards 與 Datasheets

Model Cards 記錄模型用途、性能分群表現與限制；Datasheets 記錄數據來源、收集方式與已知偏差。兩者把「信任我們」變成「查這份文件」，是可審計性模型的具體工具。

Model Cards record a model's purpose, its performance across subgroups and its limitations; Datasheets record data sources, collection methods and known biases. Together they turn “trust us” into “check this document”, making them concrete tools of the auditability model.

### 詳解 6：問責與保險

責任若能量化定價，保險市場就會倒逼安全：自駕保費、智能合約保險、AI 產品責任險的費率本身就是風險信號。無保險可買的活動，往往是風險未被理解的活動。

If responsibility can be quantified and priced, the insurance market will force safety: the premiums for self-driving cover, smart-contract insurance and AI product-liability insurance are themselves risk signals. An activity for which no insurance can be bought is often an activity whose risk is not understood.

### 詳解 7：就業取代的任務分解

職業由任務束組成，AI 先取代可編碼任務，剩下判斷、關係、責任任務重組新職業。政策重點是轉換支援而非保存每個舊崗位，UBI 討論則處理收入與工作的脫鉤。

An occupation is a bundle of tasks; AI first replaces codifiable tasks, and the remaining tasks of judgement, relationships and responsibility recombine into new occupations. Policy should focus on transition support rather than preserving every old post, while the UBI discussion addresses the decoupling of income from work.

### 詳解 8：差分私隱的直覺

在統計結果加校準噪聲，使任何個人的去留對結果影響有數學上限。私隱預算 epsilon 越小保護越強、精度越低，取捨必須公開而非暗箱決定。

Calibrated noise is added to statistical results so that any individual's presence or absence has a mathematically bounded effect on the outcome. The smaller the privacy budget epsilon, the stronger the protection and the lower the accuracy, and that trade-off must be made publicly rather than decided in a black box.

### 詳解 9：Wash Trading 的偵測

自買自賣製造假成交量，鏈上可用地址聚類、資金來源追蹤、成交時間模式識別。RegTech 把偵測自動化，但操縱者也會進化，軍備競賽無終點。

Buying from and selling to oneself fabricates trading volume, and on-chain it can be identified through address clustering, tracing of fund sources, and patterns in trade timing. RegTech automates detection, but manipulators evolve too, so the arms race has no end.

### 詳解 10：香港牌照化路徑的邏輯

VASP、ETF、穩定幣三步走：先管交易場所，再開機構通道，再管貨幣型代幣。每步都把活動拉進可監管邊界而非驅趕離岸，是「平衡創新與保護」的中立立場制度化。

VASP, ETFs and stablecoins form a three-step sequence: first regulate trading venues, then open institutional channels, then regulate money-like tokens. Each step pulls activity inside a regulable boundary instead of driving it offshore, institutionalising the neutral stance of balancing innovation with protection.

## 與 Capstone（AF5944）的連結

ICT Smart Money Concepts 涉及算法交易的公平性（資訊優勢是否正當）；OpenClaw AI Trading Agent 涉及透明、問責、風控參數即政策；Web3 市場涉及 DAO 治理與投資者保護；ESG 涉及綠色金融敘事的可信度；香港數字經濟涉及監管競爭。寫 Capstone 倫理章節時，用外部性地圖開頭、風險分級定位、責任鏈收尾，比羅列原則有力得多。

ICT Smart Money Concepts raises the fairness of algorithmic trading (whether an information advantage is legitimate); the OpenClaw AI Trading Agent raises transparency, accountability, and risk parameters as policy; Web3 markets raise DAO governance and investor protection; ESG raises the credibility of green-finance narratives; and Hong Kong's digital economy raises regulatory competition. When writing the Capstone's ethics chapter, opening with the externality map, positioning with risk tiering, and closing with the chain of responsibility is far more powerful than listing principles.

## 必記關鍵詞

ESG（E+S+G）、Algorithmic Bias／Fairness、Explainable AI (XAI)、GDPR／EU AI Act、DAO Governance、Smart Contract Risk、PoW vs PoS、VASP／穩定幣、Carbon Neutral Blockchain、Federated Learning、Differential Privacy、Investor Protection、Model Cards、HHI 集中度。

ESG (E+S+G), Algorithmic Bias/Fairness, Explainable AI (XAI), GDPR/EU AI Act, DAO Governance, Smart Contract Risk, PoW vs PoS, VASP/stablecoins, Carbon Neutral Blockchain, Federated Learning, Differential Privacy, Investor Protection, Model Cards, and HHI concentration.

## 資源 Resources

港交所 ESG https://www.hkex.com.hk/ ；EU AI Act https://artificialintelligenceact.eu/ ；PCPD https://www.pcpd.org.hk/ ；SFC https://www.sfc.hk/ ；HKMA e-HKD https://www.hkma.gov.hk/ 。

HKEX ESG https://www.hkex.com.hk/ ; EU AI Act https://artificialintelligenceact.eu/ ; PCPD https://www.pcpd.org.hk/ ; SFC https://www.sfc.hk/ ; HKMA e-HKD https://www.hkma.gov.hk/ .

*Reference: 3 個月速成 PolyU MSc 自學計劃 — Week 8 AF5T21 補充主題（原文 2026 年 6 月版）*

## 附錄：自測清單 Self-Test

- 能否用外部性地圖分析一個新 AI 產品？
  Can you use the externality map to analyse a new AI product?
- 能否說出 EU AI Act 四級風險各一例？
  Can you give one example of each of the EU AI Act's four risk tiers?
- 能否解釋一幣一票與一人一票的治理差異？
  Can you explain the governance difference between one coin, one vote and one person, one vote?
- 能否區分真減排、綠電採購與碳抵銷？
  Can you distinguish genuine emissions reductions, green-electricity procurement and carbon offsets?
- 能否為 OpenClaw 寫出五方責任鏈？
  Can you write out a five-party chain of responsibility for OpenClaw?
- 能否用 HHI 判斷 DAO 集中程度？
  Can you use HHI to judge how concentrated a DAO is?
