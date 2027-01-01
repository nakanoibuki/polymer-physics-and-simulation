# 高分子の理論とシミュレーション：全体地図と原理体験ノートブック集

高分子物理学および高分子シミュレーションの主流な理論・計算手法を、**「どんな時に使えて、どこまで分かるのか」「どういう原理で動いているのか」**が俯瞰できるように体系化したリファレンス＆最小実装集です。

> **現在のステータス**：全8章・33事例すべてについて、6部構成の理論解説・最小シミュレーション実装・定量物理チェック・実行結果（標準出力とグラフ画像）の埋め込みまで完了・検証済みです。さらに **21 枚の模式図・概念図** と **3 本の物理シミュレーションアニメーション GIF**（`images/` 配下）、および全章横断の **[総まとめチートシート（CHEATSHEET.md）](./CHEATSHEET.md)** を完備しています。GitHub や Google Colab（各リンク横のバッジ）から開けば、再実行しなくてもすぐにすべての図表・アニメーション・検証ログを閲覧できます。

- **クイックリファレンス**：全8章の主要数式・スケーリング指数・無次元数・手法選定表を1ページにまとめた **[CHEATSHEET.md](./CHEATSHEET.md)** もあわせてご活用ください。
- **参考文献ガイド**：定番教科書・アイデア初出の原著論文・近年の最新研究を全8章・33事例に対応づけて整理した **[REFERENCES.md](./REFERENCES.md)** を用意しています。
- **今後の研究潮流（2027〜2031）**：2024〜2026 年の主要ロードマップ・大総説をもとに今後 5 年の重要方向性をまとめた **[FUTURE_DIRECTIONS.md](./FUTURE_DIRECTIONS.md)** もあわせてご覧ください。
- **手書き理論ワークシート（全8章完結）**：紙やタブレットに手で式変形を書いて頭に入れるための A4×2ページ演習 PDF と解答解説（全8章・計32導出）を **[worksheets/README.md](./worksheets/README.md)** にまとめています。
- **OCTA 実装対応ガイド**：本コレクション全33事例をソフトマテリアル統合シミュレータ **OCTA**（COGNAC / SUSHI / PASTA / NAPLES / MUFFIN / KAPSEL）へ移行する際のエンジン選定・設定対応を **[OCTA_GUIDE.md](./OCTA_GUIDE.md)** にまとめています。

---

## 本コレクションの設計思想：ドジャン（de Gennes）的「普遍性」からの出発

高分子科学には、量子化学・全原子シミュレーションから連続体力学まで広大なスケールが存在します。しかし、下から順に原子の詳細を積み上げるだけでは「なぜ高分子には特有の美しい法則があるのか」「なぜ単純な粗視化モデルが現実のプラスチックやゴムを言い当てられるのか」が見えにくくなります。

そこで本コレクションでは、P.-G. de Gennes の名著 *Scaling Concepts in Polymer Physics* の哲学に倣い、**「長くて・つながっていて・曲がりやすいひも（long, connected, flexible chain）」としての普遍性（Universality）**を幹に据え、そこから2つの方向へ広がる構成をとっています。

```mermaid
flowchart TB
    CORE["【第1部：普遍性の幹】<br/>長くて曲がりやすいひもの物理<br/>理想鎖・排除体積・ブロブ・遮蔽・Rouse/Zimm・レプテーション"]
    MICRO["【第2部：ミクロ方向へ潜る (Zooming In)】<br/>普遍性が破れる領域と化学的個性<br/>持続長(WLC)・全原子MD・粗視化(IBI)・Tg・結晶化・電解質・MLIP"]
    MACRO["【第3部：マクロ現象へ広がる (Zooming Out)】<br/>鎖の集合体が生む構造・流動・力学<br/>相分離・SCFT・DPD・ブラシ・粘弾性・ゲル化・ゴム弾性・破壊"]

    CORE -->|"化学種・局所構造を取り戻す"| MICRO
    CORE -->|"多数鎖・界面・流動・架橋へ展開"| MACRO
```

*※ 上図の3部構成を本編の幹とし、後半に数理統計力学の深掘り（補論・第7章）と近年の非平衡・動的網目フロンティア（発展・第8章）を配置しています。*

- **第1部（普遍性の幹）**：化学式の違いを忘れたスケールで成立するスケーリング則・ブロブ描像・絡み合いの本質を掴みます。
- **第2部（ミクロ方向へ）**：普遍指数だけでは決まらない「具体的な材料の $T_g$、硬さ、相溶性 $\chi$、結晶構造、静電効果」を扱うためにミクロ詳細へ潜ります。
- **第3部（マクロ現象へ）**：長い鎖が多数集まり、混ざり、流れ、架橋されることで立ち現れる相分離・自己組織化・粘弾性・ゴム・ゲル・破壊を辿ります。
- **補論・第7章（数理統計力学の深化）**：普遍性の数学的根拠である繰り込み群（RG）と、高分子統計力学を特徴づける「ループ・レプリカ・カスケード」の3大理論を独立して深掘りします。
- **発展・第8章（非平衡・動的網目・フロンティア基礎）**：今後 5 年（2027〜2031 年）の最前線研究の土台となるアクティブ鎖・過渡網目（TNT）／ヴィトリマー・Mori-Zwanzig 粗視化（GLE）・配列制御＆相関イオン輸送を最小実装で押さえます。

