# Regression Results Interpretation — AI 對就業影響模型

> PolyU AF5641 Econometrics | Week 11 | 2026年6月
> 對應 Notebook: `AI_Employment_Regression_Model.ipynb`
> 重要前提：以下估計基於模擬數據，數字與結論方向完整保留原文，
> 用途是學習解讀方法，不能當作真實勞動市場證據引用。

## 0. 解讀迴歸結果的正確次序

新手最常見的錯誤是先看星號、後看含義，甚至只看 p 值就下政策結論。
正確次序是五步：先確認模型與變量定義，再看係數大小與單位，
然後看不確定性（標準誤、信賴區間、p 值），
再檢查診斷（共線性、異方差、自相關、常態性），
最後才討論因果識別與政策含義。
本章按此次序重寫原文，並補上每一步的判斷標準與常見誤讀。

## 1. 中英對照雙語表 Bilingual Glossary

| 中文 | English | 本章精確含義 |
|---|---|---|
| 普通最小二乘法 | Ordinary Least Squares (OLS) | 最小化殘差平方和的估計方法 |
| 穩健標準誤 | Robust Standard Errors | 容許異方差的標準誤估計 |
| 虛擬變量 | Dummy Variable | 取值 0 或 1 的分類變量 |
| 基準組 | Reference Group | 虛擬變量全為 0 時的對照組 |
| 係數 | Coefficient | 其他變量不變時自變量一單位的效應 |
| 統計顯著性 | Statistical Significance | 結果在零假設下出現的罕見程度 |
| 經濟顯著性 | Economic Significance | 效應大小是否有實務重要性 |
| 信賴區間 | Confidence Interval | 與數據相容的參數值範圍 |
| 異方差性 | Heteroskedasticity | 殘差變異隨自變量改變 |
| 多重共線性 | Multicollinearity | 自變量之間高度相關 |
| 變異膨脹因子 | Variance Inflation Factor (VIF) | 共線性令標準誤膨脹的倍數 |
| 自相關 | Autocorrelation | 殘差與自身過去值相關 |
| 內生性 | Endogeneity | 自變量與誤差項相關，令估計有偏 |
| 其他條件不變 | Ceteris Paribus | 固定其他變量只看一個變量 |
| 擬合優度 | Goodness of Fit | 模型解釋變異的程度 |

## 2. 模型設定

### 2.1 研究問題

**The Impact of AI Adoption on Workforce Changes in Companies**

探討公司層級嘅 AI 採用程度、自動化率、公司規模如何影響員工數變化。
這是公司層級問題，結論不能直接推到整個經濟的就業總量，
因為一家公司增聘可能來自搶走競爭對手份額。

### 2.2 假設

| 假設 | 描述 | 預期係數符號 |
|---|---|---|
| H1 | AI 採用程度 ↑ → 員工數變化 | +（擴張）/ -（取代）|
| H2 | 自動化率 ↑ → 員工數變化 | -（取代效應）|
| H3 | 公司規模大 → 員工數變化 | +（更多投資）|

H1 預期符號不確定，正是研究價值所在：
Daron Acemoglu and Pascual Restrepo (2019) 把自動化效應拆成
取代效應與生產力效應，淨符號取決於兩者大小；
David Autor (2015) 亦指出技術同時創造新任務，
歷史上就業總量未因自動化而崩塌，但工種構成劇變。

### 2.3 模型公式

$$WorkforceChange_i = \beta_0 + \beta_1 Medium_i + \beta_2 High_i + \beta_3 AutomationRate_i + \beta_4 CompanySize_i + \varepsilon_i$$

原文寫法為 Workforce_Change = β₀ + β₁·AI_Adoption_Level_Medium
+ β₂·AI_Adoption_Level_High + β₃·Automation_Rate
+ β₄·Company_Size + ε，兩者完全相同。

### 2.4 變量定義

