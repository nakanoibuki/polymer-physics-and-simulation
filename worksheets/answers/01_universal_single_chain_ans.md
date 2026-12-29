# 第1章 ワークシート 解答・導出解説：単一鎖の普遍性とスケーリング

- **対応ワークシート**：[01_universal_single_chain.pdf](../01_universal_single_chain.pdf)
- **対応ノートブック**：[01 理想鎖とエントロピー弾性](../../01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb) ／ [02 排除体積鎖と自己相似性](../../01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb) ／ [03 ブロブ概念と溶媒の質](../../01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb)

---

## 記号の約束（高分子スケーリング物理の標準記法）

| 記号 | 意味 | 具体例 |
| :---: | :--- | :--- |
| $=$ | 無次元数値係数まで含めた**厳密な等式** | $\langle \mathbf{R}^2 \rangle = N b^2$、$\mathbf{f} = \frac{3 k_B T}{N b^2}\mathbf{R}$ |
| $\approx$ | 高次項を落とした**近似等式** | $\alpha_R^2 \approx 1 + \frac{4}{3} z$（$|z| \ll 1$） |
| $\simeq$ | $O(1)$ の無次元係数だけを省いた**物理的等式**（次元とパラメータはすべて残す） | $\xi_f \simeq k_B T / f$、$g_T \simeq (b^3 / |v|)^2$ |
| $\sim$ | 定数因子も省いて**着目変数のべき乗依存性**だけを表すスケーリング | $R_F \sim N^{3/5}$、$R \sim f^{2/3}$ |

---

## 出発点の確認（解答例）

- **理想鎖（FJC）が無視している2つの要素**：
  1. **モノマー同士の排除体積効果**（離れたモノマー同士が空間的に重なってもよい）
  2. **局所的な曲げ剛性・ボンド角相関**（隣り合うボンドが完全に無相関な方向を向ける）
- **ドジャンの普遍性とは**：
  クーン長 $b$（あるいは持続長 $l_p$）より十分大きい長さスケールでは、**具体的な化学構造やモノマー形状の細部（ミクロな詳細）が消え**、スケーリング指数（$\nu$ など）が普遍的な値に収束する性質。

---

## 導出 1：理想鎖の末端間ベクトル $\mathbf{R}$ とエントロピーバネ定数

### Step 1：$\langle \mathbf{R}^2 \rangle = N b^2$ の導出

末端間ベクトル $\mathbf{R} = \sum_{i=1}^{N} \mathbf{r}_i$ の内積を展開して平均をとる：

$$\langle \mathbf{R}^2 \rangle = \langle \mathbf{R} \cdot \mathbf{R} \rangle = \sum_{i=1}^{N} \sum_{j=1}^{N} \langle \mathbf{r}_i \cdot \mathbf{r}_j \rangle$$

無相関の仮定 $\langle \mathbf{r}_i \cdot \mathbf{r}_j \rangle = b^2 \delta_{ij}$ より、$i \neq j$ の交差項がすべて消えて $i = j$ の $N$ 項だけが残る：

$$\langle \mathbf{R}^2 \rangle = \sum_{i=1}^{N} b^2 = N b^2 \quad \Longrightarrow \quad R_{\mathrm{rms}} \equiv \langle \mathbf{R}^2 \rangle^{1/2} = b N^{1/2}$$

### Step 2：エントロピー復元力ベクトル $\mathbf{f} = \dfrac{3 k_B T}{N b^2}\mathbf{R}$ の導出

3次元ベクトル分布 $P(\mathbf{R})$ の対数からエントロピー $S(\mathbf{R})$ を計算する（スカラー距離 $R$ ではなくベクトル $\mathbf{R}$ で統一しているため、球殻ヤコビアン $4\pi R^2$ を持ち込む必要がなく簡潔かつ厳密になる）：

$$S(\mathbf{R}) = k_B \ln P(\mathbf{R}) + \mathrm{const.} = k_B \left[\frac{3}{2}\ln\!\left(\frac{3}{2\pi N b^2}\right) - \frac{3 \mathbf{R}^2}{2 N b^2}\right] + \mathrm{const.} = S_0 - \frac{3 k_B}{2 N b^2} \mathbf{R}^2$$