---

## 各ノートブック（`.ipynb`）の統一構成

すべての事例ノートブックは、手法同士を比較しやすいよう以下の6部構成で統一しています。

1. **概要・いつ使うか**：適用スケール、対象系、得意な問い
2. **基本原理と数式**：核となる仮定、支配方程式、物理的直観
3. **この手法で何が分かるか**：出力される物理量・スケーリング則・相図など
4. **原理を掴む最小シミュレーション**：ブラックボックスを避け、数式と1対1対応する Python（`numpy` / `scipy` / `matplotlib` のみ）による最小実装と可視化
5. **限界と次の手法への接続**：どの仮定が破綻するか、次にどの理論・手法へ進むべきか
6. **補足：本格的にやるとどこまでできるか**：実研究・産業で使われる代表ソフト（LAMMPS, GROMACS, HOOMD-blue, OCTA/SUSHI, ESPResSo等）、到達スケール、最先端応用、現在のボトルネック

### 数式記号の約束（ノートブック・チートシート・ワークシート共通）

本コレクション全体で、等号・近似・スケーリング記号を次の意味で使い分けています。

- **$=$**：無次元係数まで含めて厳密な等式（例：$\langle \mathbf{R}^2 \rangle = N b^2$、$b = 2 l_p$）
- **$\approx$**：高次項の打ち切りや数値近似を含む近似等式（例：$\ln(1-\phi) \approx -\phi - \frac{1}{2}\phi^2$、$\nu \approx 0.588$）
- **$\simeq$**：$O(1)$ の無次元数値係数を省いた物理的等式（次元と物理パラメータは残す。例：$\tau_d \simeq L_{\text{tube}}^2 / D_{\text{tube}}$）
- **$\sim$**：着目変数へのべき乗スケーリング（オーダー評価。例：$R \sim N^{\nu}$、$\tau_d \sim N^3$）
- **$\propto$**：比例関係（比例定数を省いて依存関係のみを示す。例：$G \propto \nu k_B T$、$G_c \propto G^{-1/2}$）

---

## 空間・時間スケールと手法の全体マップ

| スケール帯 | 空間スケール | 時間スケール | 主な自由度 | 代表的な理論・手法 | 本コレクションの該当事例 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **電子・原子（ミクロ）** | $0.1\text{–}10\,\text{nm}$ | $10^{-15}\text{–}10^{-6}\,\text{s}$ | 原子・電子・結合角 | 全原子MD、DFT、MLIP | `09`, `11`, `12`, `14` |
| **セグメント・単鎖〜溶融体** | $1\text{–}100\,\text{nm}$ | $10^{-9}\text{–}10^{-2}\,\text{s}$ | クーンセグメント、ビーズ | 理想鎖/SAW、MC、粗視化MD (KG/IBI)、Rouse/Zimm、管モデル | `01`–`08`, `10`, `13` |
| **メソスケール（ドメイン）** | $10\,\text{nm}\text{–}10\,\mu\text{m}$ | $10^{-6}\text{–}10^{1}\,\text{s}$ | 粗視化粒子、濃度場 | Flory-Huggins、SCFT、DPD、Phase-Field (Cahn-Hilliard)、ブラシ理論 | `15`–`19` |
| **マクロ（連続体・ネットワーク）** | $1\,\mu\text{m}\text{–}1\,\text{m}$ | $10^{-3}\text{–}10^{6}\,\text{s}$ | 応力テンソル、ひずみ場、架橋網目 | 粘弾性構成則、超弾性体、パーコレーション、Flory-Rehner、破壊モデル | `20`–`25` |
| **数理統計力学（スケール横断）** | 単鎖〜臨界点・網目全体 | 平衡統計・臨界現象 | 粗視化流れ、ループ重み、レプリカ場、分岐確率母関数 | 繰り込み群（RG）、Poland-Scheraga、Deam-Edwards、カスケード理論 | `26`–`29` |
| **非平衡・動的網目・フロンティア** | 単鎖・イオン対〜連続体 | 非平衡・反応・記憶 | アクティブ雑音、動的架橋、記憶核、配列・イオン相関 | Active Rouse、TNT / Sticky Rouse / ヴィトリマー、Mori-Zwanzig GLE、SCD / Onsager SPE | `30`–`33` |

---

## 「目の前で起きている現象・実験上の疑問」からの逆引きガイド

