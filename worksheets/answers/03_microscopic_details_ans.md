# 第3章 ワークシート 解答・導出解説：ミクロ詳細と化学的個性

- **対応ワークシート**：[03_microscopic_details.pdf](../03_microscopic_details.pdf)
- **対応ノートブック**：[08 WLC](../../03_microscopic_details/08_semiflexible_chain_wlc.ipynb) ／ [10 粗視化 IBI](../../03_microscopic_details/10_bottom_up_coarse_graining_ibi.ipynb) ／ [12 結晶化](../../03_microscopic_details/12_polymer_crystallization.ipynb) ／ [13 電解質・トポロジー](../../03_microscopic_details/13_polyelectrolytes_and_topology.ipynb)

---

## 出発点の確認（解答例）

- **普遍性が破れてミクロ詳細が必要になる物性**：ガラス転移温度 $T_g$、融点 $T_m$・結晶構造、相溶性パラメータ $\chi$、持続長 $l_p$、ガス透過性・誘電率・イオン伝導度など。
- **全原子 MD の $\Delta t \sim 1\text{–}2\,\text{fs}$ の理由**：分子内で最も速い C–H / O–H 共有結合伸縮振動の周期が約 $10\,\text{fs}$ であり、Verlet 積分の数値安定性にはその $1/10$ 程度の刻みが必要なため（SHAKE/LINCS で水素結合長を拘束しても $2\,\text{fs}$ が上限）。

---

## 導出 1：みみず鎖（WLC）の持続長 $l_p$ とクーン長 $b = 2 l_p$

### Step 1：Kratky-Porod 式の導出
$\mathbf{R} = \int_0^L \mathbf{t}(s)\,ds$ より、対称性（$s' < s$ の 2 倍）を用いて積分する：

$$\langle \mathbf{R}^2 \rangle = 2 \int_0^L ds \int_0^s ds'\, e^{-(s - s')/l_p} = 2 l_p \int_0^L \left(1 - e^{-s/l_p}\right) ds = 2 l_p L \left[1 - \frac{l_p}{L}\left(1 - e^{-L/l_p}\right)\right]$$

### Step 2：剛体棒極限とガウス鎖極限
- **剛体棒極限（$L \ll l_p$）**：$e^{-L/l_p} \approx 1 - \frac{L}{l_p} + \frac{L^2}{2 l_p^2}$ を代入すると
  $$\langle \mathbf{R}^2 \rangle \approx 2 l_p L \left[1 - \frac{l_p}{L}\left(\frac{L}{l_p} - \frac{L^2}{2 l_p^2}\right)\right] = L^2 \quad \Longrightarrow \quad R = L$$
- **ガウス鎖極限（$L \gg l_p$）**：$l_p / L \to 0$ より $\langle \mathbf{R}^2 \rangle \approx 2 l_p L$。クーン長 $b$ の理想鎖 $\langle \mathbf{R}^2 \rangle = b L$（$L = N b$）と比較して **$b = 2 l_p$** が得られる。

### 意味チェック
- 連続な曲げ剛性をもつ WLC を強く引っ張ると、熱揺らぎによる横方向の曲げモード（波数 $q$、エネルギー $\frac{1}{2}(\kappa q^2 + f)q^2$）を抑え込む必要があり、短波長モードを積算すると伸び残りが $1 - z/L \propto (k_B T / f l_p)^{1/2} \sim f^{-1/2}$ となる（離散 FJC の $f^{-1}$ よりゆっくり飽和する）。

---

## 導出 2：ボトムアップ粗視化（PMF と IBI）

### Step 1：平均力ポテンシャル（PMF）
距離 $r$ にある 2 粒子の出現確率密度 $g(r)$ は他のすべての粒子を積分消去した有効自由エネルギー $U_{\text{PMF}}(r)$ のボルツマン因子に比例するため（$r \to \infty$ で $g \to 1, U_{\text{PMF}} \to 0$）：

$$g(r) = \exp\!\left(-\frac{U_{\text{PMF}}(r)}{k_B T}\right) \quad \Longleftrightarrow \quad U_{\text{PMF}}(r) = -k_B T \ln g(r)$$

### Step 2：IBI 更新則の符号と不動点
$$U_{k+1}(r) = U_k(r) + \alpha k_B T \ln \frac{g_k(r)}{g_{\text{target}}(r)}$$

- 距離 $r$ で現在の分布が多すぎる（$g_k(r) > g_{\text{target}}(r)$）とき、$\ln(g_k / g_{\text{target}}) > 0$ なので $U_{k+1}(r) > U_k(r)$ とポテンシャルが持ち上がり（斥力化）、粒子が集まりにくくなる。
- 収束不動点 $U_{k+1}(r) = U_k(r)$ は厳密に $g_k(r) = g_{\text{target}}(r)$ を満たす。

### 意味チェック
- 濃厚系では 2 粒子間の $g(r)$ に「周囲の第 3、第 4 の粒子を介した多体間接相関」が含まれている。そのため $U_{\text{PMF}}(r)$ をそのまま 2 体ポテンシャルとして多粒子系に入れると多体効果を二重計上してしまい、IBI による反復修正が必要になる。