理想鎖では配座を変えても内部エネルギー $U_0$ が変わらないため、Helmholtz 自由エネルギー $F(\mathbf{R}) = U_0 - T S(\mathbf{R})$ は

$$F(\mathbf{R}) = F_0 + \frac{3 k_B T}{2 N b^2} \mathbf{R}^2 \qquad (F_0 \equiv U_0 - T S_0)$$

末端間ベクトルを $\mathbf{R}$ に保つための復元力ベクトル $\mathbf{f}$ は勾配をとって次式となる：

$$\mathbf{f} = \frac{\partial F}{\partial \mathbf{R}} = \frac{3 k_B T}{N b^2} \mathbf{R}$$

### 意味チェック
- **なぜ温度 $T$ を上げると硬くなるのか？**：復元力が結合エネルギーではなく**熱運動（エントロピー項 $-T S(\mathbf{R})$）**に由来するため。高温ほど鎖は激しく揺らいで「配座数の多い丸まった状態」へ戻ろうとするため、バネ定数 $k_{\mathrm{ent}} = 3 k_B T / (N b^2)$ が $T$ に比例して増大する。

---

## 導出 2：Flory 型スケーリングによる排除体積指数 $\nu_F = \dfrac{3}{d+2}$

### Step 1：Flory 自由エネルギーの最小化

$$\frac{F(R)}{k_B T} \simeq \frac{R^2}{N b^2} + v \frac{N^2}{R^d}$$

$R$ で微分して $= 0$ とおくと：

$$\frac{\partial}{\partial R}\!\left(\frac{F(R)}{k_B T}\right) = \frac{2 R}{N b^2} - d v \frac{N^2}{R^{d+1}} = 0 \quad \Longrightarrow \quad R^{d+2} = \frac{d}{2} v b^2 N^3$$

両辺を $\dfrac{1}{d+2}$ 乗すると：

$$R_F \simeq \left(v b^2\right)^{\frac{1}{d+2}} N^{\frac{3}{d+2}} \quad \Longrightarrow \quad R_F \sim N^{\nu_F},\qquad \nu_F = \frac{3}{d+2}$$

### Step 2：各空間次元 $d$ での比較

| 空間次元 | Flory 値 $\nu_F = 3/(d+2)$ | 厳密値 / 高精度値 | コメント |
| :---: | :---: | :---: | :--- |
| 1次元 | $1$ | $1$（厳密） | 折り返せないため完全伸長 |
| 2次元 | $3/4 = 0.75$ | $3/4 = 0.75$（厳密, Nienhuis） | 強い排除体積効果 |
| 3次元 | $3/5 = 0.60$ | $0.5876$（RG / Pivot MC） | 約 2% 誤差の好近似 |
| 4次元 | $1/2 = 0.50$ | $1/2 = 0.50$（対数補正あり） | 上部臨界次元 $d_c = 4$ |

### 極限・位置づけチェック
- **$d = 4$ の意味**：理想鎖（$R \sim N^{1/2}$）の2体接触数 $\sim N^2 / R^d \sim N^{2 - d/2}$ は $d > 4$ で $N \to \infty$ のとき $0$ になる。4次元以上では鎖がほとんど自己交差しないため排除体積が無関係（irrelevant）となり、厳密に理想鎖（$\nu = 1/2$）になる。
- **「誤差の相殺」と言われる理由**：Flory 自由エネルギーは①弾性エネルギー $R^2/(Nb^2)$ の過大評価と、②相関を無視した平均場2体斥力 $v N^2/R^d$ の過大評価が偶然ほぼ打ち消し合って $\nu_F = 0.60$ を与えている。そのため現代では「精緻な状態方程式」ではなく**スケーリング指数を見積もる発見的手法**として位置づけられ、定量理論は繰り込み群（[26](../../07_mathematical_statistical_physics/26_renormalization_group_and_universality.ipynb)）や数値計算（[02](../../01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb)）が担う。

