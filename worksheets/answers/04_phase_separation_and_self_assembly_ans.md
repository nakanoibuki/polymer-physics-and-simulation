# 第4章 ワークシート 解答・導出解説：相分離・自己組織化・界面

- **対応ワークシート**：[04_phase_separation_and_self_assembly.pdf](../04_phase_separation_and_self_assembly.pdf)
- **対応ノートブック**：[15 Flory-Huggins](../../04_phase_separation_and_self_assembly/15_flory_huggins_and_phase_diagram.ipynb) ／ [16 スピノーダル分解](../../04_phase_separation_and_self_assembly/16_spinodal_decomposition_cahn_hilliard.ipynb) ／ [17 ブロック共重合体 SCFT](../../04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb) ／ [19 高分子ブラシ](../../04_phase_separation_and_self_assembly/19_polymer_brushes_and_interfaces.ipynb)

---

## 出発点の確認（解答例）

- **高分子ブレンドが混ざらない理由**：$N$ 個のモノマーが共有結合でつながっているため独立な並進自由度が $1/N$ に激減し、混合エントロピー項 $(\phi/N)\ln\phi$ が極めて小さくなるため、ごくわずかな反発 $\chi > 2/N$ でも相分離する。
- **ミクロ相分離に留まる理由**：A ブロックと B ブロックが末端で共有結合しているため、鎖のサイズ以上の距離へ離れることができず、界面エネルギーと鎖伸長エントロピーが釣り合うナノスケール構造（ラメラ・シリンダー・球・ジャイロイド）で安定化する。

---

## 導出 1：Flory-Huggins のスピノーダル条件と臨界点

### Step 1：2 階・3 階微分（$k_B T = 1$）
$$f'(\phi) = \frac{1 + \ln\phi}{N_A} - \frac{1 + \ln(1-\phi)}{N_B} + \chi(1 - 2\phi)$$

$$f''(\phi) = \frac{1}{N_A \phi} + \frac{1}{N_B (1 - \phi)} - 2\chi, \qquad f'''(\phi) = -\frac{1}{N_A \phi^2} + \frac{1}{N_B (1 - \phi)^2}$$

### Step 2：臨界点 $(\phi_c, \chi_c)$
$f'''(\phi_c) = 0$ より $\frac{(1 - \phi_c)^2}{\phi_c^2} = \frac{N_A}{N_B}$。$\phi_c \in (0, 1)$ より正の平方根をとって

$$\frac{1 - \phi_c}{\phi_c} = \sqrt{\frac{N_A}{N_B}} \quad \Longrightarrow \quad \phi_c = \frac{\sqrt{N_B}}{\sqrt{N_A} + \sqrt{N_B}}$$

これを $f''(\phi_c) = 0$ へ代入すると：

$$2\chi_c = \frac{\sqrt{N_A} + \sqrt{N_B}}{N_A \sqrt{N_B}} + \frac{\sqrt{N_A} + \sqrt{N_B}}{N_B \sqrt{N_A}} = \left(\frac{1}{\sqrt{N_A}} + \frac{1}{\sqrt{N_B}}\right)^2 \quad \Longrightarrow \quad \chi_c = \frac{1}{2}\left(\frac{1}{\sqrt{N_A}} + \frac{1}{\sqrt{N_B}}\right)^2$$

- **対称ブレンド**（$N_A = N_B = N$）：$\phi_c = 1/2,\ \chi_c = 2/N$。
- **高分子溶液**（$N_A = N,\ N_B = 1$）：$\phi_c = \frac{1}{\sqrt{N}+1} \approx N^{-1/2}$、$\chi_c = \frac{1}{2}(1 + N^{-1/2})^2 \xrightarrow{N\to\infty} \frac{1}{2}$（$\Theta$ 点）。

### 意味チェック
- 対称ブレンドでは両成分とも並進エントロピーが $1/N$ なので $N \to \infty$ で $\chi_c \to 0$（少しでも反発があれば分離）。一方、高分子溶液では低分子溶媒の混合エントロピーが $O(1)$ で残るため、$\chi$ が $1/2$（$\Theta$ 点）を超えるまで 1 相を保てる。

---

## 導出 2：希薄展開による $\chi$ と第二ビリアル係数 $v$

### Step 1：$(1 - \phi)\ln(1 - \phi)$ の展開
$\ln(1-\phi) = -\phi - \frac{\phi^2}{2} - \frac{\phi^3}{3} - \cdots$ より

$$(1-\phi)\ln(1-\phi) = -\phi + \frac{1}{2}\phi^2 + \frac{1}{6}\phi^3 + \cdots$$

### Step 2：$f_{\text{vol}}(c)$ からの読み取り
$\chi\phi(1-\phi) = \chi\phi - \chi\phi^2$ を加えて $b^3$ で割り、$\phi = b^3 c$ を代入すると：