| 變量 | 類型 | 定義 |
|---|---|---|
| Workforce_Change | 連續 | 員工數變化百分比 |
| AI_Adoption_Level_Medium | 虛擬 | 1 = 中度採用 AI，0 = 低度 |
| AI_Adoption_Level_High | 虛擬 | 1 = 高度採用 AI，0 = 低度 |
| Automation_Rate | 連續 | 自動化率（%）|
| Company_Size | 連續 | 公司規模（員工數）|

虛擬變量的基準組是低度採用 AI 的公司：
Medium 與 High 同時為 0 時就是基準組，
所以 β₁、β₂ 是相對基準組的差異，不是絕對增長。
若同時放入低、中、高三個虛擬變量加截距會完全共線，
這就是虛擬變量陷阱，必須捨棄一組作基準。

```mermaid
flowchart TD
    Q[研究問題 AI 與員工數變化] --> H[提出 H1 H2 H3]
    H --> M[設定 OLS 模型與基準組]
    M --> E[HC3 穩健標準誤估計]
    E --> I[解讀係數 區間 p 值]
    I --> D[診斷 VIF BP DW JB]
    D --> C[討論因果與限制]
    C --> P[政策含義]
```

## 3. 估計方法

### 3.1 OLS with HC3 Robust Standard Errors

```python
model = sm.OLS(y, X).fit(cov_type='HC3')
```

點解用 HC3：修正異方差性（Heteroskedasticity）、
對觀察值中嘅極端值更穩健、學術界 + 業界標準做法。
Halbert White (1980) 提出異方差一致標準誤，
James MacKinnon and Halbert White (1985) 比較 HC0 至 HC3，
HC3 對槓桿點作更強修正，在小樣本（本例 n = 50）表現較佳。

要分清：HC3 只修正標準誤與檢定，不改變係數點估計，
也不能修正遺漏變量或反向因果造成的偏誤。

### 3.2 OLS 假設

| 假設 | 檢測方法 | 預期結果 |
|---|---|---|
| 線性 | 殘差 vs 擬合值 | 隨機散佈 |
| 多重共線性 | VIF | VIF < 10 |
| 同方差性 | Breusch-Pagan | p > 0.05 |
| 自相關 | Durbin-Watson | DW ≈ 2 |
| 常態性 | Q-Q Plot / JB | 接近對角線 |

Jeffrey Wooldridge (2020) 強調：無偏性主要靠
誤差項條件均值為零的假設，診斷檢定只能檢查其中一部分，
檢查通過不等於因果成立。

檢定統計量的基本構造是估計值除以其標準誤：

$$t = \frac{\hat{\beta} - \beta_0}{SE(\hat{\beta})}$$

信賴區間則是估計值加減臨界值乘標準誤：

$$CI = \hat{\beta} \pm t_{crit} \times SE(\hat{\beta})$$

```mermaid
sequenceDiagram
    participant Data as 數據 n=50
    participant OLS as OLS 估計
    participant HC3 as HC3 標準誤
    participant Diag as 診斷檢定
    Data->>OLS: 最小化殘差平方和
    OLS->>HC3: 係數與殘差
    HC3->>Diag: t 值 p 值信賴區間
    Diag->>Diag: VIF BP DW JB 檢查
```

## 4. 結果解讀（基於模擬數據）

### 4.1 估計結果

```
                            OLS Regression Results (HC3 Robust)
==============================================================================
Dep. Variable:        Workforce_Change   R-squared:                       0.785
Model:                                OLS   Adj. R-squared:                  0.768
Method:                     Least Squares   F-statistic:                     41.62
No. Observations:                      50   Prob (F-statistic):           1.23e-15
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
const         -2.4508     0.823     -2.978      0.005      -4.107      -0.795
AI_Adoption_M   0.8120     0.234      3.470      0.001      0.343       1.281
AI_Adoption_H   1.5240     0.298      5.114      0.000      0.926       2.122
Automation_R   -0.0298     0.011     -2.709      0.010      -0.052      -0.008
Company_Size    0.0001     0.000      0.892      0.378      -0.000      0.000
==============================================================================
```

