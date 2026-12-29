# 高分子物理学・シミュレーション 総まとめチートシート

[README（全体地図・目次）へ戻る](./README.md)

全8章・33事例で扱う**主要数式・スケーリング指数・無次元パラメータ・シミュレーション手法の使い分け**を1ページで俯瞰できるクイックリファレンスです。

---

## 1. 最重要スケーリング則・臨界指数マスター表

| 領域・現象 | 物理量 | スケーリング則（3次元） | 備考・物理的意味 | 該当ノート |
| :--- | :--- | :--- | :--- | :---: |
| **理想鎖（ガウス鎖 / メルト）** | 鎖サイズ $R, R_g$ | $R = b N^{1/2},\quad R_g^2 = R^2 / 6$ | エントロピーバネ定数 $k = 3 k_B T / (N b^2)$ | [01](./01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb) |
| **排除体積鎖（良溶媒 SAW）** | 鎖サイズ $R_F$ / 熱ブロブ $\xi_T$ | $R_F \sim b N^{\nu}$ ($\nu \approx 0.5876$, Flory $3/5$)、$\xi_T \simeq b^4/|v|$ | 二定数理論 $N/g_T \simeq z^2$、上部臨界次元 $d_c = 4$ | [02](./01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb), [03](./01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb), [26](./07_mathematical_statistical_physics/26_renormalization_group_and_universality.ipynb) |
| **貧溶媒（グロビュール）** | 鎖サイズ $R$ | $R \sim b N^{1/3}$ | 一定密度の球状凝縮（$v < 0$） | [03](./01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb) |
| **張力ブロブ（Pincus）** | 伸長距離 $R(f)$ | $R \sim f^1$（弱力）$\to f^{2/3}$（中力） | ブロブサイズ $\xi_f = k_B T / f$ | [03](./01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb) |
| **溶液の重なり濃度** | 重なり濃度 $\phi^*$ | $\phi^* \sim N^{1 - 3\nu} \approx N^{-0.764}$ | Flory 近似では $N^{-4/5}$ | [04](./02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb) |
| **準希薄溶液（良溶媒）** | 相関長 $\xi$ / 浸透圧 $\Pi$ | $\xi \sim \phi^{-\nu/(3\nu-1)} \approx \phi^{-0.77}$ / $\Pi \sim \phi^{3\nu/(3\nu-1)} \approx \phi^{2.31}$ | Flory 近似：$\xi \sim \phi^{-3/4},\ \Pi \sim \phi^{9/4}$ | [04](./02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb) |
| **メルトでの Flory 遮蔽** | 鎖サイズ $R(\phi)$ | $R(\phi) \sim b N^{1/2} \phi^{-(2\nu-1)/(2(3\nu-1))} \xrightarrow{\phi\to 1} b N^{1/2}$ | 溶融体中では排除体積が遮蔽され理想鎖化 | [04](./02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb) |
| **Rouse モデル（非絡み合い）** | 拡散 $D_R$ / 緩和 $\tau_R$ / 粘度 $\eta$ | $D_R \sim N^{-1},\quad \tau_R \sim N^2,\quad \eta \sim N^1$ | モード緩和 $\tau_p = \tau_R / p^2$、$G(t) \sim t^{-1/2}$ | [06](./02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb) |
| **Zimm モデル（希薄溶液 HI）** | 拡散 $D_Z$ / 緩和 $\tau_Z$ | $D_Z \sim N^{-\nu},\quad \tau_Z \sim N^{3\nu}$ | 流体力学相互作用により内部溶媒を一緒に引きずる | [06](./02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb) |
| **レプテーション（絡み合い）** | 離脱時間 $\tau_d$ / 粘度 $\eta_0$ | 理論：$\tau_d, \eta_0 \sim N^3$（CLF/CR込の実験：$N^{3.4}$） | MSD 4領域：$t^{1/2} \to t^{1/4} \to t^{1/2} \to t^1$ | [07](./02_universal_many_chains_and_dynamics/07_entanglement_and_reptation_tube_model.ipynb), [20](./05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb) |
| **みみず鎖（WLC）** | 剛直〜柔軟クロスオーバー | $L \ll l_p: R \approx L$、$L \gg l_p: \langle R^2\rangle = 2 l_p L$ | クーン長 $b = 2 l_p$、高張力 $(1-z/L) \sim f^{-1/2}$ | [08](./03_microscopic_details/08_semiflexible_chain_wlc.ipynb) |
| **高分子結晶化** | ラメラ厚 $l^*$ / 結晶化度 $X(t)$ | $l^* \propto (T_m^0 - T)^{-1}$ / $X(t) = 1 - e^{-K t^n}$ | 2D Avrami 指数：$n=2$（同時核生成）, $n=3$（連続） | [12](./03_microscopic_details/12_polymer_crystallization.ipynb) |
| **スピノーダル分解** | ドメインサイズ $L(t)$ | $L(t) \sim t^{1/3}$（拡散支配 LSW 則） | 初期最大成長波数 $k_m = \sqrt{-f''(\phi_0)/(2\kappa)}$ | [16](./04_phase_separation_and_self_assembly/16_spinodal_decomposition_cahn_hilliard.ipynb) |
| **ブロック共重合体（強分離）** | ラメラ周期 $D^*$ | $D^* \sim b N^{2/3} \chi^{1/6}$ | 対称 ODT（平均場）：$(\chi N)_{\mathrm{ODT}} \approx 10.495$ | [17](./04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb) |
| **高分子ブラシ** | ブラシ厚み $H$ | $H \sim N (v \sigma)^{1/3}$（マッシュルーム：$H \sim N^{3/5}$） | 鎖長 $N^1$ に比例して強く伸長 | [19](./04_phase_separation_and_self_assembly/19_polymer_brushes_and_interfaces.ipynb) |
| **線形粘弾性（末端流動）** | 複素弾性率 $G', G''$ | $G'(\omega) \sim \omega^2,\quad G''(\omega) \sim \omega^1$ ($\omega \to 0$) | 絡み合いプラトー $G_N^0 \sim \rho k_B T / N_e$ | [20](./05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb) |
| **ゲル化・パーコレーション** | ゲル分率 $w_{\mathrm{gel}}$ / 有効鎖 $\nu_{\mathrm{eff}}$ | 平均場：$w_{\mathrm{gel}} \sim (p-p_c)^1,\ \nu_{\mathrm{eff}} \sim (p-p_c)^3$ | 臨界分布：平均場 $w_m \sim m^{-3/2}$、2D $n_s \sim s^{-187/91}$ | [22](./06_networks_gels_and_fracture/22_gelation_and_percolation.ipynb), [29](./07_mathematical_statistical_physics/29_cascade_theory_and_physical_gels.ipynb) |
| **ゲルの膨潤平衡** | 平衡膨潤比 $Q$ | $Q \sim \nu_0^{-3/5}$（良溶媒中性ゲル） | イオン性ゲルでは $\chi$ 変化で不連続体積相転移 | [24](./06_networks_gels_and_fracture/24_gel_swelling_flory_rehner.ipynb) |
| **ネットワーク破壊** | 破壊エネルギー $G_c$ / 弾性率 $G$ | $G_c \sim \nu^{1/2} N^{1/2} U_{\mathrm{bond}}$、$G \sim N^{-1}$ | Lake-Thomas 理論（剛性と靭性のトレードオフ $G_c \propto G^{-1/2}$） | [25](./06_networks_gels_and_fracture/25_network_deformation_and_fracture.ipynb) |
| **ループエントロピー** | 閉鎖確率 $P_{\mathrm{loop}}(l)$ | $P_{\mathrm{loop}}(l) \sim \mu^l l^{-c}$ | $c \le 1$ 転移なし / $1<c\le 2$ 二次 / $c>2$ 一次転移 | [27](./07_mathematical_statistical_physics/27_loop_entropy_and_helix_coil.ipynb) |

