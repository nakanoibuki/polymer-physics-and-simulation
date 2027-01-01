# OCTA 対応ガイド：本リポジトリ全33事例を OCTA で実装するためのマップ

本リポジトリの 33 事例ノートブック（[`01`](./01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb)〜[`33`](./08_frontiers_nonequilibrium_and_dynamic_networks/33_sequence_heteropolymers_and_ion_transport.ipynb)）は、原理を自分の目で追うための軽量 Python 実装（Colab 完結）です。
このガイドでは、日本発のソフトマテリアル統合シミュレーション基盤 **OCTA**（Open Computational Tool for Advanced material design、[octa.jp](https://octa.jp/)）を使って同じ物理を本格計算へ移行する際の **「どのエンジンを使うか」「どの設定・パラメータに対応するか」「OCTA の守備範囲外はどこか」** を全 33 事例について整理しています。

- リポジトリトップ：[README.md](./README.md)
- 数式・スケーリング早見表：[CHEATSHEET.md](./CHEATSHEET.md)

---

## 1. OCTA の構成と 6 つのエンジン

OCTA は共通 GUI・解析環境 **GOURMET** と統一データ形式 **UDF（User Definable Format）** を中心に、以下のマルチスケールエンジン群を連携させる設計になっています（無償版 OCTA は [octa.jp](https://octa.jp/) 内の OCTA BBS への無料登録で Linux / Windows / macOS 向けに入手可能；産業・商用向けの拡張版として JSOL の **J-OCTA** があります）。

| エンジン | 正式名称・役割 | 得意なスケールと物理 |
| :--- | :--- | :--- |
| **COGNAC** | COarse-Grained molecular dynamics program by NAgoya Cooperation | 全原子 MD〜粗視化 MD（Kremer–Grest、DPD、表形式ポテンシャルによる IBI、網目変形・破壊、界面・電解質） |
| **SUSHI** | Simulation Utilities for Soft and Hard Interfaces | 自己無撞着場理論（SCFT）・動的 SCF（ブロック共重合体、ポリマーブレンド、高分子ブラシ） |
| **PASTA** | Polymer rheology Analyzer with Slip-link model of enTAnglement | 絡み合いスリップリンクモデル（線形粘弾性 $G'(\omega), G''(\omega)$、非線形せん断・伸長レオロジー、分岐鎖） |
| **NAPLES** | New Algorithm for Polymeric Liquids Entangled and Strained | 原始鎖網目（PCN）に基づく高度な絡み合い高分子レオロジー（大変形・高速流動） |
| **MUFFIN** | MUltiFarious FIeld simulator for Non-equilibrium system | 連続体・多相場ソルバー（相分離ダイナミクス、粘弾性流動、**GelDyna** によるゲル膨潤・収縮） |
| **KAPSEL** | Kyoto Advanced Particle Simulator for Electro-hydrodynamics | 溶媒流体力学を直接解く微粒子・コロイド分散系 DNS（Smoothed Profile 法、荷電分散系・流体力学相互作用） |

---

## 2. 全 33 事例 × OCTA 実装対応マップ

凡例：**◎** そのまま直結（OCTA の得意領域）／ **○** 設定の工夫・近似モデルで実装可能 ／ **△** OCTA の守備範囲外（専用コードや Python 実装を推奨）

### 第1部：普遍性の幹（第1〜2章）

| NB | テーマ | 適性 | 対応 OCTA エンジン | OCTA での主要設定・モデル対応 | 補足・代替ツール |
| :---: | :--- | :---: | :--- | :--- | :--- |
| `01` | 理想鎖とエントロピー弾性 | ○ | **COGNAC** | 非結合相互作用を切ったガウス鎖／調和バネ鎖 MD、または末端引張外力 | 解析・原理確認は Python の方が速い |
| `02` | 排除体積鎖と SAW | ○ | **COGNAC** | 単鎖 WCA 斥力＋FENE 鎖の Langevin MD で $R_g \sim N^{0.588}$ を算出 | 超長鎖統計は格子 Pivot MC（Python/C++）が有利 |
| `03` | ブロブ・コイル–グロビュール | ○ | **COGNAC** | LJ 非結合引力 $\varepsilon$（温度・溶媒質）を掃引した単鎖 MD、末端張力による張力ブロブ | 臨界点近傍の精密サンプリングは MC と併用 |
| `04` | 溶液クロスオーバー・遮蔽 | ◎ | **COGNAC** | 多鎖 Kremer–Grest 鎖の濃度掃引（希薄→準希薄→メルト）で $S(q)$・$R_g(c)$ 計算 | 準希薄以上のメルト鎖理想鎖化を直接確認可能 |
| `05` | Kremer–Grest ビーズスプリング MD | ◎ | **COGNAC** | 標準機能：**WCA（カットオフ LJ）＋FENE 結合＋Langevin 熱浴** | OCTA/COGNAC の最も王道なユースケース |
| `06` | Rouse / Zimm ダイナミクス | ◎ | **COGNAC** / **KAPSEL** | 非絡み合いメルト（Rouse）は **COGNAC**；流体力学相互作用（Zimm）は **KAPSEL**（または明示溶媒/DPD） | GOURMET の Python 解析で MSD・モード相関を算出 |
| `07` | 絡み合いとレプテーション | ◎ | **PASTA** / **NAPLES** / **COGNAC** | 粗視化 MD の直接追跡は **COGNAC**；長鎖の $G(t)$・管離脱は **PASTA / NAPLES** | PPA（原始経路解析）と組み合わせると $M_e$ と直結 |

### 第2部：ミクロ方向へ潜る（第3章）

| NB | テーマ | 適性 | 対応 OCTA エンジン | OCTA での主要設定・モデル対応 | 補足・代替ツール |
| :---: | :--- | :---: | :--- | :--- | :--- |
| `08` | みみず鎖（WLC）と持続長 $l_p$ | ◎ | **COGNAC** | 結合角ポテンシャル $U(\theta) = k_\theta(1+\cos\theta)$ 付きビーズ鎖＋末端引張 | 持続長 $l_p \approx k_\theta b / (k_B T)$ を直接検証 |
| `09` | 全原子 MD の基本原理 | ◎ | **COGNAC** | 全原子力場（OPLS / GAFF / DREIDING 等）＋Nosé–Hoover / Parrinello–Rahman | 大規模並列・GPU 高速化は GROMACS / LAMMPS / RadonPy も有力 |
| `10` | ボトムアップ粗視化（IBI） | ◎ | **COGNAC** | `Table`（表形式ポテンシャル）＋ `UDFManager` による IBI 反復スクリプト | COGNAC は任意数値表ポテンシャルを標準サポート |
| `11` | ガラス転移とケージ効果 | ◎ | **COGNAC** | NPT 冷却ランによる比容積–温度プロット（$T_g$）と MSD プラトー・$F_s(q,t)$ 解析 | 冷却速度依存性に注意（実験より数桁速い冷却） |
| `12` | 高分子結晶化 | ○ | **COGNAC** | 粗視化半屈曲鎖（角ポテンシャル付き）の等温過冷却 MD でラメラ核生成を観察 | 長時間のマクロ結晶化速度論は Phase-Field 併用 |
| `13` | 高分子電解質と特殊トポロジー | ◎ | **COGNAC** / **KAPSEL** | 星型・環状・分岐トポロジーと電荷（Ewald / P3M クーロン力）は **COGNAC**；荷電粒子分散は **KAPSEL** | 強電解質の長距離静電は ESPResSo / LAMMPS も定評 |
| `14` | MI・機械学習ポテンシャル（MLIP） | △ | （対象外 / J-OCTA 連携） | 無償版 OCTA 単体には MLIP・記述子回帰機能なし（J-OCTA には MI/連携機能あり） | MACE / NequIP + LAMMPS、RadonPy、polyBERT を推奨 |

### 第3部：マクロ・メソ現象へ広がる（第4〜6章）

| NB | テーマ | 適性 | 対応 OCTA エンジン | OCTA での主要設定・モデル対応 | 補足・代替ツール |
| :---: | :--- | :---: | :--- | :--- | :--- |
| `15` | Flory–Huggins 理論と相図 | ◎ | **SUSHI** | 均一〜2相ホモポリマーブレンドの $\chi$・重合度 $N_A, N_B$ を指定した平衡 SCF 計算 | 界面張力・界面幅まで同時に算出可能 |
| `16` | スピノーダル分解（Cahn–Hilliard） | ◎ | **MUFFIN** / **SUSHI** | 連続体 Cahn–Hilliard / 多相場ダイナミクスは **MUFFIN**；鎖構造を含む動的 SCF は **SUSHI** | 2D/3D 共連続構造と構造因子 $S(q,t)$ 粗大化を追跡 |
| `17` | ブロック共重合体 SCFT | ◎ | **SUSHI** | ジブロック・マルチブロックの 1D/2D/3D SCFT（ラメラ・シリンダー・ジャイロイド・球・ODT） | **SUSHI** の看板機能。実験 SAXS との比較に直結 |
| `18` | 散逸粒子動力学（DPD） | ◎ | **COGNAC** | COGNAC の **DPD モード**（ソフト斥力 $a_{ij}$＋散逸・ランダム力サーモスタット） | 両親媒性ミセル・ベシクル・相分離のメソ計算に最適 |
| `19` | 界面と高分子ブラシ | ◎ | **SUSHI** / **COGNAC** | グラフト鎖の密度分布・反発力曲線の平均場計算は **SUSHI**；明示鎖摩擦・剪断は **COGNAC** | 平板間圧縮による SFA 反発力曲線の直接再現が可能 |
| `20` | 線形粘弾性（$G', G''$, WLF） | ◎ | **PASTA** / **NAPLES** | 絡み合い数 $Z = M/M_e$・単位時間 $\tau_e$・分子量分布を入力し $G(t), G'(\omega), G''(\omega)$ を高速予測 | 実験の多分散ブレンドや長鎖分岐の評価に強力 |
| `21` | 非線形レオロジーと構成則 | ◎ | **PASTA** / **NAPLES** / **MUFFIN** | 分子レベル（せん断減粘・$N_1$・伸長増粘）は **PASTA / NAPLES**；マクロ流動場は **MUFFIN** | FSR 伸長粘度や押出ダイスウェル解析に接続 |
| `22` | ゲル化とパーコレーション | ○ | **COGNAC** | 多官能モノマーの距離判定による動的架橋 MD（反応進行とクラスター解析） | 純粋格子パーコレーション臨界指数は Python/C++ が適切 |
| `23` | ゴム弾性と超弾性構成則 | ◎ | **COGNAC** | 架橋網目（Tetra-PEG 型やランダム架橋）の一軸・二軸・せん断大変形 MD | ひずみ硬化と非アフィン変形の直接評価が可能 |
| `24` | ゲル膨潤平衡（Flory–Rehner） | ◎ | **MUFFIN**（GelDyna） / **COGNAC** | 連続体膨潤・収縮ダイナミクス（不連続転移含む）は **MUFFIN (GelDyna)**；分子網目膨潤は **COGNAC** | 溶媒拡散と大変形弾性の連成をそのまま解ける |
| `25` | ネットワークの変形と破壊 | ◎ | **COGNAC** | 結合破断条件（最大伸長・Morse 型ポテンシャル等）を入れた架橋網目の大変形・亀裂進展 MD | ダブルネットワークや欠陥集中破壊の分子解析に対応 |

### 補論・発展編（第7〜8章）

| NB | テーマ | 適性 | 対応 OCTA エンジン | OCTA での主要設定・モデル対応 | 補足・代替ツール |
| :---: | :--- | :---: | :--- | :--- | :--- |
| `26` | 繰り込み群（RG）と普遍性 | △ | （対象外） | 場理論・$\epsilon$ 展開・実空間 RG 写像は解析・数理計算領域 | Python / 数式処理・大規模格子 MC を推奨 |
| `27` | ループエントロピーと DNA 融解 | △ | （対象外） | Poland–Scheraga のポリログ計算・配列別融解曲線は専用コード向き | Python / oxDNA 等を推奨 |
| `28` | レプリカ理論と凍結不規則系 | ○ | **COGNAC** | 凍結架橋不均一網目の伸長 SANS 散乱強度（バタフライパターン）を MD から直接計算 | 解析レプリカ計算自体は理論ツール（Python） |
| `29` | カスケード理論と物理ゲル | ○ | **COGNAC** | 可逆会合ステッカー付き鎖の MD でゾル–ゲル転移とクラスター分布を観測 | Gordon / Macosko–Miller 母関数計算は Python が高速 |
| `30` | アクティブ高分子と非平衡 | △ | （対象外） | 標準 COGNAC には有色 AOUP アクティブノイズ熱浴が組み込まれていない | 自作 Python / LAMMPS カスタム fix / HOOMD-blue を推奨 |
| `31` | 過渡網目（TNT）・Sticky Rouse・ヴィトリマー | ○ | **COGNAC** / **PASTA** | 可逆結合（短距離引力や結合交換 MC+MD）による Sticky Rouse / ヴィトリマー緩和を実装可 | 連続体 TNT 構成式は Python / FEM を併用 |
| `32` | Mori–Zwanzig GLE 粗視化 | ○ | **COGNAC**（解析連携） | 全原子 MD 軌道を **COGNAC** で生成し、Python で Volterra 逆抽出して記憶核 $K(t)$ を評価 | GLE 積分自体は専用拡張や Python/LAMMPS が柔軟 |
| `33` | 配列制御ヘテロ高分子（SCD）・相関 SPE | ◎ | **COGNAC** | 電荷配列を変えた単鎖・凝縮体 MD、および PEO/LiTFSI の全原子 MD から Onsager 行列 $L_{\alpha\beta}$ を算出 | PFG-NMR・負輸率 $t_+ < 0$ の分子起源検証に直結 |

---

## 3. OCTA での標準ワークフロー（GOURMET + Python `UDFManager`）

OCTA では、GUI（GOURMET）で雛形となる `.udf` を 1 つ作成し、パラメータ掃引や結果解析を付属の Python モジュール **`UDFManager`** で自動化するのが標準的な進め方です。

```text
[1] テンプレート UDF 作成（各エンジンの *_def.udf に準拠）
         │
         ▼  Python（UDFManager）でパラメータ・初期構造を書き込み
[2] 入力ファイル input.udf 生成
         │
         ▼  エンジン実行（例：cognac / sushi / pasta / muffin / kapsel）
[3] 出力ファイル output.udf 生成
         │
         ▼  GOURMET 可視化 または UDFManager で物理量抽出・グラフ化
[4] 理論予測（本リポジトリのノートブック）との定量比較
```

### `UDFManager` スクリプトの概念雛形（COGNAC の温度・パラメータ変更例）

> [!NOTE]
> 以下は OCTA の `UDFManager` を使う際の**構造イメージ（雛形）**です。実際のノードパスはインストールした OCTA バージョンの定義ファイル（`cognac*_def.udf`、`sushi*_def.udf` 等）に厳密に従うため、実機導入後に GOURMET 上で実際のツリー構造を確認してパスを合わせてください。

```python
from UDFManager import UDFManager

# 1. テンプレート（実環境の *_def.udf に基づく .udf）を開く
udf = UDFManager("template_kg_melt.udf")

# 2. パラメータ更新（ノードパスは使用する OCTA バージョンの定義に合わせる）
udf.put(1.0, "Simulation_Conditions.Dynamics_Conditions.Temperature.Temperature")

# 3. 入力 UDF を書き出し
udf.write("run_T1.0.udf")

# 4. シェルからエンジンを実行（例：cognac112 -I run_T1.0.udf -O out_T1.0.udf）
# 5. 出力 UDF を読み込んで解析
out = UDFManager("out_T1.0.udf")
n_records = out.totalRecord()
print(f"Total trajectory records: {n_records}")
```

---

## 4. 最初に OCTA で試すおすすめ 5 テーマ（本リポジトリとの橋渡し）

OCTA を導入したあと、本リポジトリの軽量 Python 計算から本格的なマルチスケール計算へステップアップするなら、以下の 5 テーマから始めると各エンジンの強みを一通り体感できます。

1. **COGNAC × [`05_kremer_grest_bead_spring_md.ipynb`](./02_universal_many_chains_and_dynamics/05_kremer_grest_bead_spring_md.ipynb)**
   - 鎖長 $N = 50\text{–}200$ の絡み合いメルトを回し、MSD の $t^{1/2} \to t^{1/4} \to t^{1/2} \to t^1$ クロスオーバーを確認。
2. **SUSHI × [`17_block_copolymer_scft.ipynb`](./04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb)**
   - 1D ラメラから 2D シリンダー・3D ジャイロイド相まで $(\chi N, f)$ を掃引し、実験 SAXS ピーク比と比較。
3. **SUSHI × [`19_polymer_brushes_and_interfaces.ipynb`](./04_phase_separation_and_self_assembly/19_polymer_brushes_and_interfaces.ipynb)**
   - 平板間グラフト鎖の密度分布（放物線プロファイル）と圧縮時自由エネルギー（SFA 反発力）を算出。
4. **PASTA × [`20_linear_viscoelasticity.ipynb`](./05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb) / [`21_nonlinear_rheology_constitutive_models.ipynb`](./05_rheology_and_viscoelasticity/21_nonlinear_rheology_constitutive_models.ipynb)**
   - 単分散・二峰性ブレンドの $G'(\omega), G''(\omega)$ と定常せん断減粘・伸長粘度を実験マスターカーブと比較。
5. **MUFFIN（GelDyna）× [`24_gel_swelling_flory_rehner.ipynb`](./06_networks_gels_and_fracture/24_gel_swelling_flory_rehner.ipynb)**
   - 平衡膨潤度だけでなく、溶媒拡散と網目弾性が連成した「膨潤・収縮の時間発展（しわ・座屈を含む）」を再現。

---

## 5. OCTA 以外の主要オープンソースとの使い分け目安

| やりたいこと | OCTA での強み | 他ツールの方が有利になりやすい場面 |
| :--- | :--- | :--- |
| **SCFT・ブラシ・スリップリンク・ゲル膨潤** | **SUSHI / PASTA / MUFFIN** が一体で揃い、日本語ドキュメント・国内実績が豊富 | 揺らぎを含む FTS（OpenFTS 等）や超大規模 3D SCFT（PSCF） |
| **粗視化 MD・DPD・IBI** | **COGNAC**＋GOURMET で可視化・解析まで一貫 | GPU 大規模高速化・カスタム外力/非平衡（LAMMPS / HOOMD-blue） |
| **全原子 MD・生体・MLIP** | **COGNAC** で小〜中規模検証可 | 大規模 GPU 全原子（GROMACS / OpenMM）、自動物性計算（RadonPy）、MLIP（MACE + LAMMPS） |
