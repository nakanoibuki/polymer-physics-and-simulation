# 第8章 ワークシート 解答・導出解説：現代フロンティア（非平衡・動的網目・配列・イオン）

- **対応ワークシート**：[08_frontiers_nonequilibrium_and_dynamic_networks.pdf](../08_frontiers_nonequilibrium_and_dynamic_networks.pdf)
- **対応ノートブック**：[30 アクティブ高分子](../../08_frontiers_nonequilibrium_and_dynamic_networks/30_active_polymers_and_nonequilibrium.ipynb) ／ [31 過渡網目・Sticky Rouse](../../08_frontiers_nonequilibrium_and_dynamic_networks/31_transient_network_and_sticky_rouse.ipynb) ／ [32 Mori-Zwanzig GLE](../../08_frontiers_nonequilibrium_and_dynamic_networks/32_mori_zwanzig_and_gle_coarse_graining.ipynb) ／ [33 配列ヘテロ高分子とイオン輸送](../../08_frontiers_nonequilibrium_and_dynamic_networks/33_sequence_heteropolymers_and_ion_transport.ipynb)

---

## 出発点の確認（解答例）

- **FDT 破綻で起きること**：エネルギー注入（持続時間 $\tau_a > 0$ の有色アクティブノイズ）により詳細釣合いが破れ、モードごとに有効温度 $T_{\text{eff}}(p)$ が異なる非平衡定常状態になる。結果として、鎖の非平衡膨潤（あるいは収縮）、エントロピー生成、相分離（MIPS）など平衡統計力学では禁じられる現象が生じる。
- **Nernst–Einstein 近似が破綻する理由**：Nernst–Einstein 式は「すべてのイオンが互いに独立に動く」と仮定しているが、低誘電率の濃厚ポリマー電解質ではカチオン–アニオン対（中性イオン対）や負帯電クラスターが強く相関して一緒に動くため、交差輸送係数 $L_{+-}$ が大きくなり、真の伝導度 $\sigma_{\text{true}}$ や輸率 $t_+^{\text{true}}$ が大きくずれる。

---

## 導出 1：Active Rouse（AOUP）鎖の定常分散と単一 $T_{\text{eff}}$ の破綻

### Step 1：定常分散 $\langle X_{p,\alpha}^2 \rangle$ の導出
線形結合系 $\dot{X}_p = -\frac{1}{\tau_p} X_p + \frac{1}{\zeta} f_p^{\text{th}} + \frac{1}{\zeta} f_p^{\text{act}}$、$\dot{f}_p^{\text{act}} = -\frac{1}{\tau_a} f_p^{\text{act}} + \frac{\sqrt{2 D_a}}{\tau_a}\xi_p$（1 成分 $\alpha$ あたり）に対して定常状態の 2 次モーメント方程式（Lyapunov 方程式）を立てる：

1. $\frac{d}{dt}\langle (f_p^{\text{act}})^2 \rangle = 0 \implies \langle (f_p^{\text{act}})^2 \rangle = \frac{D_a}{\tau_a}$。
2. $\frac{d}{dt}\langle X_p f_p^{\text{act}} \rangle = -\left(\frac{1}{\tau_p} + \frac{1}{\tau_a}\right)\langle X_p f_p^{\text{act}} \rangle + \frac{1}{\zeta}\langle (f_p^{\text{act}})^2 \rangle = 0$ より
   $$\langle X_p f_p^{\text{act}} \rangle = \frac{D_a / \zeta}{\tau_a(\tau_p^{-1} + \tau_a^{-1})} = \frac{D_a / \zeta}{1 + \tau_a / \tau_p}$$
3. $\frac{d}{dt}\langle X_p^2 \rangle = -\frac{2}{\tau_p}\langle X_p^2 \rangle + \frac{2 k_B T}{\zeta} + \frac{2}{\zeta}\langle X_p f_p^{\text{act}} \rangle = 0$ に $\tau_p = \zeta / k_p$ を代入して：