---

## 2. 章別の核となる数式・支配方程式クイックリファレンス

### 第1部：普遍性の幹（第1〜2章）
- **理想鎖の自由エネルギーとランジュバン弾性**（[01](./01_universal_single_chain/01_ideal_chain_and_entropic_elasticity.ipynb)）：
  $$F(R) = F_0 + \frac{3 k_B T}{2 N b^2} R^2, \qquad \frac{\langle z \rangle}{N b} = L\!\left(\frac{f b}{k_B T}\right) = \coth x - \frac{1}{x}$$
- **Flory の排除体積自由エネルギー**（[02](./01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb), [03](./01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb)）：
  $$\frac{F(R)}{k_B T} \simeq \frac{R^2}{N b^2} + v \frac{N^2}{R^d} + w \frac{N^3}{R^{2d}} \quad \Longrightarrow \quad \nu_F = \frac{3}{d+2}$$
- **RPA 構造因子 & 太田–大野（1982）浸透圧クロスオーバー式**（[04](./02_universal_many_chains_and_dynamics/04_solution_crossover_and_flory_screening.ipynb)）：
  $$\frac{1}{S_{\mathrm{RPA}}(q)} = \frac{1}{\phi N g_D(q^2 R_g^2)} + v, \qquad \frac{\Pi}{c k_B T} = 1 + \frac{1}{2} X \exp\!\left\{\frac{\epsilon}{4}\left[\frac{\mu}{X} + \frac{\mu^2}{X^2}\ln\mu + \left(1-\frac{\mu^2}{X^2}\right)\ln(X+\mu)\right]\right\}$$
