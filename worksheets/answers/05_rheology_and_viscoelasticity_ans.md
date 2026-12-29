# 第5章 ワークシート 解答・導出解説：レオロジーと粘弾性

- **対応ワークシート**：[05_rheology_and_viscoelasticity.pdf](../05_rheology_and_viscoelasticity.pdf)
- **対応ノートブック**：[20 線形粘弾性](../../05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb) ／ [21 非線形レオロジーと構成式](../../05_rheology_and_viscoelasticity/21_nonlinear_rheology_constitutive_models.ipynb)

---

## 出発点の確認（解答例）

- **デボラ数 $De = \tau / t_{\text{obs}}$**：$De \gg 1$（観測時間が緩和時間より短い）では鎖が緩和する暇がなく**弾性固体**のように振る舞い、$De \ll 1$（観測時間が十分長い）では鎖が完全に緩和して**粘性液体**のように流れる。
- **非線形領域の現象**：せん断減粘（shear thinning）、第一法線応力差 $N_1 > 0$ によるワイセンベルク効果・ダイスウェル、一軸伸長での急激なひずみ硬化（strain hardening）や応力オーバーシュートなどが現れる。

---

## 導出 1：単一 Maxwell モデルの $G'(\omega), G''(\omega)$ と終端スケーリング

### Step 1：複素弾性率 $G^*(\omega)$
$$G^*(\omega) = i\omega \int_0^\infty G_0 e^{-(1/\tau + i\omega)t}\,dt = \frac{i\omega G_0}{1/\tau + i\omega} = G_0 \frac{i\omega\tau}{1 + i\omega\tau}$$

分母を有理化（$1 - i\omega\tau$ を分子・分母に掛ける）すると：

