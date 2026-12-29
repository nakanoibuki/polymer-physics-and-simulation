# 第7章 ワークシート 解答・導出解説：数理統計物理（RG・ループ・レプリカ・カスケード）

- **対応ワークシート**：[07_mathematical_statistical_physics.pdf](../07_mathematical_statistical_physics.pdf)
- **対応ノートブック**：[26 くりこみ群](../../07_mathematical_statistical_physics/26_renormalization_group_and_universality.ipynb) ／ [27 ループエントロピーと DNA 融解](../../07_mathematical_statistical_physics/27_loop_entropy_and_helix_coil.ipynb) ／ [28 レプリカ理論](../../07_mathematical_statistical_physics/28_replica_theory_and_quenched_networks.ipynb) ／ [29 カスケード理論](../../07_mathematical_statistical_physics/29_cascade_theory_and_physical_gels.ipynb)

---

## 出発点の確認（解答例）

- **$d = 4$ が上部臨界次元である理由**：$d$ 次元の理想鎖（フラクタル次元 $d_f = 2$）が自身の体積 $R^d \sim N^{d/2}$ 内で起こす自己交差数の期待値は $N^2 / R^d \sim N^{2 - d/2}$。$d > 4$ では $N \to \infty$ で $0$ へ消えるため、長鎖でも鎖同士がほとんど交差せず排除体積が irrelevant になる。
- **$\langle \ln Z \rangle$ をとる理由**：架橋構造などの乱れ $C$ は熱揺らぎよりはるかに遅く固定（quenched）されているため、自由エネルギーのような示量変数（$F(C) = -k_B T \ln Z(C)$）が自己平均性（self-averaging）を持つ。一方、分配関数 $Z = e^{-F/k_B T}$ 自体は指数関数的に揺らぎ、稀な低エネルギー配置が $\langle Z \rangle$ を支配してしまうため不適切。

---

## 導出 1：くりこみ群（1-loop $\epsilon$ 展開と実空間 RG）

### Step 1：Wilson–Fisher 固定点と 1-loop $\nu$
$\beta(u) = \epsilon u - 8 u^2 = u(\epsilon - 8 u) = 0$ の解は、ガウス固定点 $u = 0$ と非自明な Wilson–Fisher 固定点 **$u^* = \epsilon / 8$**（$d < 4 \iff \epsilon > 0$ で物理的 $u^* > 0$）。

安定性を調べると：
$$\beta'(u) = \epsilon - 16 u \quad \Longrightarrow \quad \beta'(0) = \epsilon > 0 \text{（不安定）}, \qquad \beta'(u^*) = -\epsilon < 0 \text{（赤外安定）}$$

長スケール（$\ell \to \infty$）で結合定数は必ず $u^*$ へ吸い込まれ、1-loop 指数は
$$\nu = \frac{1}{2} + \frac{u^*}{2} = \frac{1}{2} + \frac{\epsilon}{16} \xrightarrow{d=3\,(\epsilon=1)} \frac{9}{16} = 0.5625$$