- **Kremer-Grest ポテンシャル（WCA + FENE）**（[05](./02_universal_many_chains_and_dynamics/05_kremer_grest_bead_spring_md.ipynb)）：
  $$U_{\mathrm{FENE}}(r) = -\frac{1}{2} k R_0^2 \ln\!\left(1 - \frac{r^2}{R_0^2}\right) \quad (k=30\epsilon/\sigma^2,\ R_0=1.5\sigma)$$
- **Rouse モード緩和 & Doi-Edwards 残存管割合**（[06](./02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb), [07](./02_universal_many_chains_and_dynamics/07_entanglement_and_reptation_tube_model.ipynb)）：
  $$\tau_p = \frac{\tau_R}{p^2}, \qquad \psi(t) = \frac{8}{\pi^2}\sum_{p:\text{odd}} \frac{1}{p^2} e^{-p^2 t / \tau_d}$$

### 第2部：ミクロ方向へ潜る（第3章）
- **WLC（Kratky-Porod & Marko-Siggia）**（[08](./03_microscopic_details/08_semiflexible_chain_wlc.ipynb)）：
  $$\langle R^2 \rangle = 2 l_p L \left[1 - \frac{l_p}{L}(1 - e^{-L/l_p})\right], \qquad \frac{f l_p}{k_B T} = \frac{z}{L} + \frac{1}{4(1 - z/L)^2} - \frac{1}{4}$$
- **全原子古典力場 & 反復 Boltzmann 反転（IBI）**（[09](./03_microscopic_details/09_all_atom_md_principles.ipynb), [10](./03_microscopic_details/10_bottom_up_coarse_graining_ibi.ipynb)）：
  $$U_{\mathrm{AA}} = U_{\mathrm{bond}} + U_{\mathrm{angle}} + U_{\mathrm{dihedral}} + U_{\mathrm{LJ}} + U_{\mathrm{Coulomb}}, \qquad U_{k+1}(r) = U_k(r) + \alpha k_B T \ln\frac{g_k(r)}{g_{\mathrm{target}}(r)}$$
