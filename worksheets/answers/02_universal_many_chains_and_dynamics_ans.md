# 第2章 ワークシート 解答・導出解説：多鎖の重なり・遮蔽・絡み合い

- **対応ワークシート**：[02_universal_many_chains_and_dynamics.pdf](../02_universal_many_chains_and_dynamics.pdf)
- **対応ノートブック**：[04 溶液クロスオーバー・遮蔽](../../02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb) ／ [06 Rouse/Zimm](../../02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb) ／ [07 レプテーション](../../02_universal_many_chains_and_dynamics/07_entanglement_and_reptation_tube_model.ipynb)

---

## 出発点の確認（解答例）

- **Flory の遮蔽定理**：メルト（溶融体）中では、あるモノマーから見て他のモノマーが周囲に一様に詰まっており、鎖内斥力と他鎖からの外向き斥力が相殺する。その結果、排除体積効果はモノマーサイズ程度で遮蔽され、鎖は理想鎖（$R \sim b N^{1/2}$）に戻る。
- **Rouse と Zimm の違い**：溶媒を介した**流体力学相互作用（HI：Oseen テンソル）**を無視するか（Rouse＝自由排水）、取り入れるか（Zimm＝非排水）。

---

## 導出 1：重なり濃度 $\phi^*$・相関ブロブ $\xi$・浸透圧 $\Pi$

### Step 1：重なり濃度 $\phi^*$
良溶媒中の単一鎖（$N$ モノマー、体積 $b^3 N$）が占める球の体積は $R_F^3 \simeq b^3 N^{3\nu}$ なので、鎖内部の体積分率＝重なり濃度 $\phi^*$ は

$$\phi^* \simeq \frac{N b^3}{R_F^3} \simeq \frac{N b^3}{b^3 N^{3\nu}} = N^{1 - 3\nu}$$

- Flory 値 $\nu = 3/5$ では $\phi^* \sim N^{-4/5}$、3 次元厳密値 $\nu \approx 0.588$ では $\phi^* \sim N^{-0.764}$。長い鎖ほど極めて低い濃度で互いに重なり始める。

### Step 2：相関ブロブ $\xi(\phi)$ と浸透圧 $\Pi(\phi)$
準希薄溶液（$\phi > \phi^*$）では鎖同士が網目状に重なり、メッシュサイズ $\xi$ は鎖長 $N$ に依らない（局所的な性質）。スケーリング仮設 $\xi(\phi) \simeq R_F (\phi/\phi^*)^x$ に $R_F \simeq b N^\nu$ と $\phi^* \simeq N^{1-3\nu}$ を代入する：

$$\xi(\phi) \simeq b N^\nu \left(\frac{\phi}{N^{1-3\nu}}\right)^x = b\, N^{\nu + (3\nu - 1)x}\, \phi^x$$

$N$ の指数が $0$ になる条件より

$$\nu + (3\nu - 1)x = 0 \quad \Longrightarrow \quad x = -\frac{\nu}{3\nu - 1}$$

したがって相関ブロブサイズと浸透圧（1 ブロブ体積 $\xi^3$ あたり熱エネルギー $k_B T$）は：

$$\xi(\phi) \simeq b\,\phi^{-\frac{\nu}{3\nu - 1}}, \qquad \Pi(\phi) \simeq \frac{k_B T}{\xi^3} \simeq \frac{k_B T}{b^3}\,\phi^{\frac{3\nu}{3\nu - 1}}$$

- Flory 値 $\nu = 3/5$ では $\xi \sim \phi^{-3/4}$、**$\Pi \sim \phi^{9/4} = \phi^{2.25}$**（厳密値 $\nu = 0.588$ では $\Pi \sim \phi^{2.31}$）。

### 意味チェック
- 鎖同士が重なり合った準希薄溶液では、距離 $\xi$ より外側では排除体積が遮蔽され、鎖の末端（分子量 $N$）の情報は浸透圧に寄与しない。熱力学的な独立自由度は「鎖 1 本」ではなく「サイズ $\xi$ の相関ブロブ 1 個」になるため、$\Pi \simeq k_B T / \xi^3$ が $N$ 非依存となる。

---

## 導出 2：Rouse 緩和と Zimm 緩和

### Step 1：Rouse モデル（自由排水）
各モノマーの摩擦係数 $\zeta$ が独立に足し合わさるため、鎖全体の摩擦係数は $\zeta_R = N\zeta$。Einstein 関係式より重心拡散係数は

$$D_R = \frac{k_B T}{N \zeta} \sim N^{-1}$$

鎖が自身のサイズ $R \simeq b N^{1/2}$ だけ拡散するのに要する最長緩和時間（Rouse 時間 $\tau_R$）は

$$\tau_R \simeq \frac{R^2}{D_R} \simeq \frac{N b^2}{k_B T / (N\zeta)} = \frac{\zeta b^2}{k_B T} N^2 \sim N^2$$

モード番号 $p$ は鎖長 $N/p$ の部分鎖の運動に対応するため、$N \to N/p$ と置き換えて

$$\tau_p = \frac{\tau_R}{p^2}$$

### Step 2：Zimm モデル（非排水・希薄溶液）
流体力学相互作用により、サイズ $R \simeq b N^\nu$ のコイル内部の溶媒が鎖と一緒に引きずられるため、鎖全体が半径 $R$ の剛体球のように振る舞う（Stokes 摩擦 $\zeta_Z \simeq \eta_s R$）：