$$\langle X_{p,\alpha}^2 \rangle = \frac{k_B T}{k_p} + \frac{D_a / \zeta}{k_p\left(1 + \tau_a / \tau_p\right)} = \langle X_{p,\alpha}^2 \rangle_{\text{eq}}\left[1 + \frac{D_a / (\zeta k_B T)}{1 + \tau_a / \tau_p}\right]$$

（あるいはフーリエ空間で $\int_{-\infty}^\infty \frac{d\omega}{2\pi}\frac{2 D_a}{(1 + \omega^2\tau_a^2)(k_p^2 + \zeta^2\omega^2)} = \frac{D_a / \zeta}{k_p(1 + \tau_a/\tau_p)}$ でも同じ結果が得られる。）

### Step 2：モード依存有効温度 $T_{\text{eff}}(p)$
$\langle X_{p,\alpha}^2 \rangle \equiv k_B T_{\text{eff}}(p) / k_p$ と定義すると

$$T_{\text{eff}}(p) = T\left[1 + \frac{D_a / (\zeta k_B T)}{1 + \tau_a / \tau_p}\right]$$

- **白色ノイズ極限（$\tau_a \to 0$）**：$\tau_a / \tau_p \to 0$ より全モードで共通の単一有効温度 $T_{\text{eff}} = T + \frac{D_a}{\zeta k_B}$ に帰着する。
- **有色ノイズ（$\tau_a > 0$）**：$\tau_p = \tau_R / p^2$ より、長波長モード（$\tau_p \gg \tau_a$）は高温 $T + D_a/(\zeta k_B)$ を感じ、短波長モード（$\tau_p \ll \tau_a$）は $\tau_a/\tau_p \gg 1$ により熱浴温度 $T$ に近づく。

### 意味チェック
- 持続時間 $\tau_a$ がモード緩和時間 $\tau_p$ より短い長波長モードはアクティブ力を「時間積分された強いランダム蹴り」として受け取って大きく膨らむ一方、$\tau_p \ll \tau_a$ の速い局所モードは一定外力に対してすぐ釣り合ってしまうため振幅が抑えられる。このモード間温度差こそが非平衡・FDT 破綻の本質。

---

## 導出 2：過渡網目理論（TNT）線形極限と Sticky Rouse

### Step 1：線形 TNT（Green–Tobolsky 極限）
- 活性鎖割合の定常値：$\alpha_0(1 - \nu_{\text{eq}}) - \beta_0 \nu_{\text{eq}} = 0 \implies \nu_{\text{eq}} = \frac{\alpha_0}{\alpha_0 + \beta_0}$。
- 構造テンソル $\mathbf{K}\mathbf{A} + \mathbf{A}\mathbf{K}^T - \beta_0(\mathbf{A} - \mathbf{I}) = 0$ に単純せん断 $K_{xy} = \dot{\gamma}$ を代入すると：
  - $yy$：$A_{yy} = 1$
  - $xy$：$\dot{\gamma} A_{yy} - \beta_0 A_{xy} = 0 \implies A_{xy} = \dot{\gamma}/\beta_0$
  - $xx$：$2\dot{\gamma} A_{xy} - \beta_0(A_{xx} - 1) = 0 \implies A_{xx} = 1 + 2(\dot{\gamma}/\beta_0)^2$
- 応力 $\boldsymbol{\sigma} = G_0 \nu_{\text{eq}}(\mathbf{A} - \mathbf{I})$ より：
  $$\sigma_{xy} = \frac{G_0 \nu_{\text{eq}}}{\beta_0}\dot{\gamma} \implies \eta_0 = \frac{G_0 \nu_{\text{eq}}}{\beta_0}, \qquad N_1 = \sigma_{xx} - \sigma_{yy} = 2\frac{G_0 \nu_{\text{eq}}}{\beta_0^2}\dot{\gamma}^2 = 2\eta_0\beta_0^{-1}\dot{\gamma}^2$$
  （緩和時間 $\tau_b = \beta_0^{-1}$ の UCM モデルと完全に一致する！）