- **ガラス転移 VFT 則**（[11](./03_microscopic_details/11_glass_transition_and_cage_effect.ipynb)）& **結晶化 Hoffman-Lauritzen / Avrami**（[12](./03_microscopic_details/12_polymer_crystallization.ipynb)）：
  $$\tau_\alpha(T) = \tau_0 \exp\!\left(\frac{B}{T - T_0}\right), \qquad X(t) = 1 - \exp(-K t^n)$$
- **電解質 Manning 凝縮 & Zimm-Stockmayer 収縮因子**（[13](./03_microscopic_details/13_polyelectrolytes_and_topology.ipynb)）：
  $$\xi_M = \frac{l_B}{b} > 1 \implies \text{凝縮率 } 1 - \frac{1}{\xi_M}, \qquad g_{\mathrm{ring}} = \frac{1}{2},\quad g_{\mathrm{star}}(f) = \frac{3f-2}{f^2}$$
- **MLIP 局所エネルギー分解（Behler-Parrinello）**（[14](./03_microscopic_details/14_materials_informatics_and_mlip.ipynb)）：
  $$E = \sum_{i} E_i\bigl(\mathbf{G}_i(\{\mathbf{r}_{ij}\})\bigr), \qquad \mathbf{F}_i = -\nabla_{\mathbf{r}_i} E$$

### 第3部：マクロ・メソ現象へ広がる（第4〜6章）
- **Flory-Huggins 自由エネルギー & 臨界点**（[15](./04_phase_separation_and_self_assembly/15_flory_huggins_and_phase_diagram.ipynb)）：
  $$\frac{f(\phi)}{k_B T} = \frac{\phi}{N_A}\ln\phi + \frac{1-\phi}{N_B}\ln(1-\phi) + \chi\phi(1-\phi), \qquad \chi_c = \frac{1}{2}\left(\frac{1}{\sqrt{N_A}} + \frac{1}{\sqrt{N_B}}\right)^2$$
