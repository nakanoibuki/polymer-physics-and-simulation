# 高分子理論・シミュレーション 参考文献ガイド（教科書・原著初出・最新研究）

本リポジトリの全 8 章・33 事例（[`01`](./01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb)〜[`33`](./08_frontiers_nonequilibrium_and_dynamic_networks/33_sequence_heteropolymers_and_ion_transport.ipynb)）を通して参照すべき文献を、**① 定評のある教科書・総説**、**② アイデアの初出となった古典・原著論文**、**③ 近年の重要展開・最新研究** の 3 層で体系的に整理したガイドです。

- 全体地図・ノートブック目次：[README.md](./README.md)
- 全章横断の核公式・スケーリング早見表：[CHEATSHEET.md](./CHEATSHEET.md)

---

## 目的別・レベル別 読書ロードマップ

| 目的・現在地 | まず手に取る 1〜2 冊 | 次に進むステップ |
| :--- | :--- | :--- |
| **高分子物理の直観と全体像を掴む（入門〜学部上級）** | Rubinstein & Colby (2003) / 高分子学会『基礎高分子科学 第2版』(2020) | de Gennes (1979) でスケーリング思考を体得 |
| **ダイナミクス・粘弾性・レオロジーを数式で極める** | Doi & Edwards (1986) / 増渕『レオロジー』(2026) | Ferry (1980) / Larson (1999) / Likhtman–McLeish (2002) |
| **相分離・自己組織化・場理論を学ぶ** | 土井・小貫『高分子物理・相転移ダイナミクス』(1992) / 太田『界面ダイナミクスの数理』 | Fredrickson (2006) → Fredrickson & Delaney (2023) |
| **ゲル・ゴム弾性・網目統計を学ぶ** | 酒井編『高分子ゲルの物理学』(2017) | Tanaka (2011) / Zhong et al. (2016) / Wang et al. (2023) |
| **溶液論・剛直鎖・数理統計力学を深掘りする** | Yamakawa & Yoshizaki (2016) / Grosberg & Khokhlov (1994) | des Cloizeaux & Jannink (1990) / Goldbart et al. (1996) |
| **分子シミュレーションの実装原理を固める** | Frenkel & Smit (3rd ed., 2023) / Allen & Tildesley (2nd ed., 2017) | Kremer & Grest (1990) / Reith et al. (2003) / Charron et al. (2025) |

---

## 第 0 部：全体を通じた定番教科書・専門書・総説

### A. 高分子物理学の王道教科書・モノグラフ（洋書）

1. **P.-G. de Gennes**, *Scaling Concepts in Polymer Physics*, Cornell University Press (1979). ISBN 978-0801412035.
   - 本コレクション全体の設計思想の源流。「長くて曲がりやすいひも」の普遍性・ブロブ概念・遮蔽定理・レプテーション・$n \to 0$ 繰り込み群を一貫した物理的直観で描き切った不朽の名著。
2. **M. Rubinstein and R. H. Colby**, *Polymer Physics*, Oxford University Press (2003). ISBN 978-0198520597.
   - 現代の標準教科書。理想鎖・排除体積・熱／相関／張力ブロブ・溶液相図・ゲル・ゴム弾性・Rouse/Zimm・レプテーションまで、演習問題と丁寧なスケーリング導出が抜群に分かりやすい。
3. **M. Doi and S. F. Edwards**, *The Theory of Polymer Dynamics*, Oxford University Press (1986). ISBN 978-0198519768.
   - 高分子ダイナミクスと管モデルのバイブル。Rouse/Zimm の固有モード解析、Smoluchowski 方程式、レプテーションと非線形粘弾性の構成則を厳密に展開。
4. **A. Yu. Grosberg and A. R. Khokhlov**, *Statistical Physics of Macromolecules*, AIP Press (1994).
   - Lifshitz 学派（ロシア学派）の視点から高分子・生体高分子を統一的に記述。コイル-グロビュール転移、液晶高分子、不規則配列ヘテロ高分子（タンパク質）に強い。
5. **P. J. Flory**, *Principles of Polymer Chemistry*, Cornell University Press (1953) ／ *Statistical Mechanics of Chain Molecules*, Interscience (1969).
   - 現代高分子科学の礎。Flory-Huggins 理論、$\Theta$ 状態、排除体積、ゲル化、ゴム弾性、回転異性状態（RIS）モデルの原典が体系化されている。
6. **H. Yamakawa**, *Modern Theory of Polymer Solutions*, Harper & Row (1971) ／ **H. Yamakawa and T. Yoshizaki**, *Helical Wormlike Chains in Polymer Solutions* (2nd ed.), Springer (2016).
   - 二定数理論（Fixman パラメータ $z$）の摂動展開と、それが破綻する剛直・半屈曲鎖を統一記述するらせんみみず鎖（HWLC）理論の決定版。
7. **J. des Cloizeaux and G. Jannink**, *Polymers in Solution: Their Modelling and Structure*, Oxford University Press (1990).
   - 繰り込み群（直接繰り込み法）・場の理論による高分子溶液の静的スケーリング関数・普遍振幅比の最高峰モノグラフ。
8. **G. H. Fredrickson**, *The Equilibrium Theory of Inhomogeneous Polymers*, Oxford University Press (2006) ／ **G. H. Fredrickson and K. T. Delaney**, *Field-Theoretic Simulations in Soft Matter and Quantum Fluids*, Oxford University Press (2023).
   - SCFT から揺らぎを含む場の理論シミュレーション（FTS）までを網羅する決定版。
9. **F. Tanaka**, *Polymer Physics: Applications to Molecular Association and Thermoreversible Gelation*, Cambridge University Press (2011).
   - 分子会合・熱可逆物理ゲル・カスケード理論・相分離とゲル化の競合を体系化した名著。
10. **T. Kawakatsu**, *Statistical Physics of Polymers: An Introduction*, Springer (2004).
    - 単鎖統計から SCFT・相分離・粘弾性・粗視化シミュレーションまで見通し良く繋ぐ大学院向けテキスト。
11. **M. Doi**, *Soft Matter Physics*, Oxford University Press (2013).
    - 高分子・コロイド・界面活性剤・液晶を「ソフトマター」として統一的に俯瞰できる名著（日本語版：『ソフトマター物理学入門』岩波書店）。
12. **J. D. Ferry**, *Viscoelastic Properties of Polymers* (3rd ed.), John Wiley & Sons (1980) ／ **R. G. Larson**, *The Structure and Rheology of Complex Fluids*, Oxford University Press (1999).
    - 線形粘弾性・時間-温度換算則（WLF）と、高分子を含む複雑流体の非線形レオロジーの標準書。
13. **D. Stauffer and A. Aharony**, *Introduction to Percolation Theory* (revised 2nd ed.), Taylor & Francis (1994).
    - パーコレーション臨界現象・フラクタル・ゾル-ゲル転移の標準入門書。

### B. 日本語で読める定番書・総説

1. **土井 正男・小貫 明**『高分子物理・相転移ダイナミクス』（現代物理学叢書）、岩波書店 (1992).
   - 高分子の統計力学と相分離・スピノーダル分解・粘弾性カップリングのダイナミクスを 1 冊で学べる国内最高峰の名著。