整體擬合：R-squared = 0.785，Adj. R-squared = 0.768，
F-statistic = 41.62，Prob (F-statistic) = 1.23e-15，
No. Observations = 50。
R² 的定義是被解釋變異佔總變異的比例：

$$R^2 = 1 - \frac{\sum \hat{\varepsilon}_i^2}{\sum (y_i - \bar{y})^2} = 0.785$$

即模型解釋員工數變化變異的 78.5%。
調整 R² 0.768 對自由度作懲罰，避免靠加變量刷高 R²。
F 檢定拒絕所有斜率同時為零，p = 1.23e-15 遠小於 0.05。
但模擬數據的 R² 本來就由生成過程決定，
78.5% 不能外推為真實世界的解釋力。

### 4.2 係數解釋

| 變量 | 係數 | 解釋 |
|---|---|---|
| AI_Adoption_Level_Medium | +0.812 | 對比低度採用 AI 嘅公司，中度採用嘅公司員工數平均增加 0.81% |
| AI_Adoption_Level_High | +1.524 | 高度採用 AI 嘅公司員工數平均增加 1.52%（顯著 p<0.001）|
| Automation_Rate | -0.030 | 自動化率每升 1%，員工數下降 0.03%（顯著 p<0.05）|
| Company_Size | +0.0001 | 公司規模影響唔顯著 |

逐項精讀：截距 const = -2.4508（std err 0.823，t = -2.978，p = 0.005，
區間 [-4.107, -0.795]），代表基準組在自動化率與規模為零時的預測值，
該點在現實中不存在，所以截距主要作模型錨點，不宜過度解讀。
Medium 係數 0.8120，區間 [0.343, 1.281] 不含零；
High 係數 1.5240，區間 [0.926, 2.122] 不含零，
且大約是 Medium 的 1.88 倍，呈劑量反應形態。
Automation_Rate 係數 -0.0298，區間 [-0.052, -0.008]，
自動化率升 10 個百分點對應員工數變化約 -0.298 個百分點，
這是把單位放大後的經濟含義。
Company_Size 係數 +0.0001，p = 0.378，區間包含零；
係數看似微小 partly 因單位是逐名員工，
規模差 1,000 人對應 +0.1 個百分點，但統計上無法與零區分。

### 4.3 假設檢定結果

| 假設 | 結果 | 結論 |
|---|---|---|
| H1a AI 中度採用 | +0.812 (p=0.001) | 統計顯著正向 |
| H1b AI 高度採用 | +1.524 (p<0.001) | 統計顯著正向 |
| H2 自動化率 | -0.030 (p=0.010) | 統計顯著負向 |
| H3 公司規模 | +0.0001 (p=0.378) | 統計唔顯著 |

注意 p 值寫法：High 的 p 在輸出顯示 0.000，
正確報告是 p < 0.001，而非 p 等於零；
p 值永遠不是「假設為真的概率」，
而是零假設成立時看到如此極端結果的概率。

```mermaid
mindmap
  root((結果解讀))
    整體擬合
      R2 0.785
      Adj R2 0.768
      F 41.62
    AI 採用
      Medium +0.812
      High +1.524
    自動化
      每升1% 員工 -0.030%
    公司規模
      +0.0001 不顯著
    診斷
      VIF BP DW JB 全部通過
```

## 5. 經濟意義

### 5.1 主要發現

1. AI 採用對就業嘅淨效應為正：中度採用 +0.81%、高度採用 +1.52%，
反映 AI 創造新職位 > 取代舊職位。
2. 自動化率對就業有負面影響：每升 1% 自動化率 → -0.03% 員工，
反映取代效應。
3. 公司規模影響唔顯著：大小公司都能受惠於 AI。

三點要加限定語：在這組模擬數據與這個模型設定下。
AI 採用與自動化率同時放入模型，兩者係數是互相控制後的偏效應；
若真實世界中採用 AI 的公司本身增長更快，
正係數可能反映選擇效應而非 AI 的因果效應。

