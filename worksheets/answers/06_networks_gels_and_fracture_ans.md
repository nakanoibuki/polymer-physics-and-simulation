# 第6章 ワークシート 解答・導出解説：架橋網目・ゲル・破壊

- **対応ワークシート**：[06_networks_gels_and_fracture.pdf](../06_networks_gels_and_fracture.pdf)
- **対応ノートブック**：[22 ゲル化とパーコレーション](../../06_networks_gels_and_fracture/22_gelation_and_percolation.ipynb) ／ [23 ゴム弾性と超弾性](../../06_networks_gels_and_fracture/23_rubber_elasticity_and_hyperelasticity.ipynb) ／ [24 ゲル膨潤 Flory-Rehner](../../06_networks_gels_and_fracture/24_gel_swelling_flory_rehner.ipynb) ／ [25 網目変形と破壊](../../06_networks_gels_and_fracture/25_network_deformation_and_fracture.ipynb)

---

## 出発点の確認（解答例）

- **温めると縮む理由**：ゴムの復元力は共有結合のエネルギー弾性ではなく、網目鎖のコンフォメーション数減少による**エントロピー弾性**（$G \propto \nu k_B T$）が支配するため、温度 $T$ が高いほど熱揺らぎによる収縮張力が増大する。
- **DN ゲルが強靭になる仕組み**：脆く高架橋な第 1 網目が亀裂先端の広い領域で先に犠牲結合（sacrificial bonds）として大量に破断してエネルギーを散逸しつつ、疎で伸びやすい第 2 網目が巨視的破断を防ぐため、破壊エネルギーが数桁跳ね上がる。

---

## 導出 1：Flory-Stockmayer のゲル化点 $p_c = 1/(f-1)$

### Step 1：次世代への分岐期待値
ある結合をたどって到達した $f$ 官能モノマーには、入ってきた 1 本を除いて残り $f - 1$ 本の未探索の官能基がある。それぞれが独立に確率 $p$ で結合しているため、次世代へ伸びる結合数の期待値は

$$E = p(f - 1)$$

### Step 2：臨界条件と $f = 2, 3, 4$
$n$ 世代目の平均結合数は $E^n$。$E < 1$ では有限サイズで必ず途切れ（ゾル）、$E \geq 1$ で初めて無限大クラスター（ゲル）が生じる。臨界条件 $E = 1$ より

$$p_c = \frac{1}{f - 1}$$

- $f = 2$（直鎖重合）：$p_c = 1$（完全反応でもゲル化しない）
- $f = 3$：$p_c = 1/2 = 0.500$
- $f = 4$：$p_c = 1/3 \approx 0.333$

### 意味チェック
- Flory-Stockmayer 理論は Bethe 格子（木構造）を仮定し**分子内環化（ループ形成）**を無視している。現実の 3 次元空間では結合の一部が分子内ループに消費されて網目成長に寄与しないため、実測のゲル化点は必ず $p_c > 1/(f-1)$ となる。

---

## 導出 2：ゴム弾性（Neo-Hookean 応力とファントム網目）

### Step 1：一軸伸長の公称応力と真応力
非圧縮条件 $\lambda_1 \lambda_2 \lambda_3 = 1$ かつ等方横収縮 $\lambda_2 = \lambda_3 = \lambda^{-1/2}$ を $W = \frac{G}{2}(\lambda_1^2 + \lambda_2^2 + \lambda_3^2 - 3)$ へ代入すると：

$$W(\lambda) = \frac{G}{2}\left(\lambda^2 + \frac{2}{\lambda} - 3\right)$$

初期断面積あたりの公称応力（第 1 Piola–Kirchhoff 応力）は

$$\sigma_{\text{eng}} = \frac{\partial W}{\partial \lambda} = \frac{G}{2}\left(2\lambda - \frac{2}{\lambda^2}\right) = G\left(\lambda - \lambda^{-2}\right)$$

変形後断面積は $A = A_0 / \lambda$ なので、真応力（Cauchy 応力）は

$$\sigma_{\text{true}} = \lambda \sigma_{\text{eng}} = G\left(\lambda^2 - \lambda^{-1}\right)$$

### Step 2：ファントム網目の弾性率 $G_{\text{ph}}$
各網目鎖は両端に 2 つの端点を持つため、鎖数密度 $\nu$ と $f$ 官能架橋点密度 $\mu$ の間には $f\mu = 2\nu \iff \mu = \frac{2\nu}{f}$ が成り立つ。架橋点の熱揺らぎを許すと独立なサイクル数（サイクルランク $\xi = \nu - \mu$）だけが巨視的弾性に寄与するため：

$$G_{\text{ph}} = (\nu - \mu)k_B T = \left(1 - \frac{2}{f}\right)\nu k_B T = \frac{f - 2}{f}\,\nu k_B T$$

（$f = 4$ で $G_{\text{ph}} = \frac{1}{2}G_{\text{aff}}$、$f = 3$ で $\frac{1}{3}G_{\text{aff}}$、$f = 2$ で $0$。）

### 意味チェック
- Neo-Hookean モデルはガウス鎖（無限に伸びられる線形エントロピーバネ）を仮定しているため、実際の鎖が伸びきり長 $L = N b$ に近づく大伸長領域での有限伸長性（逆ランジュバン関数 $L^{-1}(R/L)$、Arruda–Boyce モデルなど）による急激なひずみ硬化を再現できない。

---

## 導出 3：Flory-Rehner 膨潤平衡と $Q \sim \tilde{\nu}_0^{-3/5}$