### Step 2：Bell–Evans せん断減粘と Sticky Rouse
- **Bell–Evans 則**：せん断により網目鎖が張力 $f$ を受けると解離障壁が $f\Delta x^\dagger$ だけ低下し、解離速度 $\beta(f) = \beta_0 \exp(f\Delta x^\dagger / k_B T)$ が指数関数的に増加する。結果として活性鎖数 $\nu = \frac{\alpha_0}{\alpha_0 + \beta}$ と寿命 $\beta^{-1}$ の双方が急減し、強いせん断減粘が生じる。
- **Sticky Rouse**：1 本の鎖に $N_s$ 個のステッカーがあり、1 個の解離待ち時間 $\tau_b = \beta_0^{-1}$ の間に 1 ステップ（距離 $b_s$）だけ跳躍できるとすると、ステッカー 1 個の有効摩擦は $\zeta_s \simeq k_B T \tau_b / b_s^2$。鎖全体（$N_s$ 個のステッカー）の Rouse 緩和時間は第 2 章の $\tau_R \sim N^2$ と同じ構造で
  $$\tau_{\text{SR}} \simeq \tau_b\, N_s^2$$

### 意味チェック
- 通常の解離型過渡網目では結合が一度「切断」してから再結合するため、高温や良溶媒で $\beta \gg \alpha$ になると網目が崩壊して溶解する。一方、ビトリマー（結合交換型 CAN）は常に既存の結合へ別の官能基が割り込んで**同時に交換（associative exchange）**するため、全架橋点数が保存され、高温でも流動しながら不溶性を保つ。

---

## 導出 3：Mori-Zwanzig GLE（Volterra 方程式と Green-Kubo）

### Step 1：Volterra 積分微分方程式
$M\dot{V}(t) = -\int_0^t K(t-s)V(s)\,ds + F^R(t)$ の両辺に $V(0)$ を掛けて平衡アンサンブル平均をとる。Mori-Zwanzig 射影の構成により揺動力 $F^R(t)$ は初期速度 $V(0)$ と厳密に直交（$\langle V(0)F^R(t)\rangle = 0$）するため、速度自己相関関数 $C_v(t) = \langle V(0)V(t)\rangle$ は閉じた **Volterra 方程式** に従う：

$$M \frac{d C_v(t)}{dt} = -\int_0^t K(t - s)\,C_v(s)\,ds$$

### Step 2：ラプラス変換と Green–Kubo 関係式
両辺をラプラス変換（$\hat{f}(z) = \int_0^\infty e^{-zt} f(t)\,dt$）し、微分の法則と畳み込み定理を用いると：

$$M\left[z \hat{C}_v(z) - C_v(0)\right] = -\hat{K}(z)\,\hat{C}_v(z) \quad \Longrightarrow \quad \hat{C}_v(z) = \frac{C_v(0)}{z + \hat{K}(z)/M}$$

拡散係数は Green–Kubo 公式より $D = \int_0^\infty C_v(t)\,dt = \hat{C}_v(0)$。等分配則 $M C_v(0) = k_B T$ を代入して $z \to 0$ をとると：

$$D = \hat{C}_v(0) = \frac{M C_v(0)}{\hat{K}(0)} = \frac{k_B T}{\int_0^\infty K(t)\,dt}$$

### 意味チェック
- 粗視化変数 $Q$ の特徴時間 $\tau_Q$ に対し、積分消去した速い自由度（溶媒やモノマー局所運動）の緩和時間 $\tau_{\text{fast}}$ が十分小さい（時間スケール分離 $\tau_{\text{fast}} \ll \tau_Q$）ときのみマルコフ近似 $K(t) = 2\gamma\delta(t)$ が正当化される。高分子メルトやガラス近傍のように「遅い自由度と速い自由度の時間スケールが重なる系」では記憶核 $K(t)$ を残す必要がある。

---

## 導出 4：配列電荷指標 $\mathrm{SCD}$ と Onsager 負輸率

### Step 1：4 量体での $\mathrm{SCD}$ の手計算
$\mathrm{SCD} = \frac{1}{N}\sum_{i=2}^{N}\sum_{j=1}^{i-1} q_i q_j \sqrt{i - j}$ を $N = 4$ で全 $\binom{4}{2} = 6$ ペアについて足し上げる（距離 $1$ が 3 ペア、距離 $2$ が 2 ペア、距離 $3$ が 1 ペア）：