合成・配合・分析・成形加工の現場で実際に出会う現象や疑問から、**「どの理論・手法で説明できるか」**を直接引ける逆引き表です（各ノートブックの第1節冒頭には、その理論を実測データの説明に使った**実験論文の実例**も記載しています）。

| 目の前で起きている現象・実験上の疑問 | 背後にある物理・まず開くべき理論／手法 | 該当ノートブック |
| :--- | :--- | :--- |
| **分子量を少し上げただけで溶液や溶融樹脂が急にドロドロになり、撹拌・成形できなくなった** | 鎖の重なり（$c^*$）と絡み合い（$M > M_e$、$\eta_0 \sim M^{3.4}$）：相関ブロブ、Rouse/Zimm、レプテーション管モデル | `04`, `06`, `07`, `20` |
| **架橋反応の途中でフラスコの中身が突然固まって撹拌子が止まった・溶媒に不溶になった** | ゾル–ゲル転移と分岐統計：Flory–Stockmayer 理論、パーコレーション、カスケード理論（Macosko–Miller） | `22`, `29` |
| **2種類のポリマーや溶媒を混ぜたら白濁・2層分離した／温度を変えると急に濁った（曇点・UCST/LCST）** | 鎖の連結性による混合エントロピー減少と不安定成長：Flory–Huggins 相図、スピノーダル分解（Cahn–Hilliard）、コイル–グロビュール転移 | `03`, `15`, `16` |
| **GPC/SEC・DLS・光散乱・固有粘度 $[\eta]$ で測った分子サイズが、溶媒や分岐構造（星型・環状）で変わる** | 理想鎖 vs 排除体積（Mark–Houwink 則の起源）、二定数理論・ブロブ、Zimm–Stockmayer 分岐収縮因子 $g$ | `01`, `02`, `03`, `13` |
| **共役系・芳香族ポリアミド・DNA など剛直なモノマーを入れたら溶けにくく・硬く・液晶的になった** | 「柔らかいひも」の境界を測る持続長 $l_p$：みみず鎖（WLC / Kratky–Porod / Marko–Siggia） | `08` |
| **ジブロック共重合体や両親媒性ポリマーを合成・成膜したら、SAXS/TEM で縞模様・球・ベシクルが出た（出ない）** | ミクロ相分離条件（$\chi N$ と組成比 $f$）：自己無撞着場理論（SCFT）、散逸粒子動力学（DPD） | `17`, `18` |
| **微粒子や基板表面にポリマーをグラフトしたら凝集しなくなった（分散安定化）・摩擦が大きく下がった** | 高密度グラフト鎖の伸長と浸透圧由来の立体反発：高分子ブラシ（Alexander–de Gennes / MWC 理論） | `19` |
| **押し出し成形・塗布で「速く動かすとサラサラ（せん断減粘）」「ノズル出口で太る（ダイスウェル）」「糸を引く」が起きた** | 線形粘弾性（$G', G''$、WLF 換算則）と非線形流動構成則（第一法線応力差 $N_1$、伸長ひずみ硬化） | `20`, `21` |
| **モノマー構造を変えたとき、樹脂が室温で硬いガラスになるか（$T_g$）・密度や熱物性がどう変わるか事前に知りたい** | 全原子 MD、ボトムアップ粗視化（IBI）、ガラス転移・ケージ効果、MI / 機械学習ポテンシャル（MLIP） | `09`, `10`, `11`, `14` |
| **冷やすと白濁して硬くなる（結晶化）。冷却速度や熱処理（アニーリング）で融点や結晶化度が変わる理由は？** | 速度論支配の折りたたみ鎖ラメラ成長：Hoffman–Lauritzen 理論（$l^* \propto 1/\Delta T$）、Avrami 速度式 | `12` |
| **架橋ゴムが「温めると縮む」／ゲルが溶媒を吸って数倍に膨らむ・急に縮む／硬く架橋したら逆に割れやすくなった** | エントロピー弾性、超弾性・欠陥（RENT）、Flory–Rehner 膨潤＆体積相転移、Lake–Thomas 破壊則（$G_c \propto G^{-1/2}$） | `01`, `23`, `24`, `25` |
| **イオン性モノマーを入れたら塩の添加で粘度が激変した／電池用ポリマー電解質でリチウム輸率が低い（あるいは負になる）** | Debye 遮蔽・Manning 対イオン凝縮、電荷配列指標 $\mathrm{SCD}$、Onsager 輸送行列と負帯電イオン対クラスター | `13`, `33` |
| **水素結合・金属配位・動的共有結合（ビトリマー）を入れたら、架橋品なのに温めて再成形・自己修復できた** | 可逆結合の解離・交換ダイナミクス：過渡網目理論（TNT）、Sticky Rouse、ヴィトリマー（$T_g$ vs $T_v$）、熱可逆物理ゲル | `29`, `31` |
| **DNA の UV 融解曲線が急峻に立ち上がる／引っ張ったゲルの SANS で蝶々型散乱が出る／浸透圧が普遍曲線に乗る理由は？** | 高分子の数理統計力学：くりこみ群（RG）、Poland–Scheraga ループエントロピー、凍結不均一網目のレプリカ理論 | `26`, `27`, `28` |
| **粗視化 MD を回したら分子の動きが実測より何倍も速すぎる／生細胞内クロマチンが熱平衡より激しく揺らいでいる** | 記憶核を取り戻す Mori–Zwanzig GLE と、ATP 駆動など非平衡ノイズを扱う Active Rouse モデル | `30`, `32` |

