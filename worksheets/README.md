# 手書き理論ワークシート集（全8章・A4×2ページ）

高分子物理学の主要な数式・スケーリング則を、**紙とペン（またはタブレットの書き込み）で自分の手を動かして導出し、頭に入れるため**の演習ワークシート集です。

各章とも **A4 2ページ完結**（導出問題 4 題＋意味チェック＋章末の核公式カード）と、途中計算を省略しない **ステップ別解答・導出解説（Markdown）** をセットにしています。

---

## 全8章ワークシート一覧

| 章 | テーマ | ワークシート PDF（A4×2p） | 解答・導出解説（MD） | 扱う 4 つの核導出 | 対応ノートブック |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **第1章** | 単一鎖の普遍性とスケーリング | [01_universal_single_chain.pdf](./01_universal_single_chain.pdf) | [解答解説](./answers/01_universal_single_chain_ans.md) | 理想鎖 $\langle\mathbf{R}^2\rangle=Nb^2$ ／ エントロピーバネ ／ Flory $\nu=\frac{3}{d+2}$・二定数 $z$ ／ 張力ブロブ $R\sim f^{2/3}$ | `01`–`03` |
| **第2章** | 多鎖の重なり・遮蔽・絡み合い | [02_universal_many_chains_and_dynamics.pdf](./02_universal_many_chains_and_dynamics.pdf) | [解答解説](./answers/02_universal_many_chains_and_dynamics_ans.md) | 重なり濃度 $\phi^*$・相関長 $\xi$・$\Pi\sim\phi^{9/4}$ ／ Rouse・Zimm 緩和 ／ レプテーション $\tau_d\sim N^3$ ／ 絡み合い 4 MSD 領域 | `04`–`07` |
| **第3章** | ミクロ詳細と化学的個性 | [03_microscopic_details.pdf](./03_microscopic_details.pdf) | [解答解説](./answers/03_microscopic_details_ans.md) | WLC Kratky-Porod 式・$b=2l_p$ ／ PMF と IBI 更新則 ／ 臨界ラメラ厚 $l^*$・Avrami 式 ／ Debye 長・Manning 凝縮 $\xi_M \geq 1$ | `08`–`14` |
| **第4章** | 相分離・自己組織化・界面 | [04_phase_separation_and_self_assembly.pdf](./04_phase_separation_and_self_assembly.pdf) | [解答解説](./answers/04_phase_separation_and_self_assembly_ans.md) | Flory-Huggins 臨界点 $(\phi_c,\chi_c)$ ／ 希薄展開 $v=b^3(1-2\chi)$ ／ Cahn-Hilliard 最大成長波数 $k_m$ ／ ラメラ周期 $D^*$・ブラシ厚 $H$ | `15`–`19` |
| **第5章** | レオロジーと粘弾性 | [05_rheology_and_viscoelasticity.pdf](./05_rheology_and_viscoelasticity.pdf) | [解答解説](./answers/05_rheology_and_viscoelasticity_ans.md) | 単一 Maxwell の $G',G''$・終端則 ／ Rouse 中間べき乗則 $G(t)\sim t^{-1/2}$ ／ WLF–VFT 等価性 ／ UCM の $N_1$ と伸長粘度発散 | `20`–`21` |
| **第6章** | 架橋網目・ゲル・破壊 | [06_networks_gels_and_fracture.pdf](./06_networks_gels_and_fracture.pdf) | [解答解説](./answers/06_networks_gels_and_fracture_ans.md) | Flory-Stockmayer $p_c=1/(f-1)$ ／ Neo-Hookean 応力・ファントム $(f-2)/f$ ／ Flory-Rehner $Q\sim\tilde{\nu}_0^{-3/5}$ ／ Lake-Thomas $G_c\sim G^{-1/2}$ | `22`–`25` |
| **第7章** | 数理統計物理と臨界現象 | [07_mathematical_statistical_physics.pdf](./07_mathematical_statistical_physics.pdf) | [解答解説](./answers/07_mathematical_statistical_physics_ans.md) | くりこみ群 1-loop $\epsilon$ 展開・実空間 RG ／ Poland-Scheraga $\mathrm{Li}_c$ 転移次数 ／ レプリカ法・Jensen 不等式 ／ カスケード母関数・$\beta=1$ | `26`–`29` |
| **第8章** | 非平衡・動的網目・現代フロンティア | [08_frontiers_nonequilibrium_and_dynamic_networks.pdf](./08_frontiers_nonequilibrium_and_dynamic_networks.pdf) | [解答解説](./answers/08_frontiers_nonequilibrium_and_dynamic_networks_ans.md) | Active Rouse（AOUP）定常分散と $T_{\text{eff}}(p)$ ／ TNT 線形極限・Sticky Rouse ／ Mori-Zwanzig Volterra・Green-Kubo ／ 配列 $\mathrm{SCD}$・Onsager 負輸率 | `30`–`33` |

---

## 全章共通の「記号の約束」

全8章のワークシートおよび解答解説では、等号・近似記号を次の意味で統一して使い分けています（各 PDF の書き込みスペースを広く確保するため、記号の定義はここにまとめています）。

- **$=$**：無次元係数まで含めて厳密な等式（例：$\langle \mathbf{R}^2 \rangle = N b^2$、$b = 2 l_p$）
- **$\approx$**：高次項を落としたテイラー展開などの近似等式（例：$\ln(1-\phi) \approx -\phi - \frac{1}{2}\phi^2$）
- **$\simeq$**：$O(1)$ の無次元数値係数を省いた物理的等式（次元と物理パラメータは残す。例：$\tau_d \simeq L_{\text{tube}}^2 / D_{\text{tube}}$）
- **$\sim$**：着目変数へのべき乗スケーリングのみを表す（例：$\tau_d \sim N^3$、$G_c \sim G^{-1/2}$）

---

## おすすめの使い方

1. **印刷またはタブレットへ取り込み**：PDF を A4 で両面印刷するか、GoodNotes / Notability 等のノートアプリに読み込む。
2. **解答を見ずに手を動かす**：まずは 1 ページ目の「出発点の確認」から順に、ドット方眼に式変形を書き下し、黄色枠の「意味チェック」を自分の言葉で 1 行にまとめる。
3. **Markdown 解答解説で照合**：途中式だけでなく、物理的意味や限界（例：Flory-Rehner の $N_c^{3/5}$ と $c^*$ 定理の $N_c^{4/5}$ の違い）を確認する。
4. **章末の「核公式カード」で仕上げ**：2 ページ目下部の表を何も見ずに埋められたら、その章の理論骨格は定着完了。対応ノートブックのシミュレーション実行と往復すると理解がさらに深まります。

---

- リポジトリトップへ戻る：[README.md](../README.md)
- 全章横断クイックリファレンス：[CHEATSHEET.md](../CHEATSHEET.md)