2. **太田 隆夫**『界面ダイナミクスの数理［改訂版］』、日本評論社.
   - TDGL・Cahn-Hilliard 方程式・ブロック共重合体のミクロ相分離パターン形成の数理を明快に解説。
3. **高分子学会 編**『基礎高分子科学 第2版』、東京化学同人 (2020).
   - 合成・構造・物性・理論を広くカバーする国内標準教科書（第 2 版では現代的トピックを大幅刷新）。
4. **酒井 崇匡 編**『高分子ゲルの物理学 ——構造・物性からその応用まで』、東京大学出版会 (2017).
   - Tetra-PEG ゲルなどの均一モデル網目の知見を踏まえ、ゲル化・ゴム弾性・膨潤・破壊を体系的に解説した国内初の本格的ゲル物理学教科書。
5. **増渕 雄一**『レオロジー』、朝倉書店 (2026).
   - 基礎理論から分子レオロジー（管モデル・スリップリンク）、測定・解析実践まで網羅した最新専門書。
6. **三宅 彰**「高分子と統計力学」、『高分子』**57**(2), 76–80 (2008). [J-STAGE](https://www.jstage.jst.go.jp/article/kobunshi1952/57/2/57_2_76/_pdf/-char/ja)
   - 高分子統計力学の歴史的発展（排除体積・ループ・レプリカ・カスケード等）を簡潔に俯瞰できる好総説（第 7 章の導線として有用）。

### C. 分子シミュレーションの定番教科書

1. **D. Frenkel and B. Smit**, *Understanding Molecular Simulation: From Algorithms to Applications* (3rd ed.), Academic Press (2023).
   - MD・MC・自由エネルギー計算・配置バイアス MC（CBMC）・希有事象サンプリングを統計力学の視点から解説するバイブル（第 3 版で最新手法を拡充）。
2. **M. P. Allen and D. J. Tildesley**, *Computer Simulation of Liquids* (2nd ed.), Oxford University Press (2017).
   - 液体の MD・MC 実装の実務的バイブル。時間積分・周期境界・長距離力・輸送係数計算の実装指針とコードが充実。

---

## 第 1 部：普遍性の幹 —「長くて曲がりやすいひも」の物理

### 第 1 章：単一鎖の普遍性とスケーリング

対応ノートブック：[01 理想鎖](./01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb) ／ [02 排除体積・SAW](./01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb) ／ [03 ブロブ・コイル-グロビュール](./01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb)

#### 教科書・レビュー
- **de Gennes (1979)** Ch. I（理想鎖・Flory スケーリング・ブロブの原典）
- **Rubinstein & Colby (2003)** Ch. 2–3（理想鎖、実在鎖、熱ブロブ・張力ブロブ）
- **Yamakawa & Yoshizaki (2016)** Ch. 1, 6（二定数理論 $z$ と摂動論・実験検証）
- **N. Madras and G. Slade**, *The Self-Avoiding Walk*, Birkhäuser (1993) ／ **G. F. Lawler and V. Limic**, *Random Walk: A Modern Introduction*, Cambridge University Press (2010)（ランダムウォーク・自己回避歩行の厳密数学理論の定番書）

#### アイデアの初出・古典原著論文
- **W. Kuhn**, *"Über die Gestalt fadenförmiger Moleküle in Lösungen"*, *Kolloid-Z.* **68**(1), 2–15 (1934). — ランダムコイル模型・クーン長の初出。
- **P. J. Flory**, *"The Configuration of Real Polymer Chains"*, *J. Chem. Phys.* **17**, 303–310 (1949). — 排除体積指数 $\nu_F = 3/5$ を導いた Flory 自由エネルギー論の初出。
- **M. D. Donsker**, *"An invariance principle for certain probability limit theorems"*, *Mem. Amer. Math. Soc.* **6**, 1–12 (1951). — **ドンスカーの不変原理**（ステップ分布の細部に依らずランダムウォーク経路全体がブラウン運動＝ガウス鎖へ収束する数学的証明）。
- **M. Fixman**, *"Excluded Volume in Polymer Chains"*, *J. Chem. Phys.* **23**, 1656–1659 (1955). — 排除体積の摂動展開と **Fixman パラメータ $z$（二定数理論）** の出発点。
- **P. Pincus**, *"Excluded Volume Effects and Stretched Polymer Chains"*, *Macromolecules* **9**(3), 386–388 (1976). — **張力ブロブ（Pincus blob）** と非線形伸長 $R \sim f^{2/3}$ の初出。
- **I. M. Lifshitz, A. Yu. Grosberg, and A. R. Khokhlov**, *"Some problems of the statistical physics of polymer chains with volume interaction"*, *Rev. Mod. Phys.* **50**, 683–713 (1978). — コイル-グロビュール転移の統計力学理論を確立した大総説。
- **N. Madras and A. D. Sokal**, *"The Pivot Algorithm: A Highly Efficient Monte Carlo Method for the Self-Avoiding Walk"*, *J. Stat. Phys.* **50**, 109–186 (1988). — SAW の高速エルゴード計算を実現した **Pivot 法 MC** の理論的基礎。
- **T. Hara and G. Slade**, *"Self-avoiding walk in five or more dimensions. I. The critical behaviour"*, *Commun. Math. Phys.* **147**(1), 101–136 (1992). — **レース展開**により $d \ge 5$ の SAW が厳密に理想鎖指数 $\nu = 1/2$ に従うことを証明。

#### 近年の重要成果・最新研究（数値物理＆厳密確率論）
- **G. F. Lawler, O. Schramm, and W. Werner**, *"On the scaling limit of planar self-avoiding walk"*, *Proc. Sympos. Pure Math.* **72**, Amer. Math. Soc. (2004). — 2 次元 SAW のスケーリング極限が **$\mathrm{SLE}_{8/3}$** に収束する予想を定式化。
- **N. Clisby**, *"Accurate Estimate of the Critical Exponent $\nu$ for Self-Avoiding Walks via a Fast Implementation of the Pivot Algorithm"*, *Phys. Rev. Lett.* **104**, 055702 (2010). DOI: `10.1103/PhysRevLett.104.055702` — 動的木構造（SAW-tree）により $N \sim 3.3 \times 10^7$ まで到達し、3 次元 SAW 指数 $\nu = 0.587597(7)$ を超高精度決定。
- **H. Duminil-Copin and S. Smirnov**, *"The connective constant of the honeycomb lattice equals $\sqrt{2+\sqrt{2}}$"*, *Ann. of Math.* **175**(3), 1653–1665 (2012). — 離散正則性を用いて 2 次元蜂の巣格子 SAW の結合定数を厳密証明（フィールズ賞受賞業績）。
- **R. Bauerschmidt, D. C. Brydges, and G. Slade**, *"Critical Two-Point Function of the 4-Dimensional Weakly Self-Avoiding Walk"*, *Commun. Math. Phys.* **338**(1), 169–193 (2015). — 上部臨界次元 $d = 4$ の弱自己回避歩行に対する厳密繰り込み群解析。
- **N. Clisby and B. Dünweg**, *"High-precision estimate of the hydrodynamic radius for self-avoiding walks"*, *Phys. Rev. E* **94**, 052102 (2016). — 流体力学的半径との普遍比 $R_g/R_H$ を高精度決定。

---

### 第 2 章：多鎖の重なり・遮蔽・絡み合い

対応ノートブック：[04 溶液クロスオーバー・遮蔽](./02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb) ／ [05 Kremer-Grest MD](./02_universal_many_chains_and_dynamics/05_kremer_grest_bead_spring_md.ipynb) ／ [06 Rouse/Zimm](./02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb) ／ [07 レプテーション](./02_universal_many_chains_and_dynamics/07_entanglement_and_reptation_tube_model.ipynb)

#### 教科書・レビュー
- **de Gennes (1979)** Ch. III（準希薄溶液・相関ブロブ・遮蔽）, Ch. VIII（レプテーション）
- **Doi & Edwards (1986)** Ch. 4（Rouse/Zimm）, Ch. 6–7（管モデル・レプテーション）
- **Rubinstein & Colby (2003)** Ch. 5（準希薄溶液）, Ch. 8–9（Rouse/Zimm・絡み合いダイナミクス）

#### アイデアの初出・古典原著論文
- **P. E. Rouse, Jr.**, *"A Theory of the Linear Viscoelastic Properties of Dilute Solutions of Coiling Polymers"*, *J. Chem. Phys.* **21**, 1272–1280 (1953). — **Rouse モデル**（非絡み合い鎖の固有モード解析）の初出。
- **B. H. Zimm**, *"Dynamics of Polymer Molecules in Dilute Solutions: Viscoelasticity, Flow and Dielectric Properties"*, *J. Chem. Phys.* **24**, 269–278 (1956). — 流体力学相互作用（Oseen テンソル）を取り入れた **Zimm モデル** の初出。
- **P.-G. de Gennes**, *"Reptation of a Polymer Chain in the Presence of Fixed Obstacles"*, *J. Chem. Phys.* **55**, 572–579 (1971). — **レプテーション（管モデル）** の革命的原著。
- **J. des Cloizeaux**, *"The Lagrangian theory of polymer solutions at intermediate concentrations"*, *J. Phys. (Paris)* **36**(4), 281–291 (1975). — 準希薄溶液の浸透圧スケーリング $\Pi \sim c^{9/4}$ の場の理論的導出。
- **M. Doi and S. F. Edwards**, *"Dynamics of concentrated polymer systems. Parts 1–3"*, *J. Chem. Soc., Faraday Trans. 2* **74**, 1789–1801; 1802–1817; 1818–1832 (1978). — レプテーションを定量的レオロジー理論へ昇華させた **Doi-Edwards 理論**。
- **T. Ohta and Y. Oono**, *"Conformation space renormalization theory of semidilute polymer solutions"*, *Phys. Lett. A* **89**(9), 460–464 (1982). — 希薄〜準希薄溶液を 1 本の解析式で結ぶ **太田–大野（配位空間 RG）クロスオーバー理論**。
- **K. Kremer and G. S. Grest**, *"Dynamics of entangled linear polymer melts: A molecular-dynamics simulation"*, *J. Chem. Phys.* **92**(8), 5057–5086 (1990). — 現代粗視化高分子 MD のデファクト標準 **Kremer-Grest ビーズスプリングモデル** の初出。
- **A. E. Likhtman and T. C. B. McLeish**, *"Quantitative Theory for Linear Dynamics of Linear Entangled Polymers"*, *Macromolecules* **35**(16), 6332–6343 (2002). — CLF・制約解放（CR）・縦緩和を統合した定量的管モデル。
- **R. Auhl, R. Everaers, G. S. Grest, K. Kremer, and S. J. Plimpton**, *"Equilibration of long chain polymer melts in computer simulations"*, *J. Chem. Phys.* **119**, 12718–12728 (2003). — 長鎖メルトの高速平衡化（Double-Bridging MC + MD）の標準手法。
- **R. Everaers, S. K. Sukumaran, G. S. Grest, C. Svaneborg, A. Sivasubramanian, and K. Kremer**, *"Rheology and Microscopic Topology of Entangled Polymeric Liquids"*, *Science* **303**(5659), 823–826 (2004). — **Primitive Path Analysis (PPA)** によりミクロな絡み合いトポロジーからプラトー弾性率を無パラメータ予測。

#### 近年の重要成果・最新研究
- **J. D. Halverson, W. B. Lee, G. S. Grest, A. Y. Grosberg, and K. Kremer**, *"Molecular dynamics simulation study of nonconcatenated ring polymers in a melt. I. Statics & II. Dynamics"*, *J. Chem. Phys.* **134**, 204904 & 204905 (2011). — 鎖端を持たない環状高分子メルトがレプテーションせず「折りたたまれたグロビュール（crumpled globule）」となり $D \sim N^{-2.4}, \eta_0 \sim N^{1.4}$ に従うことを実証。
- **B. Leimkuhler and C. Matthews**, *"Rational Construction of Stochastic Numerical Methods for Molecular Sampling"*, *Appl. Math. Res. eXpress* **2013**(1), 34–56 (2013). — ランジュバン MD の高精度分割法 **BAOAB アルゴリズム** の原著。
- **M. Kröger, J. D. Dietz, R. S. Hoy, and C. Luap**, *"The Z1+ package: Shortest multiple disconnected path for the analysis of entanglements in macromolecular systems"*, *Comput. Phys. Commun.* **283**, 108567 (2023). — 大規模絡み合いメルト・ブラシ・ナノ複合材料の原始経路（PPA+ / Z1+）高速トポロジー解析の最新標準。

---

## 第 2 部：ミクロ方向へ潜る — 普遍性の境界と化学的個性

### 第 3 章：局所構造・化学種依存・原子スケール計算

対応ノートブック：[08 WLC](./03_microscopic_details/08_semiflexible_chain_wlc.ipynb) ／ [09 全原子MD](./03_microscopic_details/09_all_atom_md_principles.ipynb) ／ [10 粗視化IBI](./03_microscopic_details/10_bottom_up_coarse_graining_ibi.ipynb) ／ [11 ガラス転移](./03_microscopic_details/11_glass_transition_and_cage_effect.ipynb) ／ [12 結晶化](./03_microscopic_details/12_polymer_crystallization.ipynb) ／ [13 電解質・トポロジー](./03_microscopic_details/13_polyelectrolytes_and_topology.ipynb) ／ [14 MI・MLIP](./03_microscopic_details/14_materials_informatics_and_mlip.ipynb)

#### 教科書・レビュー
- **Yamakawa & Yoshizaki (2016)**（みみず鎖・らせんみみず鎖・剛直鎖の決定版）
- **L. Berthier and G. Biroli**, *"Theoretical perspective on the glass transition and amorphous materials"*, *Rev. Mod. Phys.* **83**, 587–645 (2011). — ガラス転移理論（MCT・RFOT・動的不均一性）の現代的標準総説。
- **G. Strobl**, *"Crystallization and melting of bulk polymers: New observations, conclusions and a thermodynamic scheme"*, *Prog. Polym. Sci.* **31**(4), 398–442 (2006). — 高分子結晶化の多段階・中間相（mesomorphic）描像を論じた重要総説。
- **Frenkel & Smit (2023)** ／ **Allen & Tildesley (2017)**（全原子 MD・力場・長距離力）

#### アイデアの初出・古典原著論文
- **M. Avrami**, *"Kinetics of Phase Change. I. General Theory"*, *J. Chem. Phys.* **7**, 1103–1112 (1939). — 核生成・成長速度論の **Avrami 式** の初出。
- **O. Kratky and G. Porod**, *"Röntgenuntersuchung aufgelöster Fadenmoleküle"*, *Recl. Trav. Chim. Pays-Bas* **68**, 1106–1122 (1949). — **みみず鎖（WLC / Kratky-Porod モデル）** と持続長 $l_p$ の初出。
- **B. H. Zimm and W. H. Stockmayer**, *"The Dimensions of Chain Molecules Containing Branches and Rings"*, *J. Chem. Phys.* **17**, 1301–1314 (1949). — 分岐鎖・環状鎖の収縮比（$g$ 因子）の初出。
- **J. I. Lauritzen, Jr. and J. D. Hoffman**, *"Theory of Formation of Polymer Crystals with Folded Chains in Dilute Solution"*, *J. Res. Natl. Bur. Stand. Sect. A* **64A**, 73–102 (1960). — 折りたたみ鎖ラメラ成長の **Hoffman-Lauritzen 理論** の初出。
- **G. Adam and J. H. Gibbs**, *"On the Temperature Dependence of Cooperative Relaxation Properties in Glass-Forming Liquids"*, *J. Chem. Phys.* **43**, 139–146 (1965). — 協同再配置領域（CRR）と配置エントロピーを結ぶ **Adam-Gibbs 理論**。
- **L. Verlet**, *"Computer 'Experiments' on Classical Fluids. I. Thermodynamical Properties of Lennard-Jones Molecules"*, *Phys. Rev.* **159**(1), 98–103 (1967). — MD 時間積分の基礎 **Verlet 法** の原著。
- **G. S. Manning**, *"Limiting Laws and Counterion Condensation in Polyelectrolyte Solutions I. Colligative Properties"*, *J. Chem. Phys.* **51**, 924–933 (1969). — 高分子電解質の **Manning 対イオン凝縮** の初出。
- **J. F. Marko and E. D. Siggia**, *"Stretching DNA"*, *Macromolecules* **28**(26), 8759–8770 (1995). — 1 分子 DNA 伸長実験の標準式 **Marko-Siggia 補間式**。
- **A. V. Dobrynin, R. H. Colby, and M. Rubinstein**, *"Scaling Theory of Polyelectrolyte Solutions"*, *Macromolecules* **28**(6), 1859–1871 (1995). — 静電ブロブによる高分子電解質溶液スケーリング理論の決定版。
- **D. Reith, M. Pütz, and F. Müller-Plathe**, *"Deriving effective mesoscale potentials from atomistic simulations"*, *J. Comput. Chem.* **24**(13), 1624–1636 (2003). — **反復ボルツマン反転（IBI）** の原著。
- **J. Behler and M. Parrinello**, *"Generalized Neural-Network Representation of High-Dimensional Potential-Energy Surfaces"*, *Phys. Rev. Lett.* **98**, 146401 (2007). — **機械学習原子間ポテンシャル（MLIP / 高次元 NNP）** の幕開け。
- **W. G. Noid, J.-W. Chu, G. S. Ayton, V. Krishna, S. Izvekov, G. A. Voth, A. Das, and H. C. Andersen**, *"The multiscale coarse-graining method. I. A rigorous bridge between atomistic and coarse-grained models"*, *J. Chem. Phys.* **128**, 244114 (2008). — Force Matching / **MS-CG** の変分原理。

#### 近年の重要成果・最新研究
- **J. Wang, S. Olsson, C. Wehmeyer, A. Pérez, N. E. Charron, G. De Fabritiis, F. Noé, and C. Clementi**, *"Machine Learning of Coarse-Grained Molecular Dynamics Force Fields"*, *ACS Cent. Sci.* **5**(5), 755–767 (2019). — ニューラルネットによる多体粗視化力場 **CGnet** の先駆け。
- **A. M. Rumyantsev, N. E. Jackson, and J. J. de Pablo**, *"Polyelectrolyte Complex Coacervates: Recent Developments and New Frontiers"*, *Annu. Rev. Condens. Matter Phys.* **12**, 155–176 (2021). — 異符号高分子電解質による複合コアセルベーション（生体凝縮体・水中接着）の最新総説。
- **S. Batzner, A. Musaelian, L. Sun, M. Geiger, J. P. Mailoa, M. Kornbluth, N. Molinari, T. E. Smidt, and B. Kozinsky**, *"E(3)-equivariant graph neural networks for data-efficient and accurate interatomic potentials"*, *Nat. Commun.* **13**, 2453 (2022). — $E(3)$ 同変 GNN ポテンシャル **NequIP**。
- **I. Batatia, D. P. Kovacs, G. Simm, C. Ortner, and G. Csányi**, *"MACE: Higher Order Equivariant Message Passing Neural Networks for Fast and Accurate Force Fields"*, *Adv. Neural Inf. Process. Syst.* **35** (NeurIPS 2022). — 高次多体同変 MLIP の現在の主力 **MACE**。
- **Y. Hayashi, J. Shiomi, J. Morikawa, and R. Yoshida**, *"RadonPy: automated physical property calculation using all-atom classical molecular dynamics simulations for polymer informatics"*, *npj Comput. Mater.* **8**, 222 (2022). — 日本発・高分子全原子 MD 物性計算の完全自動化基盤 **RadonPy**。
- **C. Kuenneth and R. Ramprasad**, *"polyBERT: a chemical language model to enable fully machine-driven ultrafast polymer informatics"*, *Nat. Commun.* **14**, 4099 (2023). — 高分子 SMILES を自然言語として学習する基盤モデル **polyBERT**。
- **M. Majewski, A. Pérez, P. Thölke, S. Doerr, N. E. Charron, T. Giorgino, B. E. Husic, C. Clementi, F. Noé, and G. De Fabritiis**, *"Machine learning coarse-grained potentials of protein thermodynamics"*, *Nat. Commun.* **14**, 5739 (2023).
- **N. E. Charron, K. Bonneau, A. S. Pasos-Trejo, A. Guljas, Y. Chen, F. Musil, G. De Fabritiis, F. Noé, and C. Clementi**, *"Navigating protein landscapes with a machine-learned transferable coarse-grained model"*, *Nat. Chem.* **17**, 1284–1292 (2025). — 未知配列へ転移可能な汎用 ML 粗視化力場の最新到達点。

---

## 第 3 部：マクロ・メソ現象へ広がる — 集合体の構造・流動・力学

### 第 4 章：相分離・自己組織化・界面

対応ノートブック：[15 Flory-Huggins](./04_phase_separation_and_self_assembly/15_flory_huggins_and_phase_diagram.ipynb) ／ [16 スピノーダル分解](./04_phase_separation_and_self_assembly/16_spinodal_decomposition_cahn_hilliard.ipynb) ／ [17 ブロック共重合体 SCFT](./04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb) ／ [18 DPD](./04_phase_separation_and_self_assembly/18_dissipative_particle_dynamics_dpd.ipynb) ／ [19 高分子ブラシ](./04_phase_separation_and_self_assembly/19_polymer_brushes_and_interfaces.ipynb)

#### 教科書・レビュー
- **Rubinstein & Colby (2003)** Ch. 4（Flory-Huggins・相図）
- **土井・小貫 (1992)** ／ **太田 (2000)**（Cahn-Hilliard・スピノーダル分解・ミクロ相分離ダイナミクス）
- **Fredrickson (2006)** ／ **Fredrickson & Delaney (2023)**（SCFT・FTS の決定版）

#### アイデアの初出・古典原著論文
- **P. J. Flory**, *"Thermodynamics of High Polymer Solutions"*, *J. Chem. Phys.* **10**, 51–61 (1942) ／ **M. L. Huggins**, *"Thermodynamics of High Polymer Solutions"*, *Ann. N. Y. Acad. Sci.* **43**, 1–32 (1942). — **Flory-Huggins 理論** の初出。
- **J. W. Cahn and J. E. Hilliard**, *"Free Energy of a Nonuniform System. I. Interfacial Free Energy"*, *J. Chem. Phys.* **28**, 258–267 (1958). — 界面エネルギーと **Cahn-Hilliard / Phase-Field 理論** の出発点。
- **S. Alexander**, *"Adsorption of chain molecules with a polar head: a scaling description"*, *J. Phys. (Paris)* **38**(8), 983–987 (1977) ／ **P.-G. de Gennes**, *"Conformations of Polymers Attached to an Interface"*, *Macromolecules* **13**(5), 1069–1075 (1980). — **Alexander–de Gennes 高分子ブラシ理論**。
- **L. Leibler**, *"Theory of Microphase Separation in Block Copolymers"*, *Macromolecules* **13**(6), 1602–1617 (1980). — ブロック共重合体の弱分離理論と $(\chi N)_c \approx 10.5$ の初出。
- **S. T. Milner, T. A. Witten, and M. E. Cates**, *"Theory of the Grafted Polymer Brush"*, *Macromolecules* **21**(8), 2610–2619 (1988). — 高分子ブラシの放物線密度分布を導いた **MWC 理論**。
- **P. J. Hoogerbrugge and J. M. V. A. Koelman**, *"Simulating Microscopic Hydrodynamic Phenomena with Dissipative Particle Dynamics"*, *Europhys. Lett.* **19**(3), 155–160 (1992). — **DPD** の初出。
- **M. W. Matsen and M. Schick**, *"Stable and Unstable Phases of a Diblock Copolymer Melt"*, *Phys. Rev. Lett.* **72**(16), 2660–2663 (1994). — 数値 SCFT により **ジャイロイド相（$Ia\bar{3}d$）** の熱力学的安定性を確立。
- **P. Español and P. Warren**, *"Statistical Mechanics of Dissipative Particle Dynamics"*, *Europhys. Lett.* **30**(4), 191–196 (1995) ／ **R. D. Groot and P. B. Warren**, *"Dissipative particle dynamics: Bridging the gap between atomistic and mesoscopic simulation"*, *J. Chem. Phys.* **107**, 4423–4435 (1997). — DPD の揺動散逸定理と $\chi$ パラメータ対応式を確立。

#### 近年の重要成果・最新研究
- **S. Lee, M. J. Bluemle, and F. S. Bates**, *"Discovery of a Frank-Kasper $\sigma$ Phase in Sphere-Forming Block Copolymer Melts"*, *Science* **330**(6002), 349–353 (2010). — ブロック共重合体の自己組織化で金属合金様の複雑 **Frank-Kasper $\sigma$ 相** を発見し、ソフト準結晶研究の潮流を開拓。
- **J.-M. Choi, A. S. Holehouse, and R. V. Pappu**, *"Physical Principles Underlying the Complex Biology of Intracellular Phase Transitions"*, *Annu. Rev. Biophys.* **49**, 107–133 (2020). DOI: `10.1146/annurev-biophys-121219-081629` — 細胞内液-液相分離（LLPS）を高分子物理の **Stickers-and-Spacers 描像** で定式化。
- **R. V. Pappu, S. R. Cohen, F. Dar, M. Farag, and M. Kar**, *"Phase Transitions of Associative Biomacromolecules"*, *Chem. Rev.* **123**(14), 8945–8987 (2023). DOI: `10.1021/acs.chemrev.2c00814` — 生体高分子凝縮体における相分離とパーコレーション（ネットワーク形成）の結合転移を総括。
- **G. Tesei, A. I. Trolle, N. Jonsson, J. Betz, F. E. Knudsen, F. Pesce, K. E. Johansson, and K. Lindorff-Larsen**, *"Conformational ensembles of the human intrinsically disordered proteome"*, *Nature* **626**, 897–904 (2024). — ヒト全天然変性タンパク質領域（約 28,000 配列）の配座アンサンブルを粗視化 MD（CALVADOS）で網羅計算し、配列依存の見かけの Flory 指数 $\nu$ と細胞内相分離傾向・機能局在の対応を実証。
- **G. H. Fredrickson and K. T. Delaney**, *Field-Theoretic Simulations in Soft Matter and Quantum Fluids*, Oxford University Press (2023). — 複素ランジュバン FTS による大規模メソスケール計算の最新体系書。

---

### 第 5 章：マクロな流動と粘弾性

対応ノートブック：[20 線形粘弾性](./05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb) ／ [21 非線形レオロジー・構成則](./05_rheology_and_viscoelasticity/21_nonlinear_rheology_constitutive_models.ipynb)

#### 教科書・レビュー
- **Ferry (1980)**（線形粘弾性・時間-温度換算則のバイブル）
- **Doi & Edwards (1986)** Ch. 7（分子レオロジー構成則）
- **Larson (1999)** ／ **増渕 (2026)**（複雑流体・高分子レオロジーの現代標準書）

#### アイデアの初出・古典原著論文
- **J. G. Oldroyd**, *"On the Formulation of Rheological Equations of State"*, *Proc. R. Soc. Lond. A* **200**(1063), 523–541 (1950). — 客観的時間微分と **Oldroyd-B モデル** の原著。
- **M. L. Williams, R. F. Landel, and J. D. Ferry**, *"The Temperature Dependence of Relaxation Mechanisms in Amorphous Polymers and Other Glass-forming Liquids"*, *J. Am. Chem. Soc.* **77**(14), 3701–3707 (1955). — 時間-温度換算則の **WLF 式** の初出。
- **H. Giesekus**, *"A Simple Constitutive Equation for Fluid Polymers Based on the Concept of Deformation-Dependent Tensorial Mobility"*, *J. Non-Newtonian Fluid Mech.* **11**(1–2), 69–109 (1982). — せん断減粘・法線応力差を記述する **Giesekus モデル**。
- **T. C. B. McLeish and R. G. Larson**, *"Molecular constitutive equations for a class of branched polymers: The pom-pom polymer"*, *J. Rheol.* **42**(1), 81–110 (1998). — 分岐高分子（LDPE 等）の伸長ひずみ硬化とせん断減粘を同時再現する **Pom-Pom モデル**。
- **A. E. Likhtman and R. S. Graham**, *"Simple constitutive equation for linear polymer melts derived from molecular theory: Rolie–Poly equation"*, *J. Non-Newtonian Fluid Mech.* **114**(1), 1–12 (2003). — 管モデル・CCR・鎖伸長を 1 本の微分構成則に凝縮した **Rolie-Poly 方程式**。

#### 近年の重要成果・最新研究
- **T. C. O'Connor, N. J. Alvarez, and M. O. Robbins**, *"Relating Chain Conformations to Extensional Stress in Entangled Polymer Melts"*, *Phys. Rev. Lett.* **121**, 047801 (2018). — 大規模非平衡 MD（Kraynik-Reinelt 境界条件）により、強伸長流動下における絡み合いメルトの管収縮・絡み合い解除と伸長粘性のミクロ起源を解明。

---

### 第 6 章：ネットワーク・ゲル・ゴム弾性・破壊

対応ノートブック：[22 ゲル化・パーコレーション](./06_networks_gels_and_fracture/22_gelation_and_percolation.ipynb) ／ [23 ゴム弾性・超弾性](./06_networks_gels_and_fracture/23_rubber_elasticity_and_hyperelasticity.ipynb) ／ [24 ゲル膨潤 Flory-Rehner](./06_networks_gels_and_fracture/24_gel_swelling_flory_rehner.ipynb) ／ [25 網目変形・破壊](./06_networks_gels_and_fracture/25_network_deformation_and_fracture.ipynb)

#### 教科書・レビュー
- **Rubinstein & Colby (2003)** Ch. 6–7（ゲル化・ゴム弾性・膨潤）
- **Stauffer & Aharony (1994)**（パーコレーション理論）
- **酒井 崇匡 編 (2017)**『高分子ゲルの物理学』（均一モデルゲル・欠陥・破壊まで網羅）

#### アイデアの初出・古典原著論文
- **P. J. Flory**, *"Molecular Size Distribution in Three Dimensional Polymers. I–III"*, *J. Am. Chem. Soc.* **63**, 3083–3100 (1941) ／ **W. H. Stockmayer**, *"Theory of Molecular Size Distribution and Gel Formation in Branched-Chain Polymers"*, *J. Chem. Phys.* **11**, 45–55 (1943). — **Flory-Stockmayer ゲル化理論**。
- **H. M. James and E. Guth**, *"Theory of the Elastic Properties of Rubber"*, *J. Chem. Phys.* **11**, 455–481 (1943). — 架橋点揺らぎを許す **ファントム網目モデル** の初出。
- **P. J. Flory and J. Rehner, Jr.**, *"Statistical Mechanics of Cross-Linked Polymer Networks I & II"*, *J. Chem. Phys.* **11**, 512–520; 521–526 (1943). — 混合浸透圧と網目弾性の釣合による **Flory-Rehner 膨潤理論**。
- **G. J. Lake and A. G. Thomas**, *"The strength of highly elastic materials"*, *Proc. R. Soc. Lond. A* **300**, 108–119 (1967). — 架橋鎖 1 本の全結合エネルギー散逸を導いた **Lake-Thomas 破壊理論**。
- **T. Tanaka**, *"Collapse of Gels and the Critical Endpoint"*, *Phys. Rev. Lett.* **40**, 820–823 (1978). — ゲルの不連続 **体積相転移** の発見。
- **H. H. Winter and F. Chambon**, *"Analysis of Linear Viscoelasticity of a Crosslinking Polymer at the Gel Point"*, *J. Rheol.* **30**(2), 367–382 (1986). — ゲル点で $G'(\omega) \sim G''(\omega) \sim \omega^n$（$\tan\delta$ 周波数非依存）となる **Winter-Chambon 則**。
- **E. M. Arruda and M. C. Boyce**, *"A three-dimensional constitutive model for the large stretch behavior of rubber elastic materials"*, *J. Mech. Phys. Solids* **41**(2), 389–412 (1993). — 非ガウス有限伸長超弾性体の代表モデル **Arruda-Boyce 8 鎖モデル**。
- **M. E. J. Newman and R. M. Ziff**, *"Efficient Monte Carlo Algorithm and High-Precision Results for Percolation"*, *Phys. Rev. Lett.* **85**, 4104–4107 (2000). — Union-Find による $O(N)$ **Newman-Ziff パーコレーション算法**。
- **M. Rubinstein and S. Panyukov**, *"Elasticity of Polymer Networks"*, *Macromolecules* **35**(17), 6670–6686 (2002). — 永久架橋と絡み合いスリップ管を統合した非アフィン網目弾性理論。
- **J. P. Gong, Y. Katsuyama, T. Kurokawa, and Y. Osada**, *"Double-Network Hydrogels with Extremely High Mechanical Strength"*, *Adv. Mater.* **15**(14), 1155–1158 (2003). — 犠牲結合による超高強度 **ダブルネットワーク（DN）ゲル** の先駆論文。
- **T. Sakai, T. Matsunaga, Y. Yamamoto, C. Ito, R. Yoshida, S. Suzuki, N. Sasaki, M. Shibayama, and U.-i. Chung**, *"Design and Fabrication of a High-Strength Hydrogel with Ideally Homogeneous Network Structure from Tetrahedron-like Macromonomers"*, *Macromolecules* **41**(14), 5379–5384 (2008). — 理論検証の黄金標準となった均一網目 **Tetra-PEG ゲル**。

#### 近年の重要成果・最新研究
- **D. Montarnal, M. Capelot, F. Tournilhac, and L. Leibler**, *"Silica-Like Malleable Materials from Permanent Organic Networks"*, *Science* **334**(6058), 965–968 (2011). — 会合型動的共有結合交換により再成形・リサイクルできる網目高分子 **ヴィトリマー（Vitrimer）** を創製。
- **M. Zhong, R. Wang, K. Kawamoto, B. D. Olsen, and J. A. Johnson**, *"Quantifying the impact of molecular defects on polymer network elasticity"*, *Science* **353**(6305), 1264–1268 (2016). — 一次・高次ループ欠陥が弾性率に及ぼす影響を厳密定量化した **Real Elastic Network Theory (RENT)**。
- **C. Liu, N. Morimoto, L. Jiang, S. Kawahara, T. Noritomi, H. Yokoyama, K. Mayumi, and K. Ito**, *"Tough hydrogels with rapid self-reinforcement"*, *Science* **372**(6546), 1078–1081 (2021). — 可動環状架橋（**スライドリングゲル**）の伸長誘起結晶化により、損傷を伴わずほぼ 100% 回復する高靱性ゲルを実現。
- **S. Wang, Y. Hu, T. B. Kouznetsova, L. Sapir, D. Chen, A. Herzog-Arbeitman, J. A. Johnson, M. Rubinstein, and S. L. Craig**, *"Facile mechanochemical cycloreversion of polymer cross-linkers enhances tear resistance"*, *Science* **380**(6651), 1248–1252 (2023). — 網目に「あえて弱い結合」を混ぜることで亀裂先端の応力を分散し引き裂きエネルギーを 1 桁高める新原理（Lake-Thomas 理論の現代的拡張）。

---

## 補論：数理統計力学の深化

### 第 7 章：繰り込み群とループ・レプリカ・カスケード

対応ノートブック：[26 繰り込み群](./07_mathematical_statistical_physics/26_renormalization_group_and_universality.ipynb) ／ [27 ループエントロピー](./07_mathematical_statistical_physics/27_loop_entropy_and_helix_coil.ipynb) ／ [28 レプリカ理論](./07_mathematical_statistical_physics/28_replica_theory_and_quenched_networks.ipynb) ／ [29 カスケード理論](./07_mathematical_statistical_physics/29_cascade_theory_and_physical_gels.ipynb)

#### 教科書・レビュー
- **de Gennes (1979)** Ch. X（$n \to 0$ 対応と繰り込み群）
- **des Cloizeaux & Jannink (1990)**（高分子場の理論・直接繰り込み群の決定版）
- **P. M. Goldbart, H. E. Castillo, and A. Zippelius**, *"Randomly Crosslinked Macromolecular Systems: Vulcanisation Transition to and Properties of the Amorphous Solid State"*, *Adv. Phys.* **45**(5), 393–468 (1996). — 凍結架橋網目のレプリカ場の理論とアモルファス固体転移の大総説。
- **Tanaka (2011)**（カスケード分岐過程と熱可逆物理ゲルの決定版）
- **三宅 彰 (2008)**（『高分子』**57**(2), 76–80）

#### アイデアの初出・古典原著論文
- **繰り込み群 [26]**：
  - **K. G. Wilson and M. E. Fisher**, *"Critical Exponents in 3.99 Dimensions"*, *Phys. Rev. Lett.* **28**(4), 240–243 (1972). — $\epsilon = 4 - d$ 展開の初出。
  - **P.-G. de Gennes**, *"Exponents for the excluded volume problem as derived by the Wilson method"*, *Phys. Lett. A* **38**(5), 339–340 (1972). — 排除体積高分子と $O(n \to 0)$ 磁性モデルの厳密対応の初出。
  - **T. Ohta and Y. Oono**, *Phys. Lett. A* **89**(9), 460–464 (1982). — 配位空間繰り込み群（CSRG）。
- **ループエントロピー・DNA 融解 [27]**：
  - **H. Jacobson and W. H. Stockmayer**, *"Intramolecular Reaction in Polycondensations. I. The Theory of Linear Systems"*, *J. Chem. Phys.* **18**, 1600–1606 (1950). — 環化確率 $l^{-3/2}$ の **Jacobson-Stockmayer 理論**。
  - **B. H. Zimm and J. K. Bragg**, *"Theory of the Phase Transition between Helix and Random Coil in Polypeptide Chains"*, *J. Chem. Phys.* **31**, 526–535 (1959). — 転送行列による **Zimm-Bragg 模型**。
  - **D. Poland and H. A. Scheraga**, *"Occurrence of a Phase Transition in Nucleic Acid Models"*, *J. Chem. Phys.* **45**, 1464–1469 (1966). — ループエントロピーとポリ対数関数による **Poland-Scheraga DNA 融解理論**。
  - **Y. Kafri, D. Mukamel, and L. Peliti**, *"Why is the DNA Denaturation Transition First Order?"*, *Phys. Rev. Lett.* **85**, 4988–4991 (2000). — ループと残鎖の排除体積により DNA 融解指数 $c > 2$ となり厳密に一次転移化することを証明。
- **レプリカ理論 [28]**：
  - **S. F. Edwards and P. W. Anderson**, *"Theory of spin glasses"*, *J. Phys. F: Met. Phys.* **5**(5), 965–974 (1975). — スピングラス秩序変数とレプリカトリックの原点。
  - **R. T. Deam and S. F. Edwards**, *"The theory of rubber elasticity"*, *Phil. Trans. R. Soc. Lond. A* **280**(1297), 317–353 (1976). — 凍結架橋網目の **Deam-Edwards レプリカゴム弾性理論** の原著。
- **カスケード理論・物理ゲル [29]**：
  - **M. Gordon**, *"Good's theory of cascade processes applied to the statistics of polymer distributions"*, *Proc. R. Soc. Lond. A* **268**(1333), 240–259 (1962). — 確率母関数による **Gordon カスケード理論** の初出。
  - **C. W. Macosko and D. R. Miller**, *"A New Derivation of Average Molecular Weights of Nonlinear Polymers"* & *"Post-Gel Properties"*, *Macromolecules* **9**(2), 199–206; 206–211 (1976). — 再帰的条件確率による **Macosko-Miller 理論**。
  - **F. Tanaka and W. H. Stockmayer**, *"Thermoreversible Gelation with Junctions of Variable Multiplicity"*, *Macromolecules* **27**(14), 3943–3954 (1994). — 多重架橋点をもつ熱可逆物理ゲルの統計力学。

#### 近年の重要成果・最新研究
- **M. V. Kompaniets and E. Panzer**, *"Minimally subtracted six-loop renormalization of $O(n)$-symmetric $\phi^4$ theory and critical exponents"*, *Phys. Rev. D* **96**, 036016 (2017). — 6-loop $\epsilon$ 展開＋ボレル再総和により $n \to 0$（SAW）の臨界指数 $\nu$ を場の理論から最高精度算出。
- **M. Zhong et al.** (*Science* **353**, 1264, 2016) ／ **R. V. Pappu et al.** (*Chem. Rev.* **123**, 8945, 2023) — それぞれ古典カスケード理論を超える「ループ欠陥を含む現実網目（RENT）」および「多価会合による生体凝縮体のパーコレーション＋相分離」への現代的展開。

---

---

## 発展編：非平衡・動的網目・フロンティア基礎

### 第 8 章：アクティブ鎖・過渡網目・非マルコフ粗視化・配列＆相関輸送

対応ノートブック：[30 アクティブ高分子](./08_frontiers_nonequilibrium_and_dynamic_networks/30_active_polymers_and_nonequilibrium.ipynb) ／ [31 過渡網目・Sticky Rouse・ヴィトリマー](./08_frontiers_nonequilibrium_and_dynamic_networks/31_transient_network_and_sticky_rouse.ipynb) ／ [32 Mori-Zwanzig・GLE](./08_frontiers_nonequilibrium_and_dynamic_networks/32_mori_zwanzig_and_gle_coarse_graining.ipynb) ／ [33 配列 SCD・相関 SPE](./08_frontiers_nonequilibrium_and_dynamic_networks/33_sequence_heteropolymers_and_ion_transport.ipynb)

#### 統一枠組み・教科書・大総説
- **H. C. Öttinger**, *Beyond Equilibrium Thermodynamics*, Wiley (2005) — 非平衡・非線形・反応を熱力学整合に統合する **GENERIC 形式**。
- **A. Onuki**, *Phase Transition Dynamics*, Cambridge Univ. Press (2002) — 非平衡相分離・流動カップリングの大著。
- **M. C. Marchetti et al.**, *"Hydrodynamics of soft active matter"*, *Rev. Mod. Phys.* **85**, 1143–1189 (2013) ／ **R. G. Winkler & G. Gompper**, *"The physics of active polymers and filaments"*, *J. Chem. Phys.* **153**, 040901 (2020).
- **T. C. B. McLeish**, *"Tube theory of entangled polymer dynamics"*, *Adv. Phys.* **51**(6), 1379–1527 (2002) ／ **J. M. Dealy, D. J. Read, & R. G. Larson**, *Structure and Rheology of Molten Polymers* (2nd ed.), Hanser (2018).

#### 原著・古典論文
- **過渡網目（TNT）・Sticky Rouse・力誘起解離 [31]**：
  - **M. S. Green & A. V. Tobolsky**, *J. Chem. Phys.* **14**, 80–92 (1946) ／ **M. Yamamoto**, *J. Phys. Soc. Jpn.* **11**, 413–421 (1956)（TNT の基礎と非線形一般化）.
  - **G. I. Bell**, *Science* **200**(4342), 618–627 (1978)（Bell の力誘起結合解離則）.
  - **L. Leibler, M. Rubinstein, & R. H. Colby**, *Macromolecules* **24**(16), 4701–4707 (1991)（Sticky Reptation / Sticky Rouse）.
  - **F. Tanaka & S. F. Edwards**, *Macromolecules* **25**(5), 1516–1523 (1992)（物理ゲルの過渡網目理論）.
  - **F. J. Vernerey, R. Long, & R. Brighenti**, *J. Mech. Phys. Solids* **107**, 1–20 (2017)（現代連続体 TNT）.
- **Mori-Zwanzig 射影・GLE [32]**：
  - **R. Zwanzig**, *Phys. Rev.* **124**, 983–992 (1961) ／ **H. Mori**, *Prog. Theor. Phys.* **33**(3), 423–455 (1965).
- **配列制御ヘテロ高分子・相関イオン輸送 [33]**：
  - **R. K. Das & R. V. Pappu**, *Proc. Natl. Acad. Sci. USA* **110**(33), 13392–13397 (2013)（電荷パターン指標 $\kappa$）.
  - **L. Sawle & K. Ghosh**, *J. Chem. Phys.* **143**(8), 085101 (2015)（SCD 指標）.
  - **K. D. Fong, J. Self, K. M. Diederichsen, B. M. Wood, B. D. McCloskey, & K. A. Persson**, *Macromolecules* **53**(11), 4141–4157 (2020)（Onsager 輸送行列と負の輸率）.

---

## 今後の展望：2024〜2026 年の主要ロードマップ・総説（今後 5 年の重要文献）

今後 5 年（2027〜2031 年）の研究潮流の詳細は **[FUTURE_DIRECTIONS.md](./FUTURE_DIRECTIONS.md)** にまとめています。以下はその中でも特に指針となる主要ロードマップ・大総説です：

- **汎用 MLIP・基盤モデル**：
  - **T. W. Ko, R. Liu, ..., R. Drautz, and S. P. Ong**, *"Machine Learning Interatomic Potentials for Accurate, Large-Scale Simulations of Materials"*, *Chem. Rev.* (2026). DOI: `10.1021/acs.chemrev.6c00401`
  - **R. Jacobs, D. Morgan, S. Attarian, et al.**, *"A practical guide to machine learning interatomic potentials – Status and future"*, *Curr. Opin. Solid State Mater. Sci.* **35**, 101214 (2025). DOI: `10.1016/j.cossms.2025.101214`
  - **I. Batatia et al.**, *"A foundation model for atomistic materials chemistry"*, *J. Chem. Phys.* (2025). DOI: `10.1063/5.0297006`（MACE-MP-0）
- **アクティブ高分子・生体凝縮体**：
  - **D. Aierken, ..., A. Y. Grosberg, F. Jülicher, K. Kremer, ..., and D. Zwicker**, *"Roadmap for Condensates in Cell Biology"*, *PRX Life* **4**(3), 032501 (2026).
  - **T. Sakaue and E. Carlon**, *"Physics of active polymers: Scaling analysis via a compounding formula"*, *Phys. Rev. E* **114**(1), 015424 (2026).
- **動的共有結合網目（CANs / ヴィトリマー）**：
  - **M. Sun, W. R. Dichtel et al.**, *"Covalent Adaptable Networks: Reprocessable Cross-Linked Polymers"*, *Chem. Rev.* **126**(3), 1829–1948 (2026).
  - **A. V. Karatrantos, O. Couture, C. Hesse, and D. F. Schmidt**, *"Molecular Simulation of Covalent Adaptable Networks and Vitrimers: A Review"*, *Polymers* **16**(10), 1373 (2024). DOI: `10.3390/polym16101373`
- **非自明トポロジー（環状高分子レオロジー）**：
  - **C. M. Schroeder, R. Everaers, K. Kremer, ..., M. Rubinstein, K. S. Schweizer, and D. Vlassopoulos**, *"Ring polymer physics and rheology: Challenges and opportunities"*, *J. Rheol.* **70**(1), 183–216 (2026). DOI: `10.1122/8.0001099`
- **定量メカノケミストリー・網目破壊**：
  - **G. E. Sanoja and C. Creton**, *"Quantitative Mechanochemistry: A Chemical Tool to Bridge Polymer Physics and Mechanics of Soft Polymer Networks"*, *Annu. Rev. Chem. Biomol. Eng.* **16**(1), 321–347 (2025). DOI: `10.1146/annurev-chembioeng-092220-113154`
- **イオン輸送・高分子電解質**：
  - **Y. Shao, H. Gudla, J. Mindemark, D. Brandell, and C. Zhang**, *"Ion Transport in Polymer Electrolytes: Building New Bridges between Experiment and Molecular Simulation"*, *Acc. Chem. Res.* **57**(8), 1123–1134 (2024). DOI: `10.1021/acs.accounts.3c00791`

---

## 最新動向を追うための主要学術誌

- **高分子物理・合成・物性の中核**：*Macromolecules* (ACS)、*ACS Macro Letters*、*Polymer*、*Progress in Polymer Science*（大総説）
- **ソフトマター・統計物理・シミュレーション**：*Soft Matter* (RSC)、*The Journal of Chemical Physics* (AIP)、*Physical Review Letters* / *Physical Review E* / *Physical Review X* (APS)、*Journal of Rheology* (SOR)
- **計算材料科学・機械学習連携**：*npj Computational Materials*、*Journal of Chemical Theory and Computation* (ACS)、*Nature Communications* / *Nature Chemistry* / *Science*
- **国内学会誌・和文解説**：『高分子』『高分子論文集』『日本レオロジー学会誌』