### 合成・分析・成形の言葉 ↔ 理論・物理の対応ミニ辞典

実験室で日常的に使う測定量・用語が、本コレクションのどの概念・ノートブックに対応するかの早見表です。

| 実験・合成・分析の言葉 | 物理・理論側の対応概念 | 該当 NB |
| :--- | :--- | :--- |
| 分子量 $M_w$・重合度 $N$・固有粘度 $[\eta]$・Mark–Houwink 指数 $a$ | 理想鎖（$a=0.5$）・排除体積鎖（$a \approx 0.76$）・サイズスケーリング $R \sim N^{\nu}$ | `01`, `02`, `03` |
| GPC/SEC での溶出遅れ（星型・環状・分岐鎖） | トポロジーによる収縮因子 $g = \langle R_g^2\rangle_{\text{branch}}/\langle R_g^2\rangle_{\text{lin}}$（Zimm–Stockmayer） | `13` |
| 良溶媒・貧溶媒・曇点（Cloud Point）・UCST / LCST | 第二ビリアル係数 $v = b^3(1-2\chi)$・$\Theta$ 点（$v=0$）・バイノーダル／スピノーダル曲線 | `03`, `15`, `16` |
| ゲル化点（撹拌子停止・$\tan\delta$ 交点）・ゲル分率・ゾル分率 | 臨界反応率 $p_c$（Flory–Stockmayer / パーコレーション）・Winter–Chambon 則・カスケード母関数 | `22`, `29` |
| DMA / レオメータの $G'(\omega), G''(\omega)$・マスターカーブ | 緩和弾性率 $G(t)$・プラトー弾性率 $G_N^0$・時間–温度換算則（WLF / VFT） | `07`, `20` |
| せん断減粘・ダイスウェル・曳糸性・応力オーバーシュート | ワイセンベルク数 $\mathrm{Wi}$・第一法線応力差 $N_1$・伸長ひずみ硬化（UCM / Giesekus / TNT） | `21`, `31` |
| DSC の $T_g$・融点 $T_m$・SAXS の長周期・等温結晶化曲線 | ケージ効果・$\alpha$ 緩和、Gibbs–Thomson 融点降下・Hoffman–Lauritzen・Avrami 式 | `11`, `12` |
| 膨潤度 $Q$・ヤング率 $E$・引き裂きエネルギー $G_c$ | Flory–Rehner 膨潤平衡、アフィン／ファントム網目（RENT）、Lake–Thomas 破壊則 | `23`, `24`, `25` |
| SAXS/TEM のラメラ周期・ミセル／ベシクル径・SFA 反発力 | ジブロック周期 $D^* \sim N^{2/3}\chi^{1/6}$（SCFT / DPD）、高分子ブラシ厚 $H \sim N\sigma^{1/3}$ | `17`, `18`, `19` |
| 塩濃度による粘度変化・PFG-NMR 拡散係数・リチウム輸率 $t_+$ | Debye 長・Manning 凝縮、配列電荷指標 $\mathrm{SCD}$、Onsager 輸送行列（$L_{+-} > L_{++}$） | `13`, `33` |

---

## シミュレーション手法マトリクス（特徴比較）

| 手法カテゴリ | 計算対象 | 得意なこと | 苦手なこと・制約 | 該当事例 |
| :--- | :--- | :--- | :--- | :--- |
| **解析理論・スケーリング・数理統計** | 自由エネルギー、スケーリング指数、母関数・レプリカ場 | 物理の本質・普遍性・相転移次数の厳密な見通し | 複雑な幾何形状・定量的係数 | `01`, `03`, `04`, `08`, `15`, `19`, `23`, `24`, `26`–`29` |
| **モンテカルロ法（MC）** | 配位空間の確率サンプリング | 平衡統計量、長鎖の迅速な緩和（Pivot法など）、パーコレーション | 実時間ダイナミクスの直接追跡 | `02`, `03`, `22` |
| **全原子・粗視化MD** | ニュートン／ランジュバン運動方程式 | 構造・ダイナミクス・$T_g$・絡み合いの直接再現 | 長時間スケール（ミリ秒以上）の到達 | `05`, `06`, `09`, `10`, `11`, `14` |
| **散逸粒子動力学（DPD）** | ソフト相互作用の粗視化粒子 | 流体力学を保ったままメソスケールの自己組織化 | 原子レベルの局所パッキング・絡み合い | `18` |
| **場理論（SCFT / Phase-Field）** | 密度場・化学ポテンシャル場 | 相図・ミクロ相分離平衡構造・スピノーダル分解の大規模計算 | 揺らぎの強い領域（平均場近似の限界） | `16`, `17` |
| **連続体・ネットワークモデル** | 応力・ひずみ場、架橋グラフ | 粘弾性応答、大変形、膨潤、亀裂進展・破壊 | 分子構造の詳細からの第一原理予測 | `20`, `21`, `23`, `25` |