### Step 1：希薄展開と浸透圧の釣り合い
$\ln(1-\phi) = -\phi - \frac{1}{2}\phi^2 - O(\phi^3)$ より、混合浸透圧は

$$\tilde{\Pi}_{\text{mix}}(\phi) = -\left[\left(-\phi - \frac{1}{2}\phi^2\right) + \phi + \chi\phi^2\right] \approx \frac{1 - 2\chi}{2}\phi^2$$

強膨潤（$\phi \ll \phi_0$）では $\tilde{\Pi}_{\text{el}}$ の $(\phi/\phi_0)^{1/3}$ 項が $\phi/\phi_0$ 項より支配的なので、釣り合い $\tilde{\Pi}_{\text{mix}} + \tilde{\Pi}_{\text{el}} = 0$ は

$$\frac{1 - 2\chi}{2}\phi^2 \approx \tilde{\nu}_0 \left(\frac{\phi}{\phi_0}\right)^{1/3}$$

### Step 2：膨潤比 $Q$ のスケーリング
$\phi_0 = 1$ とおいて $\phi$ について解くと

$$\phi^{5/3} \approx \frac{2\tilde{\nu}_0}{1 - 2\chi} \quad \Longrightarrow \quad Q = \frac{1}{\phi} \approx \left(\frac{1 - 2\chi}{2\tilde{\nu}_0}\right)^{3/5} \sim \tilde{\nu}_0^{-3/5}$$

（無次元鎖密度 $\tilde{\nu}_0 = \nu_0 b^3 = 1/N_c$ なので、架橋間鎖長に対して $Q \sim N_c^{3/5}$。）

### 意味チェック
- Flory-Rehner は平均場の Flory-Huggins 浸透圧 $\Pi_{\text{mix}} \sim \phi^2$ を使うため $\phi^2 \sim N_c^{-1}\phi^{1/3} \implies Q \sim N_c^{3/5}$ となる。一方、良溶媒の準希薄相関ブロブ理論（第 2 章）では $\Pi_{\text{mix}} \sim \phi^{9/4}$ となるため、$\phi^{9/4} \sim N_c^{-1}\phi^{1/3}$ より $\phi^{23/12}$ ではなく、架橋点間隔が相関長 $\xi(\phi)$ に一致する（$c^*$ 定理：$\phi \simeq \phi^*(N_c) \sim N_c^{1-3\nu} = N_c^{-4/5}$）ため **$Q = 1/\phi \sim N_c^{4/5}$** に変わる。

---

## 導出 4：Lake-Thomas 破壊エネルギーと剛性–靭性トレードオフ

### Step 1：亀裂面を横切る鎖の面密度 $\Sigma$
亀裂面から上下に端間距離 $R_0 \simeq b N^{1/2}$ 以内にある鎖が亀裂面をまたぐため、単位面積あたりの架橋鎖本数は

$$\Sigma \simeq \nu R_0 \simeq \nu b N^{1/2}$$

### Step 2：破壊エネルギー $G_c$ と $G_c \sim G^{-1/2}$
1 本の鎖の 1 箇所の共有結合を切るためには、その鎖全体を破断張力 $f_{\text{bond}}$ まで引き伸ばす必要があり、破断と同時に鎖内の全 $N$ 個のモノマー結合に蓄えられたエネルギー $N U_{\text{bond}}$ が不可逆的に熱散逸する（Lake–Thomas 機構）：

$$G_c \simeq \Sigma \cdot \left(N U_{\text{bond}}\right) \simeq \nu b N^{3/2} U_{\text{bond}}$$

乾燥エラストマーの体積保存条件 $\nu N b^3 \simeq 1$（$\nu \simeq (N b^3)^{-1}$）を代入すると

$$G_c \simeq \frac{1}{N b^3}\cdot b N^{3/2} U_{\text{bond}} = b^{-2} N^{1/2} U_{\text{bond}} \sim N^{1/2}$$

一方、ゴム弾性率は $G \simeq \nu k_B T \simeq \frac{k_B T}{b^3} N^{-1} \sim N^{-1}$ より $N \sim G^{-1}$ なので、

$$G_c \sim G^{-1/2}$$

となり、単一網目では「架橋を増やして硬くする（$G$ を上げる）ほど、破断時にエネルギーを蓄える鎖長 $N$ が短くなって脆くなる（$G_c$ が下がる）」という**剛性–靭性トレードオフ**が必然的に生じる。

---

## 章末まとめカード（記入例）

| 概念・モデル | 核となる数式／スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. Flory-Stockmayer ゲル化点 | $p_c = \frac{1}{f - 1}$ | ループ無視（木構造）での分岐期待値 $E = 1$ |
| 2. ゴム弾性（アフィン／ファントム） | $\sigma_{\text{true}} = G(\lambda^2 - \lambda^{-1}),\ G_{\text{ph}} = \frac{f-2}{f}\nu k_B T$ | 鎖のエントロピー弾性と架橋点揺らぎ |
| 3. Flory-Rehner 膨潤平衡 | $\tilde{\Pi}_{\text{mix}} + \tilde{\Pi}_{\text{el}} = 0,\ Q \sim \tilde{\nu}_0^{-3/5}$ | 溶媒吸収（混合浸透圧）vs 網目伸長（弾性） |
| 4. Lake-Thomas 破壊則 | $G_c \simeq b^{-2} N^{1/2} U_{\text{bond}} \sim G^{-1/2}$ | 1 結合破断による鎖全体 $N$ 結合のエネルギー散逸 |