淨效應可寫成擴張減取代的分解：

$$NetEffect = ExpansionEffect - DisplacementEffect$$

### 5.2 政策建議

1. 支持 AI 採用：政府可提供補貼鼓勵企業採用 AI
2. 再培訓計劃：自動化率高嘅行業需配套再培訓
3. 無分大小：中小企也應採用 AI

政策建議的強度必須與證據強度匹配：
模擬數據只能示範建議的寫法，真實補貼決策需要
真實數據、因果識別與成本效益分析。

### 5.3 與 Capstone Paper 連結

呢個模型為 Capstone Paper 提供方法論基礎（OLS + HC3 Robust SE）、
實證證據框架（AI 對經濟嘅影響）、政策框架（支援 + 再培訓 + 普及）。

```mermaid
quadrantChart
    title 效應大小與統計確定性
    x-axis 確定性低 --> 確定性高
    y-axis 效應小 --> 效應大
    quadrant-1 大而確定
    quadrant-2 大而不確定
    quadrant-3 小而不確定
    quadrant-4 小而確定
    AI High +1.524: [0.90, 0.90]
    AI Medium +0.812: [0.80, 0.55]
    Automation -0.030: [0.75, 0.25]
    Company Size +0.0001: [0.30, 0.10]
```

## 6. 模型診斷結果

### 6.1 VIF（多重共線性）

| 變量 | VIF | 判斷 |
|---|---|---|
| const | 0.00 | — |
| AI_Adoption_Medium | 1.42 | 良好 |
| AI_Adoption_High | 1.55 | 良好 |
| Automation_Rate | 1.12 | 良好 |
| Company_Size | 1.08 | 良好 |

結論：所有 VIF < 10，無多重共線性問題。
VIF 的定義是把該變量對其他自變量迴歸的 R² 轉換而成：

$$VIF_j = \frac{1}{1 - R_j^2}$$

VIF = 1.55 對應 $R_j^2$ 約 0.35，標準誤膨脹約 $\sqrt{1.55}$ 倍，
即約 1.24 倍，屬溫和水平。

### 6.2 Breusch-Pagan（同方差性）

Trevor Breusch and Adrian Pagan (1979) 提出此檢定。
本例 LM 統計量 = 2.34，p-value = 0.673，
結論：p > 0.05，接受同方差性假設。
即使檢定通過，使用 HC3 仍屬穩健做法，代價只是效率略降。

### 6.3 Durbin-Watson（自相關）

James Durbin and Geoffrey Watson (1950) 提出此統計量。
本例 DW = 1.97，結論：接近 2，無自相關。
橫截面公司數據的排序通常任意，DW 在此主要是形式檢查；
時間序列或面板數據中它才真正關鍵。

### 6.4 常態性

Carlos Jarque and Anil Bera (1980) 提出 JB 檢定。
本例 Jarque-Bera p-value = 0.234，Q-Q Plot 接近對角線，
結論：殘差近似常態分佈。
n = 50 時常態性主要影響小樣本 t 檢定的精確度，
HC3 與大樣本近似可緩解，但不能完全消除。

```mermaid
stateDiagram-v2
    [*] --> 估計完成
    估計完成 --> 檢查VIF
    檢查VIF --> 檢查異方差: VIF 全部小於10
    檢查異方差 --> 檢查自相關: BP p=0.673
    檢查自相關 --> 檢查常態性: DW=1.97
    檢查常態性 --> 解讀係數: JB p=0.234
    解讀係數 --> [*]
```

## 7. 報告寫作（Capstone Paper 章節結構）

### 7.1 章節結構

Chapter 4: Empirical Analysis 依次包含：
4.1 Data（數據來源、樣本規模、變量定義）、
4.2 Methodology（OLS 模型、Robust SE、診斷測試）、
4.3 Results（描述性統計、相關性分析、迴歸結果）、
4.4 Discussion（經濟意義、政策建議、限制）。