$$D_Z \simeq \frac{k_B T}{\eta_s R} \simeq \frac{k_B T}{\eta_s b} N^{-\nu}, \qquad \tau_Z \simeq \frac{R^2}{D_Z} \simeq \frac{\eta_s R^3}{k_B T} \simeq \frac{\eta_s b^3}{k_B T} N^{3\nu}$$

- $\Theta$ 溶媒（$\nu = 1/2$）：$D_Z \sim N^{-1/2},\ \tau_Z \sim N^{3/2}$。良溶媒（$\nu \approx 0.588$）：$D_Z \sim N^{-0.588},\ \tau_Z \sim N^{1.76}$。

### 意味チェック
- 溶融体では周囲が他の高分子鎖で満たされており、あるモノマーが動いたときの運動量擾乱が周囲の鎖に吸収（遮蔽）されて長距離の $1/r$ 流体力学相互作用が消えるため、非絡み合い領域では Rouse モデルが成立する。

---

## 導出 3：レプテーション管モデル

### Step 1：管径 $a$ と管全長 $L_{\text{tube}}$
絡み合い間モノマー数 $N_e$ の部分鎖は理想鎖なので、管径（絡み合いメッシュサイズ）は $a \simeq b N_e^{1/2}$。鎖全体には $Z = N / N_e$ 個の絡み合い部分鎖が管に沿って直列に並ぶため、管の輪郭長は

$$L_{\text{tube}} \simeq \frac{N}{N_e}\, a \simeq b\,\frac{N}{N_e^{1/2}}$$

### Step 2：管離脱時間 $\tau_d$ と 3 次元自己拡散係数 $D_{\text{rep}}$
鎖は管に沿って 1 次元的に Rouse 拡散するため、管軸に沿う 1 次元拡散係数は $D_{\text{tube}} = k_B T / (N\zeta)$。管全長 $L_{\text{tube}}$ だけ這い出して古い管を完全に脱出する時間 $\tau_d$ は

$$\tau_d \simeq \frac{L_{\text{tube}}^2}{D_{\text{tube}}} \simeq \frac{(b^2 N^2 / N_e)}{k_B T / (N\zeta)} = \frac{\zeta b^2}{k_B T}\,\frac{N^3}{N_e} \sim N^3$$

この時間 $\tau_d$ の間に鎖の重心は 3 次元空間で自身のサイズ $R \simeq b N^{1/2}$ だけ移動するため、3 次元自己拡散係数は

$$D_{\text{rep}} \simeq \frac{R^2}{\tau_d} \simeq \frac{N b^2}{(\zeta b^2 / k_B T)(N^3 / N_e)} = \frac{k_B T}{\zeta}\,\frac{N_e}{N^2} \sim N^{-2}$$

### 意味チェック
- 実際の有限分子量領域では、管の端から鎖が縮んだり伸びたりして古い管を早く忘れる**輪郭長揺らぎ（CLF）**と、周囲の管壁自体がほどける**制約解放（CR）**が効くため、見かけのゼロせん断粘度指数が $N^3$ から $N^{3.4}$ へ押し上げられる（超高分子量極限 $N/N_e \to \infty$ では再び $N^3$ へ漸近）。

---

## 導出 4：絡み合い鎖の 4 つの MSD 領域

1. **$t < \tau_e \sim N_e^2$（管壁を感じる前）**：自由な 3 次元 Rouse 鎖 $\implies \langle \Delta r^2(t)\rangle \sim t^{1/2}$（$t = \tau_e$ で $a^2$ に到達）。
2. **$\tau_e < t < \tau_R \sim N^2$（管内での 1 次元 Rouse 運動）**：管軸に沿う 1 次元変位は $s^2(t) \sim t^{1/2}$、すなわち $s(t) \sim t^{1/4}$。管自体が歩幅 $a$ のランダムウォークなので、管に沿う距離 $s$ の移動は 3 次元空間で $r^2 \simeq a s$ に対応し、
   $$\langle \Delta r^2(t)\rangle \simeq a\, s(t) \sim t^{1/4}$$
3. **$\tau_R < t < \tau_d \sim N^3$（管内での 1 次元全体拡散）**：鎖全体が管に沿って通常拡散 $s^2(t) \simeq D_{\text{tube}} t \sim t^1$ するため、$s(t) \sim t^{1/2}$ を $r^2 \simeq a s$ に代入して
   $$\langle \Delta r^2(t)\rangle \simeq a\, s(t) \sim t^{1/2}$$
4. **$t > \tau_d$（管脱出後の通常拡散）**：$\langle \Delta r^2(t)\rangle = 6 D_{\text{rep}} t \sim t^1$。

---

## 章末まとめカード（記入例）

| 概念・モデル | 核となる数式／スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. 準希薄溶液（相関ブロブ） | $\phi^* \sim N^{1-3\nu},\ \xi \sim \phi^{-3/4},\ \Pi \sim \phi^{9/4}$ | メッシュサイズ $\xi$ より外側で排除体積が遮蔽 |
| 2. Rouse モデル（非絡み合い） | $D_R \sim N^{-1},\ \tau_R \sim N^2,\ \tau_p = \tau_R/p^2$ | 独立摩擦（自由排水）・エントロピーバネ |
| 3. Zimm モデル（希薄 HI） | $D_Z \sim N^{-\nu},\ \tau_Z \sim N^{3\nu}$ | 流体力学相互作用（内部溶媒を引きずる） |
| 4. レプテーション（管モデル） | $\tau_d \sim N^3,\ D_{\text{rep}} \sim N^{-2},\ t^{1/2}\to t^{1/4}\to t^{1/2}\to t^1$ | トポロジカルな管拘束と 1 次元這い出し |