$$G^*(\omega) = G_0 \frac{i\omega\tau(1 - i\omega\tau)}{1 + (\omega\tau)^2} = \underbrace{G_0 \frac{(\omega\tau)^2}{1 + (\omega\tau)^2}}_{G'(\omega)} + i \underbrace{G_0 \frac{\omega\tau}{1 + (\omega\tau)^2}}_{G''(\omega)}$$

### Step 2：終端スケーリング・交点・ゼロせん断粘度
- **低周波極限（$\omega\tau \ll 1$）**：分母 $1 + (\omega\tau)^2 \approx 1$ より
  $$G'(\omega) \approx G_0 \tau^2 \omega^2 \sim \omega^2, \qquad G''(\omega) \approx G_0 \tau \omega = \eta_0 \omega \sim \omega^1$$
- **交点（クロスオーバー）**：$G'(\omega) = G''(\omega) \iff (\omega\tau)^2 = \omega\tau \implies \omega\tau = 1$（ここで $G' = G'' = G_0/2$）。
- **ゼロせん断粘度**：$\eta_0 = \int_0^\infty G(t)\,dt = \int_0^\infty G_0 e^{-t/\tau}\,dt = G_0 \tau$。

### 意味チェック
- 単一 Maxwell モデルでは $\omega\tau \gg 1$ で $G' \to G_0$（一定）、$G'' \sim \omega^{-1}$ となるが、実際の高分子溶融体は鎖の内部に無数の部分鎖モード（Rouse モード・局所セグメント運動）を持つため、高周波側で $G' \simeq G'' \sim \omega^{1/2}$ のべき乗領域やガラス転移領域が現れる。

---

## 導出 2：Rouse 緩和スペクトルから中間べき乗則 $G(t) \sim t^{-1/2}$

### Step 1：和の積分近似
$\tau_0 \ll t \ll \tau_R$ の時間領域では、$p \sim \sqrt{\tau_R / (2t)} \gg 1$ の多数のモードが寄与し、かつ高モード側（$p \to N$）は指数的に減衰して無視できるため、和を $0 \to \infty$ の連続積分で置き換えられる：

$$G(t) = \frac{\rho k_B T}{N}\sum_{p=1}^{N} \exp\!\left(-\frac{2 p^2 t}{\tau_R}\right) \approx \frac{\rho k_B T}{N}\int_0^\infty \exp\!\left(-\frac{2 p^2 t}{\tau_R}\right) dp$$

### Step 2：変数変換とガウス積分
$u = p\sqrt{\frac{2t}{\tau_R}}$ とおくと $dp = \sqrt{\frac{\tau_R}{2t}}\,du$ より

$$G(t) \approx \frac{\rho k_B T}{N}\sqrt{\frac{\tau_R}{2t}}\int_0^\infty e^{-u^2}\,du = \frac{\rho k_B T}{N}\sqrt{\frac{\tau_R}{2t}}\cdot\frac{\sqrt{\pi}}{2} = \frac{\rho k_B T}{N}\sqrt{\frac{\pi\tau_R}{8 t}} \sim t^{-1/2}$$

（なお $\tau_R \propto N^2$ なので、$\frac{\sqrt{\tau_R}}{N}$ から鎖長 $N$ が相殺し、中間時間領域の $G(t)$ は鎖長 $N$ に依らない！）

### 意味チェック
- 絡み合い時間 $\tau_e$ から管離脱時間 $\tau_d$ までの領域（$\tau_e \ll t \ll \tau_d$）で、絡み合い網目が仮想的なゴム網目として振る舞うため平坦なプラトー $G_N^0 \simeq \rho k_B T / N_e$ が現れる。

---

## 導出 3：WLF 式と VFT 式の数学的等価性

### Step 1：シフト因子 $\log_{10} a_T$ の書き下し
$$\ln a_T = \ln\frac{\tau(T)}{\tau(T_{\text{ref}})} = \frac{B}{T - T_0} - \frac{B}{T_{\text{ref}} - T_0} \quad \Longrightarrow \quad \log_{10} a_T = \frac{B}{\ln 10}\left(\frac{1}{T - T_0} - \frac{1}{T_{\text{ref}} - T_0}\right)$$

### Step 2：通分・整理して WLF 式へ
分子を通分すると $(T_{\text{ref}} - T_0) - (T - T_0) = -(T - T_{\text{ref}})$。また $T - T_0 = (T_{\text{ref}} - T_0) + (T - T_{\text{ref}})$ より：

$$\log_{10} a_T = \frac{-\dfrac{B}{\ln 10\cdot(T_{\text{ref}} - T_0)}\,(T - T_{\text{ref}})}{(T_{\text{ref}} - T_0) + (T - T_{\text{ref}})} = \frac{-C_1\,(T - T_{\text{ref}})}{C_2 + (T - T_{\text{ref}})}$$

よって **$C_1 = \frac{B}{\ln 10\cdot(T_{\text{ref}} - T_0)}$**、**$C_2 = T_{\text{ref}} - T_0$**（VFT 発散温度 $T_0 = T_{\text{ref}} - C_2$ はいわゆる Vogel 温度）。

### 意味チェック
- 異なる温度依存性をもつ複数の緩和機構が共存するとき TTS は破綻する。例：相分離したブレンド・ブロック共重合体（2 相で $T_g$ が異なる）、結晶性高分子、動的共有結合ネットワーク・ビトリマー（セグメント緩和の WLF 則と結合交換の Arrhenius 則が混在する系）。

---

## 導出 4：上対流 Maxwell（UCM）モデルのせん断と伸長

### Step 1：定常単純せん断
$\dot{\boldsymbol{\sigma}} = \mathbf{0}$、$\mathbf{L} = \begin{pmatrix}0 & \dot{\gamma} \\ 0 & 0\end{pmatrix}$、$\mathbf{D} = \frac{1}{2}(\mathbf{L} + \mathbf{L}^T) = \begin{pmatrix}0 & \dot{\gamma}/2 \\ \dot{\gamma}/2 & 0\end{pmatrix}$ を $\boldsymbol{\sigma} - \tau(\mathbf{L}\boldsymbol{\sigma} + \boldsymbol{\sigma}\mathbf{L}^T) = 2\eta_0\mathbf{D}$ へ代入すると：

- $yy$ 成分：$\sigma_{yy} = 0$
- $xy$ 成分：$\sigma_{xy} - \tau\dot{\gamma}\sigma_{yy} = \eta_0\dot{\gamma} \implies \sigma_{xy} = \eta_0\dot{\gamma}$（粘度は一定 $\eta = \eta_0$）
- $xx$ 成分：$\sigma_{xx} - 2\tau\dot{\gamma}\sigma_{xy} = 0 \implies \sigma_{xx} = 2\tau\dot{\gamma}\sigma_{xy} = 2\eta_0\tau\dot{\gamma}^2$

よって第一法線応力差は **$N_1 = \sigma_{xx} - \sigma_{yy} = 2\eta_0\tau\dot{\gamma}^2$**（せん断速度の 2 乗に比例）。

### Step 2：定常一軸伸長と発散
$\mathbf{L} = \mathbf{D} = \mathrm{diag}(\dot{\varepsilon}, -\dot{\varepsilon}/2, -\dot{\varepsilon}/2)$ を代入すると非対角成分は 0、対角成分は：

- $xx$ 成分：$\sigma_{xx}(1 - 2\dot{\varepsilon}\tau) = 2\eta_0\dot{\varepsilon} \implies \sigma_{xx} = \frac{2\eta_0\dot{\varepsilon}}{1 - 2\dot{\varepsilon}\tau}$
- $yy$ 成分：$\sigma_{yy}(1 + \dot{\varepsilon}\tau) = -\eta_0\dot{\varepsilon} \implies \sigma_{yy} = \frac{-\eta_0\dot{\varepsilon}}{1 + \dot{\varepsilon}\tau}$

伸長粘度は

$$\eta_E(\dot{\varepsilon}) = \frac{\sigma_{xx} - \sigma_{yy}}{\dot{\varepsilon}} = \eta_0\left(\frac{2}{1 - 2\dot{\varepsilon}\tau} + \frac{1}{1 + \dot{\varepsilon}\tau}\right) = \frac{3\eta_0}{(1 - 2\dot{\varepsilon}\tau)(1 + \dot{\varepsilon}\tau)}$$

- $\dot{\varepsilon} \to 0$ で $\eta_E(0) = 3\eta_0$（**Trouton 比 = 3**）。
- $\mathrm{Wi}_E = \dot{\varepsilon}\tau \to 1/2$ で分母が $0$ となり発散する。これは線形フックバネ（無限伸長可能）を仮定したためであり、有限伸長性（FENE-P）や異方性摩擦（Giesekus）を導入すると現実的な有限値に飽和する。

---

## 章末まとめカード（記入例）

| 概念・モデル | 核となる数式／スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. 単一 Maxwell モデル | $G' \sim \omega^2,\ G'' \sim \omega^1,\ \eta_0 = G_0\tau$ | 単一緩和時間での弾性–粘性クロスオーバー |
| 2. Rouse 中間べき乗則 | $G(t) \sim t^{-1/2}\ (\tau_0 \ll t \ll \tau_R)$ | $N$ に依らない部分鎖モードの自己相似緩和 |
| 3. WLF 式と VFT 式の対応 | $\log_{10} a_T = \frac{-C_1(T-T_{\text{ref}})}{C_2+(T-T_{\text{ref}})},\ C_2 = T_{\text{ref}}-T_0$ | 自由体積減少によるセグメント摩擦の普遍加速 |
| 4. UCM 構成式（せん断・伸長） | $N_1 = 2\eta_0\tau\dot{\gamma}^2,\ \eta_E = \frac{3\eta_0}{(1-2\dot{\varepsilon}\tau)(1+\dot{\varepsilon}\tau)}$ | 流れによる鎖の対流伸長とコイル–ストレッチ転移 |