### Step 2：実空間 RG の臨界指数 $\nu_b$
固定点 $K^* = R_b(K^*)$ 近傍で $K' - K^* \approx \lambda_b (K - K^*)$（固有値 $\lambda_b = R_b'(K^*)$）。一方、相関長は臨界点近傍で $\xi(K) \sim |K - K^*|^{-\nu}$ であり、長さスケール $b$ 倍の粗視化で $\xi(K') = \xi(K)/b$ となるから：

$$\frac{\xi(K)}{b} = \xi(K') \sim |K' - K^*|^{-\nu} = \lambda_b^{-\nu} |K - K^*|^{-\nu} \sim \lambda_b^{-\nu} \xi(K)$$

よって $b = \lambda_b^\nu$、両辺の対数をとって **$\nu_b = \frac{\ln b}{\ln R_b'(K^*)}$**。

### 意味チェック
- 1-loop $\epsilon$ 展開は $\epsilon = 4 - d = 1$ を微小量とみなした 1 次打ち切り（漸近級数）のため $0.5625$ に留まる。Flory 理論は伸長エントロピーと平均場 2 体斥力の誤差が偶然相殺して $0.600$ と近いが、厳密な揺らぎを含んでいない。精密な多ループ Borel 総和や大規模 MC では $\nu \approx 0.587597$。

---

## 導出 2：Poland-Scheraga モデルと転移次数の分類

### Step 1：極条件の書き換え
大分配関数の発散（熱力学極限での自由エネルギー支配極）条件 $U(z^*) V(z^*) = 1$ に $U(z) = \frac{w z}{1 - w z}$ と $V(z) = \sigma\,\mathrm{Li}_c(z)$ を代入すると：

$$\frac{w z^*}{1 - w z^*} \cdot \sigma\,\mathrm{Li}_c(z^*) = 1 \quad \Longrightarrow \quad \frac{1}{w z^*} - 1 = \sigma\,\mathrm{Li}_c(z^*) \quad \Longrightarrow \quad w z^* = \frac{1}{1 + \sigma\,\mathrm{Li}_c(z^*)}$$

### Step 2：$z^* \to 1^-$ での転移次数分類
ヘリックス分率 $\theta(w) = \frac{w}{z^*}\frac{\partial z^*}{\partial w}$（またはノート 27 の式）は

$$\theta(w) = \frac{1}{1 + \dfrac{1 - w z^*}{w z^*}\cdot\dfrac{z^* \mathrm{Li}_{c-1}(z^*)}{\mathrm{Li}_c(z^*)}}$$

融解点 $z^* \to 1^-$ でのポリログの収束性（$\mathrm{Li}_s(1) = \zeta(s)$ は $s > 1$ で有限、$s \leq 1$ で $+\infty$ に発散）より：

1. **$c \leq 1$**：$\mathrm{Li}_c(1) = \infty$ なので $w z^* \to 0$ となる $w_c > 0$ が存在せず、$z^*$ は常に $1$ 未満に留まり**相転移なし**。
2. **$1 < c \leq 2$**：$\mathrm{Li}_c(1) = \zeta(c) < \infty$ なので有限温度 $w_c = \frac{1}{1 + \sigma\zeta(c)}$ で $z^* = 1$ に到達（融解転移あり）。しかし $\mathrm{Li}_{c-1}(1) = \infty$ なので $z^* \to 1^-$ で分母が発散し $\theta(w_c) \to 0$ と連続的に消える（**2 次／連続転移**）。
3. **$c > 2$**：$\mathrm{Li}_c(1)$ も $\mathrm{Li}_{c-1}(1)$ も両方有限のため、$z^* \to 1^-$ でも $\theta(w_c) > 0$ の有限値から $0$ へ不連続に跳ぶ（**1 次転移**）。

### 意味チェック
- 排除体積があるとループ同士およびループと二重鎖幹が重なれないため、大きなループの統計重みがさらに削られ $c$ が $3/2$ から $c \approx 2.12 > 2$ へ増大する。これにより巨大なループを作るエントロピー損が大きくなり、一気に全鎖が解ける 1 次転移へ切り替わる（Kafri–Mukamel–Peliti 2000）。

---

## 導出 3：レプリカトリックと Jensen 不等式

### Step 1：レプリカ恒等式
$$Z^n = \exp(n \ln Z) = 1 + n \ln Z + \frac{1}{2}n^2(\ln Z)^2 + O(n^3)$$

乱れ平均 $\langle \cdot \rangle$ をとって $1$ を引き $n$ で割ってから $n \to 0$ をとると：

$$\frac{\langle Z^n \rangle - 1}{n} = \langle \ln Z \rangle + O(n) \quad \Longrightarrow \quad \langle \ln Z \rangle = \lim_{n \to 0} \frac{\langle Z^n \rangle - 1}{n}$$

（実用的には自然数 $n = 1, 2, 3, \dots$ で $n$ 個の独立な系（レプリカ）の積 $\langle Z^n \rangle$ を計算し、$n \to 0$ へ解析接続する。）

### Step 2：Jensen 不等式による大小関係
$f(x) = \ln x$ は $f''(x) = -1/x^2 < 0$ より上に凸（concave）なので、任意の正の確率変数 $Z > 0$ に対して Jensen の不等式 $\langle \ln Z \rangle \leq \ln \langle Z \rangle$ が成り立つ。両辺に $-k_B T < 0$ を掛けると不等号が反転し：

$$F_{\text{quench}} = -k_B T \langle \ln Z \rangle \;\geq\; -k_B T \ln \langle Z \rangle = F_{\text{ann}}$$

### 意味チェック
- 焼きなまし平均 $F_{\text{ann}}$ は「乱れ（架橋配置など）自体も熱平衡で都合の良い配置へ自由に組み替えられる」と仮定することに相当する。自由度が増える（拘束が緩む）ため、実際の焼き入れ系より必ず低い自由エネルギーを与える。

---

## 導出 4：カスケード理論（消滅確率と臨界指数 $\beta = 1$）

### Step 1：自己無撞着方程式とゲル化点
- $u = F_1(u) = (1 - p + p u)^{f-1}$ は「結合の先にいるモノマーの残り $f - 1$ 本の枝がすべて有限で途切れる確率（部分木消滅確率）」。
- ランダムに選んだルートモノマーの全 $f$ 本の枝が有限で途切れる（ゾルに属する）確率は $w_{\text{sol}} = F_0(u) = (1 - p + p u)^f$ なので、ゲル分率は **$w_{\text{gel}} = 1 - F_0(u)$**。
- 自明解 $u = 1$（全ゾル）から非自明解 $u < 1$ が分岐するのは、$u = 1$ での傾き $F_1'(1) = (f - 1)p$ が $1$ を超えるとき、すなわち **$p_c = \frac{1}{f - 1}$**。

### Step 2：$p = p_c + \delta$ 近傍の展開と $\beta = 1$
$u = 1 - \varepsilon$（$0 < \varepsilon \ll 1$）を $u = (1 - p\varepsilon)^{f-1}$ へ代入し $\varepsilon^2$ まで展開する：

$$1 - \varepsilon = 1 - (f - 1)p\varepsilon + \frac{(f - 1)(f - 2)}{2}p^2 \varepsilon^2 + O(\varepsilon^3)$$

両辺から $1$ を引き $\varepsilon > 0$ で割ると（$p_c = \frac{1}{f-1}$ を用いて $(f-1)p - 1 = (f-1)\delta$）：

$$\frac{(f - 1)(f - 2)}{2}p^2 \varepsilon = (f - 1)\delta \quad \Longrightarrow \quad \varepsilon \approx \frac{2(f - 1)^2}{f - 2}\,\delta \sim (p - p_c)^1 \quad (f \geq 3)$$

したがってゲル分率は（$p \approx p_c = \frac{1}{f-1}$ として）：

$$w_{\text{gel}} = 1 - (1 - p\varepsilon)^f \approx f p_c \varepsilon \approx \frac{2 f (f - 1)}{f - 2}\,(p - p_c)^1 \sim (p - p_c)^1$$

よって平均場（Bethe 格子）のゲル分率臨界指数は **$\beta = 1$** となる（3 次元パーコレーションでは $\beta \approx 0.418$）。

---

## 章末まとめカード（記入例）

| 概念・モデル | 核となる数式／スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. くりこみ群（$\epsilon$ 展開・実空間） | $u^* = \epsilon/8,\ \nu = \frac{1}{2}+\frac{\epsilon}{16},\ \nu_b = \frac{\ln b}{\ln R_b'(K^*)}$ | 粗視化流の赤外安定固定点が普遍指数を決める |
| 2. Poland-Scheraga（$\mathrm{Li}_c$） | $U(z^*)V(z^*)=1$；$c\leq 1$ なし、$1<c\leq 2$ 二次、$c>2$ 一次 | ループ閉鎖エントロピー指数 $c$ が転移次数を決定 |
| 3. レプリカ法と Jensen 不等式 | $\langle\ln Z\rangle = \lim_{n\to 0}\frac{\langle Z^n\rangle - 1}{n},\ F_{\text{quench}}\geq F_{\text{ann}}$ | 固定乱れ（quenched）の厳密な自由エネルギー平均 |
| 4. カスケード理論（母関数・$\beta$） | $u = (1-p+pu)^{f-1},\ w_{\text{gel}} = 1 - F_0(u) \sim (p-p_c)^1$ | 分岐過程の母関数によるゲル分率・活性鎖密度計算 |