---

## 全8章・33事例 目次

*※ 目次内の `[図解]` は模式図・概念図、`[GIF]` は動く物理シミュレーションアニメーション付きノートブックを示します（すべて `images/` 配下に格納）。*

### 第1部：普遍性の幹 —「長くて曲がりやすいひも」の物理

#### 第1章：単一鎖の普遍性とスケーリング (`01_universal_single_chain/`)
1. [01_ideal_chain_and_entropic_elasticity.ipynb](./01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb) `[図解]` — **理想鎖とエントロピー弾性**（FJC / ガウス鎖、$R \sim N^{1/2}$、エントロピーバネの起源）
2. [02_excluded_volume_and_saw_mc.ipynb](./01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb) — **排除体積鎖と自己相似性**（Flory理論 & Pivot法モンテカルロ、$R \sim N^{0.588}$）
3. [03_blob_concept_and_coil_globule.ipynb](./01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb) `[図解]` — **ブロブ概念と溶媒の質**（良溶媒・$\Theta$点・貧溶媒、二定数パラメータ $z$、熱ブロブ・張力ブロブ、コイル-グロビュール転移）
   - ✍️ **第1章 理論ワークシート**：[PDF](./worksheets/01_universal_single_chain.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/01_universal_single_chain_ans.md)

#### 第2章：多鎖の重なり・遮蔽・絡み合い (`02_universal_many_chains_and_dynamics/`)
4. [04_solution_crossover_and_flory_screening.ipynb](./02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb) `[図解]` — **溶液のクロスオーバーとFloryの遮蔽定理**（重なり濃度 $c^*$、相関ブロブ $\xi$、メルト鎖の理想鎖化、太田–大野 1982 式）
5. [05_kremer_grest_bead_spring_md.ipynb](./02_universal_many_chains_and_dynamics/05_kremer_grest_bead_spring_md.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/02_universal_many_chains_and_dynamics/05_kremer_grest_bead_spring_md.ipynb) — **普遍モデルの計算機実装：Kremer-Grestビーズスプリング鎖**（WCA + FENEポテンシャル、速度Verlet法とLangevin熱浴）
6. [06_rouse_and_zimm_dynamics.ipynb](./02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb) — **非絡み合い鎖のダイナミクス：RouseモデルとZimmモデル**（固有モード解析、流体力学相互作用とOseenテンソル）
7. [07_entanglement_and_reptation_tube_model.ipynb](./02_universal_many_chains_and_dynamics/07_entanglement_and_reptation_tube_model.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/02_universal_many_chains_and_dynamics/07_entanglement_and_reptation_tube_model.ipynb) `[図解][GIF]` — **絡み合いとレプテーション（管モデル）**（Doi-Edwards理論、1次元管内拡散、$\tau_d \sim N^3 / N^{3.4}$ と4つのMSD領域）
   - ✍️ **第2章 理論ワークシート**：[PDF](./worksheets/02_universal_many_chains_and_dynamics.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/02_universal_many_chains_and_dynamics_ans.md)

---

### 第2部：ミクロ方向へ潜る — 普遍性の境界と化学的個性