---

## 導出 3：二定数パラメータ $z$・熱ブロブ $\xi_T$・貧溶媒グロビュール

### Step 1：熱ブロブ $g_T, \xi_T$ と二定数理論の Fixman パラメータ $z$

3次元でモノマー数 $g$ の部分鎖がまだ理想鎖（$r \simeq b g^{1/2}$）として振る舞うとき、体積 $r^3$ 内の2体相互作用エネルギーを $r \simeq b g^{1/2}$ で書き換えると：

$$\frac{|U_{\mathrm{int}}(g)|}{k_B T} \simeq \frac{|v| g^2}{r^3} \simeq \frac{|v| g^2}{(b g^{1/2})^3} = \frac{|v|}{b^3} g^{1/2} \simeq \frac{|v|}{b^4} r$$

この式が「$r$ が小さいほど（$g$ が小さいほど）相互作用エネルギーは**小さく**なる」ことを明快に示している。$|U_{\mathrm{int}}(g_T)| / k_B T \simeq 1$ とおいて**熱ブロブ（thermal blob）**のモノマー数 $g_T$ とサイズ $\xi_T$ を解く：

$$\frac{|v|}{b^3} g_T^{1/2} \simeq 1 \quad \Longrightarrow \quad g_T \simeq \left(\frac{b^3}{|v|}\right)^2,\qquad \xi_T \simeq b g_T^{1/2} \simeq \frac{b^4}{|v|}$$

鎖全体（$N$ モノマー）に含まれる熱ブロブの個数 $N / g_T$ を評価すると：

$$\frac{N}{g_T} \simeq \left(\frac{|v|}{b^3} N^{1/2}\right)^2 \simeq z^2$$

ここに現れる単一の無次元パラメータ

$$z = \left(\frac{3}{2\pi b^2}\right)^{3/2} v N^{1/2} \simeq \frac{v}{b^3} N^{1/2}$$

が **二定数理論（Two-Parameter Theory / Fixman パラメータ）** の主役である。希薄溶液の膨張因子 $\alpha = R / (b N^{1/2})$ などの無次元普遍量は、非摂動鎖サイズ $N b^2$ と排除体積 $v$ の2定数だけから決まる $z$ の普遍関数 $\alpha(z)$ となる：
- $|z| \ll 1$（$N \ll g_T$）：鎖全体が1個の熱ブロブ内に収まり**理想鎖（$\Theta$領域）**（$R \sim N^{1/2}$）。
- $z \gg 1$（$N \gg g_T,\ v > 0$）：熱ブロブ $N/g_T$ 個が良溶媒 SAW を作り $R \simeq \xi_T (N/g_T)^\nu \sim N^\nu$。

### Step 2：貧溶媒グロビュール（$v = -|v| < 0$）

貧溶媒では2体引力 $-|v| N^2 / R^3$ と3体斥力 $+w N^3 / R^6$（$w > 0$）が釣り合う：

$$\frac{\partial}{\partial R}\!\left(-|v|\frac{N^2}{R^3} + w \frac{N^3}{R^6}\right) = 3 |v| \frac{N^2}{R^4} - 6 w \frac{N^3}{R^7} = 0 \quad \Longrightarrow \quad R^3 = \frac{2 w}{|v|} N$$

したがって

$$R \simeq \left(\frac{w}{|v|}\right)^{1/3} N^{1/3} \sim N^{1/3}$$

となり、内部モノマー密度 $c = N/R^3 \simeq |v|/(2w)$ が $N$ に依らず一定の球状液滴（グロビュール）が形成される。

### 意味チェック
- **なぜ $r < \xi_T$ の短距離ほど相互作用が弱いのか？**：分母の $r^3$ より分子の $g^2 \propto (r^2)^2 = r^4$ の減少の方が速いため、$g^2/r^3 \propto r^{+1}$ となり短距離ほど $k_B T$ より小さくなる（3次元が $d_c = 4$ より低いことの直接的な帰結）。
- **貧溶媒で3体項 $w$ が不可欠な理由**：2体引力 $-|v| N^2 / R^3$ だけでは $R \to 0$ で $F \to -\infty$ へ崩壊してしまうため、有限密度を保つ最低次の斥力として3体項 $w c^3$ が物理的に必須となる。