- **Cahn-Hilliard 方程式**（[16](./04_phase_separation_and_self_assembly/16_spinodal_decomposition_cahn_hilliard.ipynb)）& **SCFT 修正拡散方程式**（[17](./04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb)）：
  $$\frac{\partial \phi}{\partial t} = M \nabla^2\bigl(f'(\phi) - \kappa \nabla^2 \phi\bigr), \qquad \frac{\partial q}{\partial s} = \frac{b^2}{6}\nabla^2 q - w(\mathbf{r}) q$$
- **DPD ペア力と揺動散逸定理**（[18](./04_phase_separation_and_self_assembly/18_dissipative_particle_dynamics_dpd.ipynb)）& **MWC 高分子ブラシ**（[19](./04_phase_separation_and_self_assembly/19_polymer_brushes_and_interfaces.ipynb)）：
  $$\mathbf{F}_{ij} = \mathbf{F}_{ij}^C + \mathbf{F}_{ij}^D + \mathbf{F}_{ij}^R,\quad \sigma^2 = 2\gamma k_B T, \qquad \phi(z) = \frac{3\sigma N}{2 H}\left(1 - \frac{z^2}{H^2}\right)$$
- **線形粘弾性（WLF 則）**（[20](./05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb)）& **非線形構成則（Giesekus）**（[21](./05_rheology_and_viscoelasticity/21_nonlinear_rheology_constitutive_models.ipynb)）：
  $$\log_{10} a_T = \frac{-C_1(T - T_{\mathrm{ref}})}{C_2 + (T - T_{\mathrm{ref}})}, \qquad \boldsymbol{\tau} + \tau \overset{\nabla}{\boldsymbol{\tau}} + \frac{\alpha \tau}{\eta_0}\boldsymbol{\tau}\cdot\boldsymbol{\tau} = \eta_0 \dot{\boldsymbol{\gamma}}$$
- **ゴム弾性（アフィン / ファントム / 超弾性）**（[23](./06_networks_gels_and_fracture/23_rubber_elasticity_and_hyperelasticity.ipynb)）& **Flory-Rehner 膨潤平衡**（[24](./06_networks_gels_and_fracture/24_gel_swelling_flory_rehner.ipynb)）：
  $$G_{\mathrm{aff}} = \nu k_B T,\quad G_{\mathrm{ph}} = \frac{f-2}{f}\nu k_B T, \qquad \Pi_{\mathrm{mix}}(\phi) + \Pi_{\mathrm{el}}(\phi) + \Pi_{\mathrm{ion}}(\phi) = 0$$

### 補論・第7章：数理統計力学の深化
- **繰り込み群 $\beta$ 関数・実空間 RG**（[26](./07_mathematical_statistical_physics/26_renormalization_group_and_universality.ipynb)）：
  $$\beta(u) = \epsilon u - 8 u^2 \implies u^* = \frac{\epsilon}{8},\quad \nu = \frac{1}{2} + \frac{\epsilon}{16} + \frac{15}{512}\epsilon^2, \qquad \nu_b = \frac{\ln b}{\ln R_b'(K^*)}$$
- **Poland-Scheraga ループ方程式**（[27](./07_mathematical_statistical_physics/27_loop_entropy_and_helix_coil.ipynb)）：
  $$\frac{w z}{1 - w z}\,\sigma\,\mathrm{Li}_c(z) = 1, \qquad \mathrm{Li}_c(z) = \sum_{l=1}^{\infty}\frac{z^l}{l^c}$$
- **レプリカトリック（Deam-Edwards）**（[28](./07_mathematical_statistical_physics/28_replica_theory_and_quenched_networks.ipynb)）& **カスケード不動点・物理ゲル**（[29](./07_mathematical_statistical_physics/29_cascade_theory_and_physical_gels.ipynb)）：
  $$\langle \ln Z \rangle = \lim_{n\to 0}\frac{\langle Z^n\rangle - 1}{n}, \qquad u = (1 - p + pu)^{f-1},\quad \frac{p}{(1-p)^2} = f \lambda(T)\phi$$

### 発展・第8章：非平衡・動的網目・フロンティア基礎
- **Active Rouse モード定常分散**（[30](./08_frontiers_nonequilibrium_and_dynamic_networks/30_active_polymers_and_nonequilibrium.ipynb)）：
  $$\langle X_{p,\alpha}^2 \rangle = \langle X_{p,\alpha}^2 \rangle_{\mathrm{eq}} \left[ 1 + \frac{D_a/(\zeta k_B T)}{1 + \tau_a / \tau_p} \right]$$
- **過渡網目理論（TNT）＋ Bell–Evans 解離則 & Sticky Rouse 緩和**（[31](./08_frontiers_nonequilibrium_and_dynamic_networks/31_transient_network_and_sticky_rouse.ipynb)）：
  $$\partial_t \phi + \nabla\cdot(\mathbf{K}\mathbf{r}\phi) = \alpha\phi_{\mathrm{eq}} - \beta(\mathbf{r})\phi, \qquad \beta(f) = \beta_0 \exp\!\left(\frac{f\Delta x^\ddagger}{k_B T}\right), \qquad \tau_{\mathrm{SR}} = \tau_b N_s^2$$
- **Mori-Zwanzig 一般化ランジュバン方程式（GLE）と第 2 種 FDT**（[32](./08_frontiers_nonequilibrium_and_dynamic_networks/32_mori_zwanzig_and_gle_coarse_graining.ipynb)）：
  $$M \dot{\mathbf{V}} = \mathbf{F}^{\mathrm{PMF}} - \int_0^t K(t-s)\mathbf{V}(s)\,ds + \mathbf{F}^R(t), \qquad \langle F_\alpha^R(t) F_\beta^R(0)\rangle = k_B T K(|t|)\delta_{\alpha\beta}$$
- **電荷配列指標 SCD & SPE Onsager 輸率**（[33](./08_frontiers_nonequilibrium_and_dynamic_networks/33_sequence_heteropolymers_and_ion_transport.ipynb)）：
  $$\mathrm{SCD} = \frac{1}{N}\sum_{i>j} q_i q_j \sqrt{i-j}, \qquad H^{-1} = \frac{\sigma_{\mathrm{true}}}{\sigma_{\mathrm{NE}}}, \qquad t_+^{\mathrm{true}} = \frac{L_{++} - L_{+-}}{L_{++} + L_{--} - 2 L_{+-}}$$

---

## 3. シミュレーション手法の選定ガイド（早見表）

| 手法 | 計算の主役 | 得意な物理量・現象 | 主な制約・落とし穴 | 代表的な本格ソフト | 該当ノート |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **格子 / 連続 MC（Pivot / Metropolis）** | 確率的配位更新 | 平衡統計量、長鎖スケーリング、相転移、パーコレーション | 実時間ダイナミクスが直接出ない | 自作 C++/CUDA、Cassandra | [02](./01_universal_single_chain/02_excluded_volume_and_saw_mc.ipynb), [03](./01_universal_single_chain/03_blob_concept_and_coil_globule.ipynb), [22](./06_networks_gels_and_fracture/22_gelation_and_percolation.ipynb) |
| **全原子 MD（AA-MD）** | 原子座標・古典力場 | 化学種固有の密度・$T_g$・$\chi$・ガス透過・水素結合 | $\Delta t \sim 1\text{–}2\,\text{fs}$ の壁（$\mu\text{s}$ 以上は困難） | GROMACS, LAMMPS, AMBER, OpenMM, RadonPy | [09](./03_microscopic_details/09_all_atom_md_principles.ipynb), [11](./03_microscopic_details/11_glass_transition_and_cage_effect.ipynb) |
| **粗視化 MD（Kremer-Grest / IBI）** | ビーズ＋バネ＋有効力場 | 絡み合い溶融体、レオロジー、架橋網目、クレイズ破壊 | 状態点移転性、時間の加速補正が必要 | LAMMPS, HOOMD-blue, VOTCA, ESPResSo | [05](./02_universal_many_chains_and_dynamics/05_kremer_grest_bead_spring_md.ipynb), [10](./03_microscopic_details/10_bottom_up_coarse_graining_ibi.ipynb) |
| **ブラウン動力学（BD）** | 過減衰ランジュバン方程式 | Rouse / Zimm 緩和、希薄溶液の伸長・流体力学 | HI（RPY テンソル）は $O(N^2\text{–}N^3)$ コスト | HOOMD-blue, ESPResSo | [06](./02_universal_many_chains_and_dynamics/06_rouse_and_zimm_dynamics.ipynb) |
| **散逸粒子動力学（DPD）** | ソフト粒子＋運動量保存熱浴 | 流体力学を保った相分離・ミセル・ベシクル・せん断配向 | ソフト斥力ゆえにそのままでは鎖がすり抜ける | LAMMPS, HOOMD-blue, DL_MESO | [18](./04_phase_separation_and_self_assembly/18_dissipative_particle_dynamics_dpd.ipynb) |
| **場理論（SCFT / Phase-Field）** | 密度場 $\phi(\mathbf{r})$・外場 $w(\mathbf{r})$ | ブロック共重合体相図、スピノーダル分解、球晶成長 | 平均場近似（ODT 近傍の揺らぎには CL-FTS が必要） | OCTA/SUSHI, PSCF, PolyFTS, MOOSE | [16](./04_phase_separation_and_self_assembly/16_spinodal_decomposition_cahn_hilliard.ipynb), [17](./04_phase_separation_and_self_assembly/17_block_copolymer_scft.ipynb) |
| **連続体構成則 / バネ網目 FEM** | 応力テンソル・節点変位 | 成形流動、大変形超弾性、膨潤座屈、亀裂進展・破壊 | 分子構造パラメータは下位スケールか実験から入力 | OpenFOAM, Abaqus, ANSYS, FEniCS, PASTA | [20](./05_rheology_and_viscoelasticity/20_linear_viscoelasticity.ipynb), [21](./05_rheology_and_viscoelasticity/21_nonlinear_rheology_constitutive_models.ipynb), [23](./06_networks_gels_and_fracture/23_rubber_elasticity_and_hyperelasticity.ipynb), [25](./06_networks_gels_and_fracture/25_network_deformation_and_fracture.ipynb) |
| **MI / 機械学習ポテンシャル（MLIP）** | 記述子・等変 GNN | 高速物性スクリーニング、結合切断・重合反応を含む DFT 精度 MD | 学習データ外（外挿領域）での破綻リスク | MACE, NequIP, DeePMD-kit, PolyInfo, RDKit | [14](./03_microscopic_details/14_materials_informatics_and_mlip.ipynb) |

---

## 4. 重要無次元数・特徴スケール早見表

| 記号 | 名称 | 定義・目安 | 物理的境界の意味 |
| :--- | :--- | :--- | :--- |
| $z$ | Fixman 排除体積パラメータ（二定数理論） | $(3/2\pi b^2)^{3/2} v N^{1/2} \simeq (v/b^3) N^{1/2}$ | $|z| \ll 1$ 理想鎖（$\Theta$領域）、$z \gg 1$ 良溶媒 SAW（熱ブロブ数 $N/g_T \simeq z^2$） |
| $\chi N$ | 分離強度パラメータ | Flory-Huggins 相互作用 $\times$ 重合度 | ブレンド：$\chi N = 2$ で相分離、ジブロック：$\chi N \approx 10.5$ で ODT |
| $c / c^*$ | 重なり比 | 濃度 / 単鎖内部濃度 | $c < c^*$ 希薄、$c > c^*$ 準希薄（ブロブ網目形成） |
| $Z = N / N_e$ | 絡み合い数 | 重合度 / 絡み合い間重合度 | $Z \lesssim 1$ Rouse 領域、$Z \gg 1$ レプテーション・ゴム状平坦部 |
| $\mathrm{Wi} = \dot{\gamma}\tau$ | ワイセンベルグ数 | 変形速度 $\times$ 最長緩和時間 | $\mathrm{Wi} \ll 1$ 線形粘弾性、$\mathrm{Wi} \gtrsim 1$ 非線形（せん断減粘・$N_1$・伸長増粘） |
| $L / l_p$ | 鎖の柔軟度比 | 全長 / 持続長（$b = 2 l_p$） | $L \ll l_p$ 剛体棒、$L \gg l_p$ 曲がりやすいガウス鎖（普遍性領域） |
| $\xi_M = l_B / b$ | Manning パラメータ | Bjerrum 長 / 電荷間隔 | $\xi_M > 1$ で対イオン凝縮が発生 |
| $\mu = M_n / M_w$ | 多分散度指標 | 数平均 / 重量平均分子量（$\mathrm{PDI}^{-1}$） | $\mu = 1$ 単分散、$\mu = 1/2$ 指数分布（重縮合・大カノニカル） |
| $\tau_a / \tau_R$ | アクティブ持続時間比 | 駆動力相関時間 / Rouse 時間 | $\tau_a \ll \tau_R$ ほぼ有効温度、$\tau_a \sim \tau_R$ 強い非平衡膨潤・超拡散 |
| $H^{-1},\ t_+^{\mathrm{true}}$ | 逆 Haven 比・真の輸率 | $\sigma_{\mathrm{true}}/\sigma_{\mathrm{NE}}$, $(L_{++}-L_{+-})/\sigma_{\mathrm{true}}$ | イオン対で $H^{-1} < 1$、負帯電 3 量体優位で $t_+^{\mathrm{true}} < 0$ |