#### 第3章：局所構造・化学種依存・原子スケール計算 (`03_microscopic_details/`)
8. [08_semiflexible_chain_wlc.ipynb](./03_microscopic_details/08_semiflexible_chain_wlc.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/03_microscopic_details/08_semiflexible_chain_wlc.ipynb) `[図解]` — **半屈曲性鎖（WLC / みみず鎖）と持続長 $l_p$**（「曲がりやすいひも」の境界、力-伸長曲線）
9. [09_all_atom_md_principles.ipynb](./03_microscopic_details/09_all_atom_md_principles.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/03_microscopic_details/09_all_atom_md_principles.ipynb) — **全原子MDの基本原理**（結合・角度・二面角・LJ/クーロン力場、時間積分、温度・圧力制御）
10. [10_bottom_up_coarse_graining_ibi.ipynb](./03_microscopic_details/10_bottom_up_coarse_graining_ibi.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/03_microscopic_details/10_bottom_up_coarse_graining_ibi.ipynb) `[図解]` — **ボトムアップ粗視化（Boltzmann反転 / IBI）**（ミクロ分布 $P(r), g(r)$ から有効ポテンシャルを構築する原理）
11. [11_glass_transition_and_cage_effect.ipynb](./03_microscopic_details/11_glass_transition_and_cage_effect.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/03_microscopic_details/11_glass_transition_and_cage_effect.ipynb) `[図解]` — **ガラス転移と局所パッキング**（比容積-温度プロットによる $T_g$ 評価、ケージ効果とMSDプラトー）
12. [12_polymer_crystallization.ipynb](./03_microscopic_details/12_polymer_crystallization.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/03_microscopic_details/12_polymer_crystallization.ipynb) `[図解]` — **高分子結晶化**（折りたたみ鎖ラメラ、Hoffman-Lauritzen理論、Avramiの結晶化速度論）
13. [13_polyelectrolytes_and_topology.ipynb](./03_microscopic_details/13_polyelectrolytes_and_topology.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/03_microscopic_details/13_polyelectrolytes_and_topology.ipynb) — **高分子電解質と特殊トポロジー**（Debye遮蔽、Manning凝縮、環状・星型・分岐鎖のZimm-Stockmayer因子）
14. [14_materials_informatics_and_mlip.ipynb](./03_microscopic_details/14_materials_informatics_and_mlip.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/03_microscopic_details/14_materials_informatics_and_mlip.ipynb) — **データ駆動・機械学習連携（MI / 機械学習ポテンシャル MLIP）**（記述子回帰と局所環境記述子によるポテンシャル学習の原理）
   - ✍️ **第3章 理論ワークシート**：[PDF](./worksheets/03_microscopic_details.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/03_microscopic_details_ans.md)

---

### 第3部：マクロ・メソ現象へ広がる — 集合体の構造・流動・力学

#### 第4章：相分離・自己組織化・界面 (`04_phase_separation_and_self_assembly/`)
15. [15_flory_huggins_and_phase_diagram.ipynb](./04_phase_separation_and_self_assembly/15_flory_huggins_and_phase_diagram.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/04_phase_separation_and_self_assembly/15_flory_huggins_and_phase_diagram.ipynb) — **Flory-Huggins理論と相図**（混合自由エネルギー、バイノーダル／スピノーダル曲線、$\chi N$ の役割）
16. [16_spinodal_decomposition_cahn_hilliard.ipynb](./04_phase_separation_and_self_assembly/16_spinodal_decomposition_cahn_hilliard.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/04_phase_separation_and_self_assembly/16_spinodal_decomposition_cahn_hilliard.ipynb) `[GIF]` — **スピノーダル分解（Cahn-Hilliard / Phase-Field法）**（保存場方程式の2D数値計算とドメイン粗大化）
17. [17_block_copolymer_scft.ipynb](./04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb) `[図解]` — **ブロック共重合体と自己無撞着場理論（SCFT）**（修正拡散方程式と擬スペクトル法によるラメラ形成・ODT）
18. [18_dissipative_particle_dynamics_dpd.ipynb](./04_phase_separation_and_self_assembly/18_dissipative_particle_dynamics_dpd.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/04_phase_separation_and_self_assembly/18_dissipative_particle_dynamics_dpd.ipynb) — **散逸粒子動力学（DPD）**（ソフト保存力＋運動量保存サーモスタットによる相分離・ミセル形成）
19. [19_polymer_brushes_and_interfaces.ipynb](./04_phase_separation_and_self_assembly/19_polymer_brushes_and_interfaces.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/04_phase_separation_and_self_assembly/19_polymer_brushes_and_interfaces.ipynb) `[図解]` — **界面と高分子ブラシ**（Alexander-de Gennes / MWC理論、グラフト密度による伸長と立体反発力）
   - ✍️ **第4章 理論ワークシート**：[PDF](./worksheets/04_phase_separation_and_self_assembly.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/04_phase_separation_and_self_assembly_ans.md)

#### 第5章：マクロな流動と粘弾性 (`05_rheology_and_viscoelasticity/`)
20. [20_linear_viscoelasticity.ipynb](./05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb) `[図解]` — **線形粘弾性**（緩和弾性率 $G(t)$、貯蔵・損失弾性率 $G'(\omega), G''(\omega)$、時間-温度換算則 WLF）
21. [21_nonlinear_rheology_constitutive_models.ipynb](./05_rheology_and_viscoelasticity/21_nonlinear_rheology_constitutive_models.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/05_rheology_and_viscoelasticity/21_nonlinear_rheology_constitutive_models.ipynb) — **非線形レオロジーと構成則**（Maxwell / Oldroyd-B / Giesekus・管モデルによるせん断減粘・法線応力差・伸長粘性）
   - ✍️ **第5章 理論ワークシート**：[PDF](./worksheets/05_rheology_and_viscoelasticity.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/05_rheology_and_viscoelasticity_ans.md)