---

## 導出 3：結晶化（臨界ラメラ厚 $l^*$ と Avrami 式）

### Step 1：臨界ラメラ厚 $l^*$ と Gibbs-Thomson 融点降下
$\Delta G = 2 \sigma_e A - A l \Delta h_f \frac{\Delta T}{T_m^0} \leq 0$ より（$\Delta T = T_m^0 - T > 0$）：

$$l \geq l^* = \frac{2 \sigma_e T_m^0}{\Delta h_f \Delta T}$$

これを厚み $l$ のラメラの融点 $T_m(l)$ について解くと、薄いラメラほど融点が下がる **Gibbs-Thomson 式** が得られる：

$$T_m(l) = T_m^0 \left(1 - \frac{2 \sigma_e}{\Delta h_f\, l}\right)$$

### Step 2：Avrami 式の導出
微小時間 $dt$ に生まれる拡張結晶体積 $dX_{\text{ext}}$ のうち、まだ結晶化していない領域 $(1 - X)$ に落ちる分だけが実効的に結晶化度 $X$ を増やす：

$$dX = (1 - X)\, dX_{\text{ext}} \quad \Longrightarrow \quad \int_0^X \frac{dX'}{1 - X'} = \int_0^{X_{\text{ext}}} dX_{\text{ext}}' \quad \Longrightarrow \quad -\ln(1 - X) = X_{\text{ext}}$$

$X_{\text{ext}}(t) = K t^n$ を代入して **$X(t) = 1 - \exp(-K t^n)$**。

### 意味チェック
- 伸びきり鎖結晶（$l \to \infty$）は熱力学的には最安定だが、長い鎖全体が完全にほどけて揃う核生成障壁が極めて高く速度論的に到達できない。一方、臨界厚み $l^*$ よりわずかに厚い折りたたみラメラは成長速度が極大になるため、現実の高分子結晶は速度論支配で薄いラメラを形成する。

---

## 導出 4：高分子電解質（Debye 長と Manning 凝縮）

### Step 1：Debye 遮蔽長 $\kappa_D^{-1}$
1:1 電解質では正負イオン濃度が $c_\pm = c_s e^{\mp e\psi / k_B T} \approx c_s (1 \mp e\psi / k_B T)$。Poisson 方程式 $\nabla^2 \psi = -\frac{e(c_+ - c_-)}{\varepsilon_0 \varepsilon_r} \approx \frac{2 e^2 c_s}{\varepsilon_0 \varepsilon_r k_B T}\psi$ に Bjerrum 長 $l_B = \frac{e^2}{4\pi\varepsilon_0\varepsilon_r k_B T}$ を代入すると

$$\nabla^2 \psi = 8\pi l_B c_s\,\psi \equiv \kappa_D^2 \psi \quad \Longrightarrow \quad \kappa_D^{-1} = \left(8\pi l_B c_s\right)^{-1/2}$$

### Step 2：Manning 対イオン凝縮条件 $\xi_M = l_B / b > 1$
線電荷密度 $e/b$ の無限長円柱の静電ポテンシャルは $\psi(r) = -\frac{e}{2\pi\varepsilon_0\varepsilon_r b}\ln r$。異符号 1 価対イオンの静電エネルギーは $U(r)/k_B T = 2 (l_B/b)\ln r = 2\xi_M \ln r$。円柱座標の分配積分は

$$Z \propto \int_{r_{\min}}^{R} e^{-U(r)/k_B T}\, 2\pi r\, dr \propto \int_{r_{\min}}^{R} r^{1 - 2\xi_M}\, dr$$

下限 $r_{\min} \to 0$ でこの積分が発散する条件は指数 $1 - 2\xi_M \leq -1$、すなわち **$\xi_M = l_B / b \geq 1$**。$\xi_M > 1$ のときは実効線電荷パラメータがちょうど $1$ になるまで割合 $1 - 1/\xi_M$ の対イオンが鎖表面へ凝縮する。

---

## 章末まとめカード（記入例）

| 概念・モデル | 核となる数式／スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. みみず鎖（WLC） | $\langle\mathbf{R}^2\rangle = 2 l_p L[1 - \frac{l_p}{L}(1-e^{-L/l_p})],\ b=2l_p$ | 曲げ剛性と熱揺らぎの競合（棒→ガウス鎖） |
| 2. ボトムアップ粗視化（IBI） | $U_{k+1} = U_k + \alpha k_B T \ln(g_k / g_{\text{target}})$ | 多体相関を 2 体有効力場へ反復取り込み |
| 3. 高分子結晶化（HL / Avrami） | $l^* = \frac{2\sigma_e T_m^0}{\Delta h_f \Delta T},\quad X(t) = 1 - e^{-K t^n}$ | 折りたたみ表面損と結晶化得の速度論支配 |
| 4. 高分子電解質（Debye / Manning） | $\kappa_D^2 = 8\pi l_B c_s,\quad \xi_M = l_B/b > 1$ | 塩遮蔽と強静電引力による対イオン凝縮 |