---

## 導出 4：Pincus の張力ブロブによる非線形伸長 $R \sim f^{2/3}$

### Step 1：エントロピー復元力との釣り合いから $\xi_f$ を導く

サイズ $\xi_f$ の部分鎖の線形エントロピーバネ定数は $k_{\mathrm{eff}} \simeq k_B T / \xi_f^2$ なので、この部分鎖を自身のサイズ $\xi_f$ だけ変形させる**固有エントロピー復元力**は

$$f_{\mathrm{ent}} \simeq k_{\mathrm{eff}} \, \xi_f \simeq \frac{k_B T}{\xi_f}$$

である。外から掛ける張力 $f$ とこの復元力 $f_{\mathrm{ent}}$ がちょうど釣り合うスケールが**張力ブロブサイズ $\xi_f$** を決める：

$$f \simeq \frac{k_B T}{\xi_f} \quad \Longleftrightarrow \quad \xi_f \simeq \frac{k_B T}{f} \quad (\text{等価に } f \xi_f \simeq k_B T)$$

### Step 2：ブロブ内 SAW ＋ ブロブ外直列配列から $R(f)$ を導く

1. ブロブ内（$r < \xi_f$）ではエントロピー弾性が勝って等方的な良溶媒鎖に従うため、$\xi_f \simeq b g^\nu$ より1ブロブ内のモノマー数は
   $$g \simeq \left(\frac{\xi_f}{b}\right)^{1/\nu} \simeq \left(\frac{k_B T}{f b}\right)^{1/\nu}$$
2. 鎖全体には $N / g$ 個のブロブが張力方向に直列に並ぶため：
   $$R \simeq \frac{N}{g}\,\xi_f = N b \left(\frac{\xi_f}{b}\right)^{1 - 1/\nu} = N b \left(\frac{f b}{k_B T}\right)^{\frac{1 - \nu}{\nu}}$$
3. それぞれの指数を代入すると：
   - **良溶媒（Flory 値 $\nu = 3/5$）**：$\dfrac{1 - 3/5}{3/5} = \dfrac{2}{3} \implies R \sim N f^{2/3}$（非線形 Pincus 伸長）
   - **理想鎖（$\nu = 1/2$）**：$\dfrac{1 - 1/2}{1/2} = 1 \implies R \sim N f^1$（導出1の線形フック則を厳密に回復！）

---

## 章末まとめカード（記入例）

| 状態・モデル | サイズ／伸長スケーリング | 支配する物理（一言メモ） |
| :--- | :--- | :--- |
| 1. 理想鎖（ガウス鎖 / $\Theta$点） | $\langle\mathbf{R}^2\rangle = Nb^2,\quad \mathbf{f} = \frac{3k_BT}{Nb^2}\mathbf{R}$ | ランダムウォーク・エントロピー弾性のみ |
| 2. 良溶媒 SAW ＆ 二定数 $z$・熱ブロブ | $R_F \sim N^\nu$ ($\nu_F=\frac{3}{d+2}$)、$z \simeq \frac{v}{b^3}N^{1/2}$、$\xi_T \simeq \frac{b^4}{|v|}$ | 弾性 vs 2体斥力（$N/g_T \simeq z^2$ で普遍記述） |
| 3. 貧溶媒 グロビュール | $R \simeq (w/|v|)^{1/3} N^{1/3} \sim N^{1/3}$ | 2体引力 vs 3体斥力（一定密度の球） |
| 4. Pincus 張力ブロブ（良溶媒） | $\xi_f \simeq \frac{k_BT}{f},\quad R \sim N f^{(1-\nu)/\nu} \sim f^{2/3}$ | $f$ とブロブ内エントロピー復元力 $k_BT/\xi_f$ の釣合 |