#### 第6章：ネットワーク・ゲル・ゴム弾性・破壊 (`06_networks_gels_and_fracture/`)
22. [22_gelation_and_percolation.ipynb](./06_networks_gels_and_fracture/22_gelation_and_percolation.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/06_networks_gels_and_fracture/22_gelation_and_percolation.ipynb) — **ゲル化とパーコレーション**（Flory-Stockmayer理論と2D格子パーコレーションによる臨界現象・ゾル-ゲル転移）
23. [23_rubber_elasticity_and_hyperelasticity.ipynb](./06_networks_gels_and_fracture/23_rubber_elasticity_and_hyperelasticity.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/06_networks_gels_and_fracture/23_rubber_elasticity_and_hyperelasticity.ipynb) `[図解]` — **ゴム弾性と超弾性構成則**（アフィン／ファントムモデル、Neo-Hookean / Mooney-Rivlin / Arruda-Boyce の一軸・二軸伸長比較）
24. [24_gel_swelling_flory_rehner.ipynb](./06_networks_gels_and_fracture/24_gel_swelling_flory_rehner.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/06_networks_gels_and_fracture/24_gel_swelling_flory_rehner.ipynb) — **ゲルの膨潤平衡と体積相転移**（Flory-Rehner理論：混合浸透圧と網目弾性の釣り合い、不連続体積相転移）
25. [25_network_deformation_and_fracture.ipynb](./06_networks_gels_and_fracture/25_network_deformation_and_fracture.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/06_networks_gels_and_fracture/25_network_deformation_and_fracture.ipynb) `[図解][GIF]` — **ネットワークの変形と破壊**（不均一バネネットワークの応力集中・ボンド破断シミュレーションと Lake-Thomas 理論）
   - ✍️ **第6章 理論ワークシート**：[PDF](./worksheets/06_networks_gels_and_fracture.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/06_networks_gels_and_fracture_ans.md)

---

### 補論：数理統計力学の深化 — 普遍性の根拠と高分子が生んだ理論物理

#### 第7章：繰り込み群とループ・レプリカ・カスケード (`07_mathematical_statistical_physics/`)
26. [26_renormalization_group_and_universality.ipynb](./07_mathematical_statistical_physics/26_renormalization_group_and_universality.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/07_mathematical_statistical_physics/26_renormalization_group_and_universality.ipynb) `[図解]` — **繰り込み群と普遍性の起源**（de Gennes の $O(n \to 0)$ 対応、配位空間 RG、2D格子実空間RG、$\epsilon = 4-d$ 展開と上部臨界次元 $d_c = 4$）
27. [27_loop_entropy_and_helix_coil.ipynb](./07_mathematical_statistical_physics/27_loop_entropy_and_helix_coil.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/07_mathematical_statistical_physics/27_loop_entropy_and_helix_coil.ipynb) `[図解]` — **ループエントロピーと相転移**（ループ閉鎖確率 $l^{-c}$、ポリ対数／アッペル関数の特異点、Zimm-Bragg vs Poland-Scheraga の DNA 融解）
28. [28_replica_theory_and_quenched_networks.ipynb](./07_mathematical_statistical_physics/28_replica_theory_and_quenched_networks.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/07_mathematical_statistical_physics/28_replica_theory_and_quenched_networks.ipynb) `[図解]` — **レプリカ理論と凍結不規則系**（annealed vs quenched 平均、Deam-Edwards ゴム弾性、ランダム局在と Edwards-Anderson 秩序変数）
29. [29_cascade_theory_and_physical_gels.ipynb](./07_mathematical_statistical_physics/29_cascade_theory_and_physical_gels.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/07_mathematical_statistical_physics/29_cascade_theory_and_physical_gels.ipynb) `[図解]` — **カスケード分岐過程と物理ゲル**（Gordon 理論・確率母関数、弾性有効網目鎖 $\nu_{\text{eff}} \sim (p-p_c)^3$、Tanaka-Stockmayer 熱可逆物理ゲル相図）
   - ✍️ **第7章 理論ワークシート**：[PDF](./worksheets/07_mathematical_statistical_physics.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/07_mathematical_statistical_physics_ans.md)

---

### 発展編：非平衡・動的網目・フロンティア基礎（2027〜2031 年の重要潮流）