- **交互型 $(+1, -1, +1, -1)$**：
  - 距離 $1$：$(1,2), (2,3), (3,4)$ はすべて異符号（$-1$）$\implies -3\sqrt{1} = -3$
  - 距離 $2$：$(1,3), (2,4)$ はすべて同符号（$+1$）$\implies +2\sqrt{2}$
  - 距離 $3$：$(1,4)$ は異符号（$-1$）$\implies -1\sqrt{3}$
  $$\mathrm{SCD}_{\text{alt}} = \frac{-3 + 2\sqrt{2} - \sqrt{3}}{4} \approx \frac{-3 + 2.828 - 1.732}{4} \approx -0.476$$

- **ジブロック型 $(+1, +1, -1, -1)$**：
  - 距離 $1$：$(1,2)=+1,\ (2,3)=-1,\ (3,4)=+1 \implies +1\sqrt{1} = +1$
  - 距離 $2$：$(1,3)=-1,\ (2,4)=-1 \implies -2\sqrt{2}$
  - 距離 $3$：$(1,4)=-1 \implies -1\sqrt{3}$
  $$\mathrm{SCD}_{\text{diblock}} = \frac{1 - 2\sqrt{2} - \sqrt{3}}{4} \approx \frac{1 - 2.828 - 1.732}{4} \approx -0.890$$

ジブロック型は交互型より $|\mathrm{SCD}|$ がはるかに大きく（より強い負値）、正ブロックと負ブロックの強い静電引力によりコンパクトなグロビュールへ凝縮しやすい。

### Step 2：Onsager 負輸率 $t_+^{\text{true}} < 0$ の条件と機構
Onsager 輸送行列の正定値性（エントロピー生成 $\geq 0$）より真の伝導度 $\sigma_{\text{true}} = q^2(L_{++} + L_{--} - 2 L_{+-}) > 0$（分母は常に正）。したがって

$$t_+^{\text{true}} = \frac{L_{++} - L_{+-}}{L_{++} + L_{--} - 2 L_{+-}} < 0 \quad \Longleftrightarrow \quad L_{+-} > L_{++}$$

**物理的仕組み**：濃厚塩ポリマー電解質（例：PEO/LiTFSI）では $\mathrm{Li}^+$ が複数のアニオンに囲まれた**負帯電クラスター $[\mathrm{Li}(\mathrm{TFSI})_2]^-$** を形成する。電場をかけると、この負帯電クラスター全体が正極（アノード）側へ引き寄せられ、中の $\mathrm{Li}^+$ が本来の移動方向（負極側）とは逆向きへアニオンに引きずられて運ばれる（強い正の異種相関 $L_{+-} > L_{++}$）。結果として、電場下でのカチオンの正味フラックスが逆向きになり $t_+^{\text{true}} < 0$ が生じる。

---

## 章末まとめカード（記入例）

| 概念・モデル | 核となる数式／スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. Active Rouse（AOUP） | $T_{\text{eff}}(p) = T\left[1 + \frac{D_a/(\zeta k_B T)}{1 + \tau_a/\tau_p}\right]$ | 有色ノイズによる FDT 破綻とモード依存温度 |
| 2. TNT と Sticky Rouse | $\eta_0 = G_0\nu_{\text{eq}}/\beta_0,\ \tau_{\text{SR}} \simeq \tau_b N_s^2$ | 結合の可逆解離・張力加速（Bell）と交換流動 |
| 3. Mori-Zwanzig GLE | $M\dot{C}_v = -\int_0^t K(t-s)C_v(s)\,ds,\ D = k_B T/\hat{K}(0)$ | 速い自由度の射影消去による記憶核と FDT |
| 4. 配列 SCD と Onsager 輸率 | $\mathrm{SCD} = \frac{1}{N}\sum_{i>j} q_i q_j\sqrt{i-j},\ t_+^{\text{true}} < 0 \iff L_{+-} > L_{++}$ | 配列パターンの静電相関とイオン対・クラスター相関 |