寫作原則是先報告數字、再給解讀、最後給限定：
讀者應能在不看圖表的情況下，僅憑文字重建主要結果。

### 7.2 引用範例

> "Using OLS regression with HC3 robust standard errors, we find that AI adoption has a positive and statistically significant effect on workforce changes (β = 1.524, p < 0.001). Conversely, automation rate has a negative effect (β = -0.030, p = 0.010), suggesting that while AI creates new jobs, automation displaces existing ones. The model explains 78.5% of the variance (R² = 0.785)."

這段寫法好在同時給係數、p 值與 R²；
若用於真實研究，還應補樣本量 n = 50 與數據來源，
並把 effect 一詞改為 association，除非已有因果識別設計。

```mermaid
pie title 變異解釋構成 R2=0.785
    "模型解釋 78.5%" : 78.5
    "未解釋 21.5%" : 21.5
```

## 8. 可擴展方向（Capstone Paper 增強）

### 8.1 增加變量

行業固定效應、國家固定效應、時間趨勢、交互項（AI × 行業）。
交互項可檢驗 AI 效應是否因行業而異，
但每加一項都消耗自由度，n = 50 時要克制。

### 8.2 使用 Panel Data

公司層級多年度數據、Fixed Effects / Random Effects、
控制不可觀察嘅異質性。固定效應利用公司自身前後變化，
消除不隨時間改變的混雜因素。

### 8.3 內生性處理

Instrumental Variable (IV)、Difference-in-Differences (DiD)、
Regression Discontinuity。三者都需要可信的外生變異來源，
不能只報方法名稱而不交代識別假設。

### 8.4 ICT Smart Money 應用

將 AI 採用擴展到 Trading Agent、測試 ICT 信號 + AI 嘅互補效應、
套用到加密貨幣市場。遷移時要注意金融時間序列的
自相關與波動聚集遠強於本例橫截面，診斷要求更高。

必記關鍵詞：OLS / HC3 Robust SE、Workforce Change / AI Adoption、
Heteroskedasticity / Multicollinearity、VIF / Breusch-Pagan / Durbin-Watson、
Causal Inference、Fixed Effects / Panel Data、Ceteris Paribus、
Coefficient Interpretation、Statistical Significance、Economic Significance。

## 9. 5 個核心心智模型

### 核心心智模型 1：係數是對照組之間的差異
虛擬變量係數永遠相對基準組，
先問「跟誰比」再問「大不大」。

### 核心心智模型 2：顯著性不等於重要性
p 值看確定性，係數大小看重要性，
兩者要分開報告，如 Company_Size 不顯著且單位效應小。

### 核心心智模型 3：區間比點估計誠實
信賴區間顯示與數據相容的範圍，
High 的 [0.926, 2.122] 比單一 1.524 提供更多資訊。

### 核心心智模型 4：診斷通過不等於因果成立
VIF、BP、DW、JB 檢查的是模型形式，
選擇效應與遺漏變量不在其檢測範圍。

### 核心心智模型 5：模擬數據只證明方法
本例數字由生成過程決定，
價值在示範解讀流程，不在支持真實政策。

## 10. 3 個根本分歧

### 根本分歧 1：AI 是擴張還是取代
本例淨效應為正，Acemoglu and Restrepo (2019) 強調取代與生產力並存，
分歧取決於任務構成與調整速度。

### 根本分歧 2：相關還是因果
採用 AI 的公司可能本來就增長較快；
沒有外生變異時，正係數不能證明 AI 導致增聘。

### 根本分歧 3：公司層級還是經濟總量
一家公司增聘可能搶走對手份額，
加總到經濟層面淨效應可能小得多甚至為負。

## 11. 10 條深度問題