#### 第8章：非平衡・アクティブ・動的網目・配列＆相関輸送 (`08_frontiers_nonequilibrium_and_dynamic_networks/`)
30. [30_active_polymers_and_nonequilibrium.ipynb](./08_frontiers_nonequilibrium_and_dynamic_networks/30_active_polymers_and_nonequilibrium.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/08_frontiers_nonequilibrium_and_dynamic_networks/30_active_polymers_and_nonequilibrium.ipynb) `[図解]` — **アクティブ高分子と非平衡ダイナミクス**（Active Rouse / AOUP 雑音、詳細釣り合い・単一有効温度の破綻、超拡散、クロマチン）
31. [31_transient_network_and_sticky_rouse.ipynb](./08_frontiers_nonequilibrium_and_dynamic_networks/31_transient_network_and_sticky_rouse.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/08_frontiers_nonequilibrium_and_dynamic_networks/31_transient_network_and_sticky_rouse.ipynb) `[図解]` — **過渡網目理論（TNT）・Sticky Rouse・ヴィトリマー**（FENE-P＋Bell–Evans 力誘起解離による応力オーバーシュート・せん断減粘、Sticky Rouse 2 段階緩和、$T_g$ vs $T_v$）
32. [32_mori_zwanzig_and_gle_coarse_graining.ipynb](./08_frontiers_nonequilibrium_and_dynamic_networks/32_mori_zwanzig_and_gle_coarse_graining.ipynb) `[図解]` [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/08_frontiers_nonequilibrium_and_dynamic_networks/32_mori_zwanzig_and_gle_coarse_graining.ipynb) — **非マルコフ粗視化と一般化ランジュバン方程式（GLE）**（Mori-Zwanzig 射影・Volterra 逆抽出による記憶核 $K(t)$・第 2 種 FDT・粗視化時間加速の解消）
33. [33_sequence_heteropolymers_and_ion_transport.ipynb](./08_frontiers_nonequilibrium_and_dynamic_networks/33_sequence_heteropolymers_and_ion_transport.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nakanoibuki/polymer-physics-and-simulation/blob/main/08_frontiers_nonequilibrium_and_dynamic_networks/33_sequence_heteropolymers_and_ion_transport.ipynb) `[図解]` — **配列制御ヘテロ高分子（SCD）と相関イオン輸送（SPE）**（電荷配列による折りたたみ・反高分子電解質効果、Onsager 輸送行列・Nernst-Einstein 破綻・負の輸率 $t_+ < 0$）
   - ✍️ **第8章 理論ワークシート**：[PDF](./worksheets/08_frontiers_nonequilibrium_and_dynamic_networks.pdf) ／ [解答・導出解説（Markdown）](./worksheets/answers/08_frontiers_nonequilibrium_and_dynamic_networks_ans.md)

---

## 図解・アニメーション一覧（`images/`）

- **模式図・概念図（全21枚・全8章カバー）**：`01`（開鎖エントロピー弾性）、`03`（コイル-グロビュール＆張力ブロブ）、`04`（溶液濃度クロスオーバー＆Flory遮蔽）、`07`（レプテーション管モデル）、`08`（WLC持続長）、`10`（全原子→粗視化IBI）、`11`（ガラス転移ケージ効果）、`12`（半結晶階層構造）、`17`（ジブロックミクロ相分離形態）、`19`（マッシュルーム vs ブラシ）、`20`（線形粘弾性4領域）、`23`（アフィン vs ファントム網目）、`25`（Lake-Thomas破壊機構）、`26`（RG粗視化と普遍不動点）、`27`（DNA融解ループバブル）、`28`（凍結 vs 焼鈍＆レプリカ構成）、`29`（カスケード分岐木と弾性有効鎖）、`30`（Active Rouse と詳細釣り合いの破れ）、`31`（TNT・Sticky Rouse・ヴィトリマー）、`32`（Mori-Zwanzig 射影と GLE）、`33`（配列 SCD ＆ SPE 相関イオン輸送）
- **物理シミュレーションアニメーション GIF（全3本）**：
  - [`images/07_reptation_tube_escape.gif`](./images/07_reptation_tube_escape.gif)（レプテーション管脱出＋Doi-Edwards $\psi(t)$）
  - [`images/16_spinodal_decomposition.gif`](./images/16_spinodal_decomposition.gif)（2D Cahn-Hilliard スピノーダル分解：共連続 vs 液滴）
  - [`images/25_network_fracture.gif`](./images/25_network_fracture.gif)（2D 不均一バネネットワークの応力集中・破壊進行）

---

## ブラウザ・Google Colab での閲覧と同期方法

- **GitHub 上でそのまま閲覧**：各 `.ipynb` には実行済みのグラフ画像と数値ログが埋め込まれているため、ブラウザから GitHub を開くだけで図付きで閲覧できます。
- **Google Colab で開く**：目次または各ノートブック冒頭の **Open in Colab** バッジをクリックすると、そのまま Colab で開いてパラメータ変更・再実行ができます（リポジトリが Private の場合は、Colab の「ファイル → ノートブックを開く → GitHub」画面で「非公開リポジトリを含める」にチェックを入れてください）。
- **ローカル ⇔ GitHub ⇔ Colab の同期**：
  - ローカルでの更新を反映：`git add -A && git commit -m "..." && git push`
  - Colab で編集した内容を反映：Colab の「ファイル → GitHub にコピーを保存」後、ローカルで `git pull`

---

## 実行環境

すべてのノートブックは、専門シミュレーションソフトのインストールなしに標準的な科学計算ライブラリのみで動作するように設計しています。

- Python 3.10+
- `numpy`
- `scipy`
- `matplotlib`

```bash
pip install numpy scipy matplotlib jupyter
jupyter lab
```