$$\frac{f_{\text{vol}}(c)}{k_B T} = \frac{c}{N}\ln(b^3 c) + (\chi - 1)c + \frac{1}{2}\underbrace{b^3(1 - 2\chi)}_{v}\,c^2 + \frac{1}{6}\underbrace{b^6}_{w}\,c^3 + \cdots$$

よって $v = b^3(1 - 2\chi)$、$w = b^6$。$\chi = 1/2 \iff v = 0$ が $\Theta$ 状態に対応する。

### 意味チェック
- 第 1 項「$+1$」は溶媒分子が格子サイトを奪い合う並進エントロピー由来の排除体積斥力、第 2 項「$-2\chi$」は異種（高分子–溶媒）接触エネルギー不利による実効引力。

---

## 導出 3：Cahn-Hilliard 方程式の線形安定性と $k_m$

### Step 1：分散関係
$f'(\phi_0 + \delta\phi) \approx f'(\phi_0) + f''(\phi_0)\delta\phi$ と $\nabla^2 \to -k^2$ を代入すると

$$\omega(k)\,\delta\phi = M (-k^2)\left[f''(\phi_0) - \kappa(-k^2)\right]\delta\phi \quad \Longrightarrow \quad \omega(k) = -M k^2\left[f''(\phi_0) + \kappa k^2\right]$$

### Step 2：最大成長波数 $k_m$
$f''(\phi_0) < 0$ のとき $0 < k < k_c = \sqrt{-f''(\phi_0)/\kappa}$ で $\omega(k) > 0$（不安定）。$\frac{d\omega}{d(k^2)} = -M[f''(\phi_0) + 2\kappa k^2] = 0$ より

$$k_m = \sqrt{\frac{-f''(\phi_0)}{2\kappa}} = \frac{k_c}{\sqrt{2}}$$

### 意味チェック
- 短波長（$k > k_c$）の急峻な濃度変化は界面勾配エネルギー $\frac{1}{2}\kappa |\nabla\phi|^2$ のペナルティが大きすぎて減衰し、長波長（$k \to 0$）は保存場ゆえの長距離拡散（因子 $k^2$）が遅いため、中間の $k_m$ が最速成長して共連続パターンを生む。

---

## 導出 4：強分離ラメラ周期 $D^*$ と高分子ブラシ厚 $H$

### Step 1：強分離ブロック共重合体ラメラ周期 $D^*$
$\frac{F}{k_B T} \simeq \frac{D^2}{N b^2} + \frac{\chi^{1/2} N b}{D}$ を $D$ で微分して $0$ とおく：

$$\frac{2 D}{N b^2} - \frac{\chi^{1/2} N b}{D^2} = 0 \quad \Longrightarrow \quad D^3 \simeq b^3 N^2 \chi^{1/2} \quad \Longrightarrow \quad D^* \simeq b\, N^{2/3}\,\chi^{1/6}$$

（理想鎖の $N^{1/2}$ より強く $N^{2/3}$ で伸びている！）

### Step 2：Alexander–de Gennes 高分子ブラシ厚 $H$
単位面積あたり $\sigma$ 本の鎖が厚み $H$ の層を作るとモノマー密度は $c = \sigma N / H$。1 鎖あたりの自由エネルギー $\frac{F}{k_B T} \simeq \frac{H^2}{N b^2} + v \frac{\sigma N^2}{H}$ を $H$ で微分して $0$ とおく：

$$\frac{2 H}{N b^2} - v\frac{\sigma N^2}{H^2} = 0 \quad \Longrightarrow \quad H^3 \simeq v \sigma b^2 N^3 \quad \Longrightarrow \quad H \simeq N\left(v \sigma b^2\right)^{1/3}$$

（面内での重なりを避けるため、厚みは重合度 $N^1$ に正比例して大きく伸長する！）

---

## 章末まとめカード（記入例）

| 概念・モデル | 核となる数式／スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. Flory-Huggins 臨界点 | $\phi_c = \frac{\sqrt{N_B}}{\sqrt{N_A}+\sqrt{N_B}},\ \chi_c = \frac{1}{2}(N_A^{-1/2}+N_B^{-1/2})^2$ | 連結性による混合エントロピー $1/N$ の激減 |
| 2. 希薄展開（$\chi$ と $v$ の対応） | $v = b^3(1 - 2\chi),\quad w = b^6$ | 溶媒エントロピー斥力($+1$) vs 接触不利($-2\chi$) |
| 3. Cahn-Hilliard スピノーダル | $\omega(k) = -Mk^2(f'' + \kappa k^2),\ k_m = \sqrt{-f''/2\kappa}$ | 拡散律速($k^2$)と界面勾配損($\kappa k^2$)の競合 |
| 4. ジブロック周期 & ブラシ厚 | $D^* \sim b N^{2/3}\chi^{1/6},\quad H \sim N(v\sigma)^{1/3}$ | 界面／排除体積損 vs 鎖伸長エントロピー |