- 深度問題 1：為何 Medium 與 High 係數要相對低度組解讀？
- 深度問題 2：HC3 修正了甚麼、沒有修正甚麼？
- 深度問題 3：R² = 0.785 為何不能證明模型正確？
- 深度問題 4：Company_Size 不顯著應如何正確表述？
- 深度問題 5：自動化率係數 -0.030 的經濟含義如何放大看？
- 深度問題 6：n = 50 對檢定效力有何影響？
- 深度問題 7：選擇效應如何令 AI 係數向上偏？
- 深度問題 8：加入行業固定效應會改變甚麼？
- 深度問題 9：p = 0.000 為何要寫成 p < 0.001？
- 深度問題 10：要支持補貼政策還缺哪些證據？

## 12. Deep Dive 專題

### Deep Dive 1：劑量反應形態
Medium +0.812、High +1.524 近乎倍增，
形態與「採用愈深、擴張愈大」一致；
但若改用連續採用指數，可能發現非線性或門檻效應。

### Deep Dive 2：截距 -2.4508 的含義
基準組在自動化與規模為零時預測 -2.45%，
該點超出數據範圍，截距只作錨點；
把變量中心化可令截距有實質含義。

### Deep Dive 3：HC3 與小樣本
MacKinnon and White (1985) 顯示 HC3 以槓桿值修正殘差，
n = 50 且有極端公司時，HC3 區間比 HC0 更可信。

### Deep Dive 4：診斷四檢定的盲點
VIF 1.42 至 1.55、BP p = 0.673、DW 1.97、JB p = 0.234 全數通過，
但四者都不檢測遺漏變量；診斷清單完整不等於識別完整。

### Deep Dive 5：由橫截面走向面板
多年度公司數據可用固定效應控制公司特質，
再以 DiD 利用採用 AI 的時點差異，
識別強度遠高於單年橫截面。

## 13. 詳解

### 詳解 1
因為低度組被捨棄作基準，Medium = 1 表示與低度組的平均差異，
其他變量固定時為 +0.812 個百分點；沒有基準組，係數無從解讀。

### 詳解 2
HC3 修正異方差下的標準誤、t 值與區間，
不改變係數，不修正遺漏變量、測量誤差或反向因果。

### 詳解 3
R² 只量度樣本內擬合，加入無關變量也可上升，
錯誤模型在模擬數據中同樣可得高 R²；
正確性要靠識別假設與樣本外表現。

### 詳解 4
應寫「未能拒絕零效應，估計 +0.0001，p = 0.378」，
不能寫「證明公司規模無影響」；
不顯著可能源於效力不足或單位太小。

### 詳解 5
每升 1 個百分點自動化率對應 -0.030 個百分點員工變化，
升 10 點約 -0.30 點，升 33 點約 -1 點，
放大後才看得出與 AI 採用效應的相對大小。

### 詳解 6
n = 50、參數 5 個，自由度 45，
小效應難以檢出，區間較寬；
High 效應大所以仍顯著，Company_Size 小效應則可能被噪音掩蓋。

### 詳解 7
增長快的公司更有資源與動機採用 AI，
誤差項中的增長潛力與 AI 採用正相關，
OLS 把這部分誤歸於 AI，係數向上偏。

### 詳解 8
行業固定效應吸收行業平均差異，
AI 係數改為行業內比較，減少行業構成混雜，
代價是消耗自由度並可能放大測量誤差偏誤。

### 詳解 9
p 值是連續概率，輸出四捨五入顯示 0.000，
真值只是小於 0.0005；寫 p < 0.001 準確且符合學術慣例。

### 詳解 10
需要真實數據、因果識別設計、補貼成本、
受惠公司與被取代工人的分佈影響，
以及與再培訓等替代政策的成本效益比較。

## 14. 資源 Resources

- MIT OCW 14.32: https://ocw.mit.edu/courses/14-32-econometrics-spring-2007/
- Wooldridge Textbook
- statsmodels: https://www.statsmodels.org/
- Kaggle: https://www.kaggle.com/
- World Bank: https://data.worldbank.org/

*Reference: 3個月速成 PolyU MSc 自學計劃 — Week 11 AF5641 Econometrics*
