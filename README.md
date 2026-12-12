# Lagrangian torus fibrations on general-type surfaces
2026-11-23 / v3.45 — [研究方針](00_research_plan.md) · [研究ノート](research/notes.md) · [Cloud Codexの再開手順](research/cloud-codex.md) · [research-hub](https://github.com/uedakazushi/research-hub)

**各固定次数 \(d\ge5\) の一般位置全平面退化について、actual負Kähler–Einstein形式の大域Lagrangian torus fibrationが、径の尺度のGH極限を実現する定理の証明を主稿に置いている。** 同じ写像 \(f_t=p_T\pi_t\) の全曲面ambient距離に関する一様distortionと、特異fiberを含む全fiber合併の収縮を扱う。主定理の証明鎖を対象を区切って複数担当で内部点検している。形式証明、全主稿・全外部入力の包括的再監査、外部査読、新規性の網羅的確認は未実施である。**このリポジトリは複素次元2専用**。三次元の研究は [threefold-lagrangian-torus-fibration](https://github.com/uedakazushi/threefold-lagrangian-torus-fibration) を正本とする。

**高次元研究との分担（2026-12-12）：** 任意次元のactual KE–Lagrangian fibrationと同じ合成射影によるGH・確率測度極限の同時実現は [kaehler-einstein-degeneration の現行研究方針](https://github.com/uedakazushi/kaehler-einstein-degeneration/blob/main/00_research_plan.md) を正本とし、最優先の新規研究とする。GH単独は中間目標であり、Lagrangian構成は並行して進める。 本repoは複素次元2の証明・公表準備を正本として維持し、actual Moser・共通作用・core・同じ射影の距離評価を高次元研究へ供給する。高次元の新規証明を重複管理せず、依存する訂正は担当repoへ反映する。

**公表計画：** 数学的価値の最大化を基準に、曲面P0・Part IVの最小局所解析・Part Iの距離と実球体積漸近を優先する。[研究方針](00_research_plan.md)に実行順序・達成基準・担当を記した。中心定理の構成、入力の範囲、先行研究との差を確定し、五次・六次の同じ射影のatlas/GH/測度を中心成果へ統合する。任意の先指定germs・一般weightsや条件付き拡張は独立した完成基準で扱う。

**現行の到達点（改訂57・公表準備）。** 各固定次数d≥5のactual負KE–Lagrangian射影による全域GH実現と、同じ射影へ運ぶ確率KE体積の極限に証明がある。五次のcompatibleな有限データに加え、六次では等重みw_i,j=2/5とsource配分(1,1,1,1;2)を用い、初期source葉を選んだ同じπ_tに全域作用atlas・GH実現・確率体積極限を持たせる（`ke:sextic-simultaneous-realization`）。六つの標準Petersen系のいずれも選べる。f_tの押出しは成分頂点、π_tの押出しはcore頂点の等重み原子測度へ弱収束する。全cubical距離と有限な測度の台、確率体積と未正規化のrescaled体積を区別する。任意先指定の大きいsource近傍、任意の異なるweights・focus不変量、atlasのparameter極限や極限計量のHessian性は結論しない。指定証明の独立内部点検と、全主稿再監査・外部査読・形式証明・包括的新規性確認を区別する。

**六次の有限条件から同時実現へ（改訂44）。** `ke:petersen-actual-neck-periods` はactual finite-t primitiveとwindingから、標準zero-external targetsのsource配分(1,1,1,1;2)、external切片ρ_i,k=ρ_j,k、内部切片ρ_i,j=ρ_j,iを導く。Row sum 4πからρ_i,j=4π/5、w_i,j=2/5が一意に定まる。`ke:petersen-two-end-cuts` の内部累積位置条件を、`ke:petersen-balanced-separator` と `ke:petersen-thin-source-block` の中間面積指定・Diniによる薄いblock・中央parameter-freezeで満たす。Full source annuliをその後で固定し、`ke:petersen-full-moment` が全moment targetsと両anchorの全open germsを実現する。`ke:sextic-simultaneous-realization` は同じdomain・primitive・moment・cutsと固定marked Tを使い、三面共通の平行移動付き整数アフィン接続からatlasを、相対値比較から同じπ_tのGHと確率体積極限を得る。各証明と接続は作成担当以外の読み手も対象を区切って点検した。任意に先固定した大きい内部source blockの位置障害は残り、その場合に同じ存在を主張しない。

研究資料v3.45・依存表v3.34、主稿改訂57。Part IV v1.15の `simplex:prop:boundary-floor-sharpness` を短く引用し、固定depth coordinates・比較模型k_Lに関する局所仮定クラスでのO(1/m)の最適性を明記した。Actual compact射影的族の誤差下界やfacet shift補正後の最適性は主張しない。Zhangの固定normalized compactと全phase、Ruanの固定縮小polytope上の定量的なtorus平均比較を一次本文で確認し、指定canonical simplexへの全深度比一様な小誤差を局所解析の比較点とした。FBPの明示GH近似・補助Kähler計量とactual射影の比較、cubical/flat simplicial計量の非homothety、既存のsource・輸送・core・atlasの指定点検を保持する。現行組版と実表示の実施範囲は検証JSONに記す。

同じ確率KE体積から独立に選んだ有限標本の距離行列は，異なるラベル間距離が2のd点等重み空間の標本行列へ分布収束する（`ke:random-ke-distance-matrix`）。二点距離は(1/d)δ_0+(1−1/d)δ_2で，平均は2(d−1)/d。これは既存GH・測度収束からの系で，追加解析入力を要しない。全cubical空間のGH極限と標本距離が観測する測度台を区別する。

既存のGH distortion \(\epsilon_t\) と同じ射影の確率体積輸送 \(W_1((f_t)_*\nu_t,\nu_0)\) だけから、独立なk点の正規化距離行列の分布について \(W_1^{(\infty)}(\mathcal L_{t,k},\mathcal L_{0,k})\le\epsilon_t+kW_1((f_t)_*\nu_t,\nu_0)\) を証明した（`ke:random-ke-distance-transport`）。固定compactの予算では右辺を \(\epsilon_t+k[\eta_K+D_d(\delta_K+e_K)]\) と評価でき、二点距離が{0,2}の\(\rho\)-近傍外に出る確率も同じ輸送費用を\(\rho\)で割って抑えられる。k重結合の費用は\(\ell^\infty\)行列normで測り、固定されたkと族を対象とする。Moving tensorの追加入力も有効t速度も与えない。

`ke:source-uniform-deep-volume-tail` により、固定source tubeの深部体積V_t(S)は全ての小さいtに一様にC/S以下。さらに固定0<θ<1/4のS0≤S≤θLではcθ/S≤V_t(S)≤Cθ/Sと最良次数であり、S≥L/2+A_bではc_b L^{-2}exp(−(2S−L))≤V_t(S)≤C_b L^{-2}exp(−(2S−L))と中央指数領域まで二側比較する。既存capped体積上下界のみを積分し、新しいmoving tensor仮定は不要。全neck・全曲面の体積裾、距離径や有効GH速度を導くものではない。

**Capped前因子はactual KE体積についても鋭い。** Part IV v1.16 の `coarse:prop:capped-prefactor-sharp` が同じbarrierの指数2の最大性を証明し、曲面主稿 `ke:source-capped-actual-prefactor-sharp` はさらに `ke:source-central-density` を用いて、実際のω_t²≥cΩ_t,d^(β)がt一様に全X_tで成立する必要十分条件はβ≤2と証明する。β>2では固定単純sourceの中央点p_tでω_t²/Ω^(β)≈L_t^(2−β)→0。これは既定のα_iとcanonical densityを固定したときの結論であり、別の障壁構成やGH速度の普遍的限界ではない。

**Source深度の臨界moment。** `ke:source-depth-critical-moments` は固定source tubeの二側質量裾から、m=min(s_x,s_y)≥S0の領域上の実際のKE体積moment ∫m^γ dV が、0<γ<1では定数次数、γ=1ではlog L_t、γ>1ではL_t^(γ−1)であることを証明する。層別積分 M_γ=S0^γ V(S0)+γ∫S^(γ−1)V(S)dS と、通常armのV≈1/S、中央側のV≈L_t^(−2)e^(−(2S−L_t))を組み合わせる。これはmoving sourceの重み付き体積の臨界指数1を与えるが、全曲面のmomentや有効なGH速度への外挿はしない。

**補間後の平行Liouville linkを定量化。** `ke:post-interpolation-parallel-link` で、固定stageのactual link上のnormal cut q_a=δ=4π/N_jとcorrected moment M_a=q_a−ρ_aについて、Liouville time sでq_a(s)=ρ_a+e^s(δ−ρ_a)を正確に確認。Corner roundingの変化域ではq_a,q_c∈[δ,δ+ε]（ε<δ/20）で、|s|≤δ/(128ρ_+)ならmoment変位はδ/64以下。既に確保したflowと葉族補間の共通開collar内で、負時間の平行link S^−は補間後のwhole fibersに飽和し、core coneとの同じ全葉が一致する。これは新しいuniform in tのLiouville時間幅・trajectory長さや強いMoser保存条件を仮定せず、全域fibrationのwhole-fiber trimが補間後の葉分割に対して正しく行えることを明示した補題である。

**平行linkの距離費用（改訂57）。** `ke:parallel-liouville-metric-cost` は正residue `Ψ∼H`、`|λ_ad|_g+|dΨ|_g≤CΨ` と固定stage後のgraph収束から、全linkについて `|s|≤θ/N_j` のLiouville流が深い固定component shell内に存在し、actual長さが `≤C N_j |s|≤Cθ` となることを証明する。補間後の全葉一致に必要な負時間はさらに小さく選べるので、parallel linkの変更費用はstage一様な `O(1)`、`R_t^{-1}` 正規化後 `O(R_t^{-1})`。既存 `ke:eq:global-connector-budget` の `O(1+log(N_j+1))` に吸収され、K2のsource bufferやcore全Weinstein dynamicsを再証明するものではない。Cusp radial模型では時間 `θ/N_j→0` でも移動長は正の定数に近づけるため、`o(1)` の正規化前費用や一様な正時間幅は主張しない。証明の正本は `papers/sections/paper/ke_actual_core_gluing.tex`、利用先は `ke_global_ambient_upper.tex`。今回の点検はこの固定shell ODE・長さ評価・既存依存の接続に限定し、全原稿組版と全解析の包括監査は未実施。

**K2 source buffer と全域 gauge 安定性（改訂57）。** `ke:source-shell-first-exit-buffer` は、固定残余 `P⊂int P^sharp⊂int P+` の正規化 source-inclusive shell に対し、中間 normal cut `r^(3/2)` を選び、actual first-exit 費用 `δ_P≥A_P^{-1} min{d_h(P,∂P^sharp),log(4/3)}>0` を証明する。定数は固定 residual compact に依存するが、十分大きい固定 normal cut `n` と、その後の十分小さい `t` に依存しない。入力は既存 `ke:source-arm-uniform-tensor`、`ke:fixed-base-neck-moser` の固定patch比較と `ke:eq:source-global-positive-u` であり、これらの全証明を今回再監査したものではない。`ke:fixed-stage-source-neck` の正逆 Moser buffer がこの first-exit から直接従う。別の新補題 `ke:clipped-depth-gauge-stability` は、固定 Hermitian gauges の global depths の差が `B` 以下のとき、同じ `m,K,S` に対し両 clipped maps が共通 unit square に入り、`sup d_square(Θ,Θ~)≤√2 B/(mS)` と示す。従って全曲線の no-shortcut 下界は別 gauge へ端点の加法誤差 `2√2 B/(mS)` のみで移る。全域 co-Gram の正本は既存 `ke:global-clipped-cogram-lower` と `ke:global-depth-lipschitz` のままであり、新規な族一様 tensor 比較や有効 `t` 収束率は結論しない。両補題の証明は主稿の `ke_neck_corner_exhaustion.tex` と `ke_global_ambient_lower.tex` に保存。今回は有限shellのfirst-exitと固定gaugeの有限組合せ・距離計算を点検したが、全K2/全GH定理の独立再証明・形式検証・LuaLaTeX全稿組版は実施していない。

**Source/Core同時bufferの有限段階選択。** `ke:joint-source-component-buffer` はsource側の正逆Moser buffer δ_P・短円C_P/n_jと、component側のC¹生成場上界 σ_j=C_*/b_j+C_j/N_j・Liouville非捕捉性ZΨ≥(c−Cσ_j)H²を、b_j→n_j→ι_j→N_j→tの順に両立させる。`ke:eq:adapted-positive-period-exact` はcompacted exact Moser後のλad−λw=d(F−Q∘φ⁻¹+Q_core)を同一の大域一価関数で示し、全meridian/corner periodsを保つ。SourceのC⁰変位をcoreのC¹評価へ誤用せず、K2の既存全orbit・flow buffersを入力とする。Stage全体の一様時間幅・有効GH速度は導かない。

## 三つの研究を通した編集

[multiscale-kaehler-einstein](https://github.com/uedakazushi/multiscale-kaehler-einstein) の固定補空間幾何（Part I–III）、[kaehler-einstein-degeneration](https://github.com/uedakazushi/kaehler-einstein-degeneration) の退化族解析（Part IV–V）、本repoのactual KE–Lagrangian実現を共同で監査・編集する。証明は担当repoを正本とし、原稿を複製・一括統合しない。詳しい定理・仮定・尺度の接続は [依存表](research/ke-dependencies.md)、シリーズ総説はmultiscale側、短い到達点と再開先は [research-hub](https://github.com/uedakazushi/research-hub) に置く。固定補空間の空間的極限と退化族の一様性、直接scalar/portal経路と未検証のCP/PBE/TC、複素periodと第二作用を区別する。

固定成分側のPart I v1.9では、全射な錐写像と一様閉球評価から、移動基点の全ての部分列極限を、有限位置の錐または面に沿うEuclidean因子とincidenceを保つlink coneの積に分類する。正の面座標のstarを使い、最小weighted座標が半径の2倍を超える条件でambient閉球の厳密な積表示を得る。Linkから復元するのはspherical length metricの等長型であり、cell labels・深さの重み・genuine geodesic-ray boundaryまでの復元は主張しない。曲面側担当がlinkの指定証明を独立に点検し、moving分類は担当・主担当の共同点検結果を同期した。

Part IのLDP、ordinary volume-IRFAによる任意深部translationとstripの全変動収束、metric-IRFAを加えたballの全変動収束とpointed measured GH収束、直接StokesによるChern–Weil・面質量も保持する。全faceの体積漸近から一様subcritical momentsを導くため、Abel–Mellin recursionのweighted error条件とexact tail/joint/Laplaceのexponential volume条件を追加しない。適用範囲・確認版と担当ごとの点検範囲は[依存表](research/ke-dependencies.md)に集約する。固定空間の結果から退化族の一様性や任意の中間尺度は得られず、P0の新しい解析入力に加えない。本repoの主稿は改訂47。

Part Iの仮定依存表では、LDPの確率正規化と、face translation・交点数公式の非正規化体積を分ける。Abel極限が存在しても臨界点をmeromorphicに越えない $1/t$ の誤差例を示し、有理型延長には残余変数で積分可能なjoint polyhomogeneityを別途要求する。Part II v2.1の配置復元はfactor/cusp labelsとKähler orientationを保持する。向きだけを忘れるgeneric結果は全curve factorsを使い、全体複素共役までの復元である。これらを本稿の第二作用periodや同じ射影でのatlas・GH同時実現と同一視しない。

Part I v1.9の `prop:compact-product-logarithmic-germ` は、尖点付き有限面積双曲曲線Sと閉コンパクト連結Riemann因子Yの積の実距離Laplace変換を、Re s<3の切断半平面上でW/(1−s)−H(s)Log(1−s)+G(s)と表示する。Hはentire、GはRe s<3で正則であり、`cor:compact-radial-recovery` はWとmonodromyからYの正規化基点距離分布を復元する。正次元のコンパクト負KE因子ではH(1)>0で、有理型延長はできない。通常volume-IRFA一般からの解析接続や等長型の回収は主張しない。Part IV v1.12の固定end最小入力とnormal winding、曲面改訂43の同じ射影の確率体積極限と合わせて総説v1.13へ統合した。曲面P0の新しい退化族仮定にはしない。証明・確認範囲・保存版は依存表を参照する。

## 全域実現定理の内容

\(\operatorname{Ric}(\omega_t)=-\omega_t\)、\(R_t=\log(-\log|t|^2)\) とし、actual \(\omega_t\)-Lagrangianな大域fibration \(\pi_t:X_t\to B_d(T)\) を、標識付き基底収縮 \(p_T:B_d(T)\to\mathcal C_d\) と合成して
\[
\sup_{x,y\in X_t}\left|R_t^{-1}d_{g_t}(x,y)-d_\square(p_T\pi_t(x),p_T\pi_t(y))\right|\longrightarrow0
\]
を証明した。対象族は平面が一般位置、\(F_d\) が全三重点で非零かつ各二重線で相異なる単純零点を持ち、小さい非零parameterで滑らかという既存の一般性条件を満たす。全曲面のambient距離を用い、source・branch・coreの全特異fibersを含む。\(d\ge6\) では \(p_T\) が潰す内部木上の複数のfibersの合併全体も収縮する。主張は `ke:global-realization`、統合証明は [ke_global_metric_realization.tex](papers/sections/paper/ke_global_metric_realization.tex) の `ke:global-metric-realization`、定数と選択の範囲は [研究方針](00_research_plan.md) を参照。

証明は十分遅い対角選択と一つの許容された標識付き木系を用いる。最適収束速度、任意に先指定した木系への適合、次数一様性、全次数のmatroidal atlas、special Lagrangian性は結論に含めない。関連KE研究のCP/PBE/TCを証明したとはせず、本稿ではscalar Schwarz障壁による下界とportal接続による上界で代替する。必要な外部入力の所在と仮定は [依存関係表](research/ke-dependencies.md) にまとめる。従来の大域構成・作用適合atlas・整数接着の有効な成果も保持する。

### 固定成分と中間尺度の接続

主稿 `topo:component-cone-germ` は、固定成分の漸近錐 $C_{2,d-1}$ と $\mathcal C_d$ の成分頂点のmetric tangent coneを、半径 $r<1/2$ の閉球の厳密等長で同定する。`ke:intermediate-component-cone` は、同じ大域全射の歪みを $\epsilon_t$ として $1\ll a_t\ll R_t$、$R_t\epsilon_t=o(a_t)$ なら、actual曲面の距離 $a_t^{-1}d_{g_t}$ も成分頂点上の基点からこの錐へpointed GH収束することを示す。尺度は $a_t=R_t\sqrt{\epsilon_t+R_t^{-1}}$ と選べる。基点のtarget値のずれ $\eta_t$ も含めて $R_t(\epsilon_t+\eta_t)=o(a_t)$ とすれば、同じP0の一成分のcore・変更collarの全領域内の任意基点へ拡張できる。新証明は独立内部点検済みで、任意の尺度や極限交換、tensor収束は主張しない。K2の全交わりとK3の相対core接着の指定証明鎖も独立点検し、対象範囲で訂正を要するギャップは見つからなかった。

### Normal momentを保つ相対変更と五次の同時実現

`ke:moment-relative-replacement` と `ke:relative-replacement-gh` は、同じ保持cornerの全葉、sourceのcompact nodal neighborhoods、同じcanonical normal moment・anchor cuts、同じcomponent core領域を保つ相対変更に対し、基底値の差を
\[
\sup_x d_\square(f_{j,t}(x),\widehat f_{j,t}(x))
\le C\eta_{j,t},\qquad \eta_{j,t}=C(1+\log(N_j+1))/R_t
\]
で抑える。変更後のmarked Reeb productとcore coneの実際の商データ、全overlapのwhole-fiber一致は入力である。閉商を先に構成し、同じcorner inset・neck profile・小さいcore panelsでparameter化する。Reduced方向の変更をC1まで小さくする必要はなく、任意の指定変更を実現する定理ではない。これらの条件下ではGHの距離比較を引き継げる。五次では `ng8:quintic-full-moment` が初期source葉を選ぶことで所定targetの全moment実現と全open overlapsを与え、`ke:quintic-simultaneous-realization` がこの相対変更の条件を検証して同じ射影のatlas/GHを構成する。六次では `ke:petersen-full-moment` と `ke:sextic-simultaneous-realization` が等重み・初期source葉選択の下で同じ条件を満たす。先指定された追加保持集合への適用はstrict cutsを改めて確認する。

`ng8:fixed-fiber-relative-dh` は、各固定tのfree compact bandで、作用不変primitiveとaffineな境界作用からStokesによりtotal reduced areaのaffine性を得る。Reference constantsのt依存を許し、actual KE形式のt=0へのsmooth extensionを仮定しない。一方、重み(1,−1)の標準模型を \(I_1+I_2\le c\)、\(\mu=I_1-I_2\) で切ると、周期2π規約で \(\operatorname{Area}(P_\mu)=\pi(c-|\mu|)\) となる（`ng8:source-dh-wall`）。Source横断の全intervalへfree-bandのaffine性を流用できないことを示す局所模型であり、actual P0全体の面積公式ではない。相対Moserには端germsとmarked identificationsに加え、保持集合の補集合ごとの正の有限配分が必要である。補集合が分かれる場合、総量と個別marginだけでは足りない。


`ng8:componentwise-critical-area` は可動成分ごとの質量保存を正の有限配分行列と同値にし、`ng8:strict-area-cuts` がstrict Hall cutで判定する。`ng8:p0-small-area-flexibility` は、固定stage・固定tの小さいmoment intervalで、sourceのfull compact pinched torusを含む飽和annuliを保持した微小面積変更を実現する。`ke:actual-anchor-fan-criterion` と `ke:anchor-stokes-budget` は同じactual coreのanchor periodsからchartを構成する十分条件を与える。詳しい有限条件・規格化・障害と証明の所在は研究ノート「相対critical-areaの有限条件とactual source」「Actual coreの有限anchor period条件」を参照する。

`ke:raw-moment-error-insufficient` では、固定stageで \(\mu_t=-L_t^{-\alpha}\)、\(\nu_t=-L_t^{-\beta}\)、\(0<\alpha<\beta<1\) と取ると、\(|\mu_t-\nu_t|\to0\) でもlongitude差は \(\beta-\alpha\) へ向かう。近似matchingを用いる場合はnormal momentの絶対誤差でなく、profileを通した基底値差を制御する。

### 全移動基点の中間尺度

同じ全域写像の歪みを $\epsilon_t$ とし、$a_t\to\infty$、$a_t/R_t\to0$、$R_t\epsilon_t/a_t\to0$ とする。この尺度では、actual曲面の全移動基点の部分列極限は、有限基点を持つ $C_{2,d-1}$、$\mathbb R\times\mathcal Y_{d-2}$（$\mathcal Y_m$ は $m$ 本の半直線の貼合せ）、全角 $3\pi/2$ の錐、平面の四型に尽くされ、各型を実現できる。`ke:intermediate-moving-classification` の証明を主稿に置き、有限targetの局所幾何と全射による閉球比較を独立内部点検した。誤差条件を除いた任意の中間尺度やtensor収束は未証明である。

Sourceを含む固定end/shellの入力を `ke:source-inclusive-fixed-shell` として明示し、下界のco-Gram補題を固定parameterの有限評価へ修正した。詳細な仮定・一次資料・点検範囲は [研究ノート](research/notes.md) と [依存表](research/ke-dependencies.md) を参照。

### 三つの存在主張の量化

| 主張 | 選択と結論 |
| --- | --- |
| 一般のsymplectic存在 `main:global` | 固定した $[\omega]=aH$ のKähler形式と、任意に選んだmarked pants treesに対して全域Lagrangian fibrationを構成する。計量崩壊を結論しない。 |
| P0 `ke:global-metric-realization` | 固定した次数・退化族ごとに一つの木系 $T$ を選び、全ての十分小さい $t\ne0$ に対してactual負KE形式の $\pi_t$ と同じ $p_T\pi_t$ のdistortion消失を得る。$t$ に関する滑らかなfibration族や任意指定 $T$ への適合は結論しない。 |
| 作用atlas `main:action-atlas` | $d=5,6$ の一般symplectic存在。P0との同時選択は後記の五次・六次定理で別に実現する。 |
| 五次の同時実現 `ke:quintic-simultaneous-realization` | 有限整合式を満たす正weights・四角形系・source配分の下で初期source葉を選び、同じactual KE射影に全域atlasとGHを持たせる。等重みの対称六系が存在を保証する。 |
| 六次の同時実現 `ke:sextic-simultaneous-realization` | 等重みw_i,j=2/5、(1,1,1,1;2)配分と六Petersen系のいずれかを選び、同じactual KE射影で全域atlas・GH・確率体積極限を実現する。Full source近傍は構成中に選ぶ。 |

五次の同時実現では、保持corner全葉・中央のcompact nodal neighborhoods・canonical moment・anchor cuts・core領域を保つ変更を実際に構成した。全momentでのtarget正値性とsource tails、全open overlapsとprimitiveの規格化を照合してからGH値比較を適用する。六次でも標準等重みについて内部二端cutsと全moment構成から同時実現する。任意先指定の大きい保持集合にはこの結論を拡張しない。

## Cloud Codexから再開する

最新mainで [研究方針](00_research_plan.md) → [AGENTS.md](AGENTS.md) → [依存関係](research/ke-dependencies.md) → [研究ノート](research/notes.md) を読む。主定理 `ke:global-metric-realization` から依存証明をたどる。Coreの正則化から指定actual collar、全域fibrationへ至る経路は、構成の同一性・支持・選択順序に範囲を限定して独立内部監査した。全K2交わりを恒等collarに含め、補間後の葉族を全fiber単位で切り詰めることを明示した。Sourceのfocus判定・全飽和近傍の移送と、nodal blow-upの面積・支持・選択順序を本文に明示し、必要箇所を内部点検した。有限閉whole-fiber quotient、同じ合成写像の連結fibers、fiber Euler関数の有限支持とcoarse fiberのEuler公式を本文に整理した。一般存在・P0・作用atlasの量化を分けて点検した。次は公表前監査を続け、Introduction・主定理のscopeを全域構成から逆向きに照合する。五次の同時atlas/GHは `ke:quintic-simultaneous-realization` を入口に、全momentの面積実現・両端period・全open overlapsとGH値比較をたどる。六次は `ke:sextic-simultaneous-realization` から有限period条件、balanced separator・中央freeze、全momentと全open接着へ逆参照する。次は未点検の最小解析入力と一次比較に対象を絞り、同じ監査鎖を一律に反復しない。無限個のbranch fibersと有限個のbranch strata、πのLagrangian fibersと合成写像のfiber合併を区別する。既存P0の範囲と優先順位を保ち、任意のfocus不変量への先指定を追加しない。有限cut・portal・全fiber合併の成果と一次文献比較は現行本文に保持する。全依存証明の包括的再監査・新規性確認は未完。組版・表示確認の状態は末尾を参照。

```sh
python3 scripts/research_check.py setup --require-tex
python3 scripts/research_check.py static
python3 scripts/research_check.py tex
```

環境要件・そのまま渡せる開始指示・必要な範囲の検証方法は [Cloud Codexの再開手順](research/cloud-codex.md)。通常の研究継続・コミット・mainへの保存は承諾を求めず行い、**切りのよいところで、長くても前回成功pushから約15分を目安に有効な現行成果を保存**しながら、方針の達成条件に沿って研究を進める。保存が必要でも未完成の証明を完成と記さず、他者変更を保持する。これらのファイルは再開・実行のための指示であり、Cloudサービス側の環境設定や新規タスク起動を自動的に行うものではない。

## 論文と役割

| 原稿 | 役割 | 組版の確認範囲 |
| --- | --- | ---: |
| [主原稿](papers/surface-lagrangian-torus-fibration.tex) | 相対SNC構成・次数分割・分岐底・作用適合atlas、actual KE全域GH実現・同じ射影の確率体積極限・五次の同時atlas/GH・許容中間尺度の全移動基点四型分類・六次の全moment・同時atlas/GH/測度（改訂47） | 改訂47：324頁、主要log6分類0、1・18–20・323–324頁の6頁を150dpiで実表示。 |
| [五次整数接着](papers/quintic-integer-gluing.tex) | 指定K5データの整数条件・高分母支持・未解決の大域接着 | 201頁 |
| [Meridian surgery](papers/meridian-surgery.tex) | 閉corner circuitsの局所置換の障害 | 18頁 |
| [TeX研究ノート](papers/research-notes.tex) | 証明素材・残る条件の整理 | 現行65頁、第1・4頁を表示確認 |

## 主な到達点と残る課題
指定hyperplane Kähler classでの正則Lagrangian \(T^2\) と、分岐辺上の \(S^1\times(S^1\vee S^1)\)、面内のpinched torus、core上のlogarithmic Weinstein skeletonを扱う。五次は(cores, branch edges, nodes)=(5,10,50)、六次は(6,30,90)で、分岐辺数は無限個のfiberの個数ではない。通常のalmost toric fibrationを超える特異模型を用いるため、Leung–Symingtonの分類と矛盾しない。全大域接着の公表前監査はなお必要。

五次整数アフィン接着では、四rayの完全matching条件等を証明し、高分母の必要支持候補を \(G_{5,14},G_{5,16},G_{5,17}\) の3型・26標識まで絞った。ただし26は実現数ではなく、一般分母の剛性・三高係数の同時非負性や全支持型の大域接着は未解決。

KE退化との関連では、全閉triple cornerのactual局所GH収束、定量的二段階平均、固定残余基底のactual neckとsourceのpinched torusを得ている。`ke:source-reduction-pinched-fiber` は固定点でのsmooth exact transportとprimitive消滅cycle、`ke:fixed-marked-tree-exhaustion` は全stage・全ての小さい複素parameterで一つの木を保つ選択を明示する。零momentの特異商を滑らかなsymplectic曲面とみなさず、parameter全体のtorus cycleのmonodromyを自明化しない。現行主稿の主要結果は次の通り。

- **同じnormal moment上の接続：** 固定source-free基底の残余点全体をactual長さ $O(1)$ で結ぶ。Moser像と、同じlevel上の複数fiberの合併も、正規化ambient径 $O(R_t^{-1})$ を持つ（`ke:fixed-base-moment-connectors`）。
- **三つの端の座標と作用：** 固定深度比で分離したarmで、射影neck座標との比の対数を全固定階で指数的に評価。積を保つsmooth補間で三端のnormal circlesを同時に合わせ、canonical normal periodの厳密な一致を示す。非正則な補間帯ではtame symplectic性を使う（`ke_neck_corner_transition.tex`）。
- **一つのcorner bundleへの統合：** 平均順序を比較するHamiltonianを $O(m^{-2})$ で評価してcutoffし、各端のnormal-first構成を相対統合する。単一moving armでは共通moment intervalを両端の漸近から構成し、actual reduced葉が小さいgraphとなることを示す。Collar外を固定して延長できる（`ke_relative_corner_patch.tex`）。第二periodの一致は自動でない。
- **有限cutの一様なcorner距離評価：** $m\ge m_*,\ R\ge R_*,\ \log(m+1)+4\log R\le R/8$ なら、内在・protected距離のdistortionは $C[m^{-1}+(\log(m+1)+\log R)/R]$。固定 $m$ の後に $t$ を小さくして使え、$m_t\to\infty,\ \log m_t=o(R_t)$ によりGH収束を得る。Fiberの非正規化内在径は $C/m$ 以下（`ke:slow-cut-closed-corner-gh`）。

- **全交わりで葉が一致する部分fibration：** 残余compact、normal cutoff、moment区間、parameter閾値の順に選び、全flowの共通開領域を構成する。Corner cut $m_t=6b_j$ とneckの葉でのtrim $B=7b_j$ を離して選び、first-exitと逆normal flowの自然性により、全intersectionが双方の全fibersで飽和することを証明した。Source・saddleの局所型を保って貼り合わせられる（`ke:neck-corner-saturated-union`）。
- **Central sourceのactual経路評価：** 固定rescalingでdensityは $L_t^{-2}$、canonical potentialは有界、normal momentは $O(L_t^{-1})$。Traceと平均二乗距離は $O(1)$、全中央点からgateへの退出は $O(L_t^{-1/2})$、oriented arm断面へは $O(1)$ で接続できる（`ke_source_connectors.tex`）。Source-freeな $|\mu|\le A/M_t$ のcentral band全体もactual径 $O(1)$。Source側では正のpotentialの対数勾配でactual球を深部に閉じ込め、complex SobolevのGaussian積分とBishop–Gromov比較から、固定点を含む中央coreの全点径 $O(1)$ を証明した。固定基底のsource-inclusive中央帯と閉pinched torus全体も正規化ambient径で収縮する。Potentialの一様square-root-Dini modulusを仮定する十分条件も示し、そのmodulus自体は未検証と区別する。
- **全momentのsource退出：** `ke:source-arm-uniform-tensor` は、三種類の境界でnormal covectorを制御し、source軸を含むoriented armの二側tensor比較を与える。固定normal座標での水平経路と動径補正により、`ke:source-all-moment-exit` の費用は全共通intervalで $O(1)$。中央固定点も短いgate退出と同じarm比較で扱えるため、この接続定理はGaussian可積分性に依存しない。同一momentの全fiber合併は固定基底で非正規化径が有界となる。

固定source chartのEuler場による明示的なresidual接続も保持する。成分coreではcanonical primitiveの差から固定領域のactual移送を構成し、境界を固定する相対flux条件とexactな平均化germを明示した（`ke_component_core_transfer.tex`）。`ke_component_core_geometry.tex` は任意固定compactと全collar上でKE形式・primitiveを保つsmooth正則化、正residueの有限型KE core、その小さい飽和近傍のmarked Lagrangian fillingを与える。全域への相対接着は下記四節で証明した。

**Actual KE形式上の全域接着：** `ke_component_link_cover.tex` で正residue periodを既存momentsと厳密に合わせ、閉linkと全特異層近傍の固定段階被覆を構成する。`ke_core_invariant_primitive.tex` はgeneratorのC1評価、exact scalar平均と全cutoff支持の被覆から、core外にtrappingを作らないadapted primitiveを得る。`ke_relative_reduced_foliations.tex` はsaddleを動かしてfull critical leavesを保つ。`ke_actual_core_gluing.tex` の `ke:actual-global-fibration` はLiouville cone fillingと全fiber単位のtrimにより、全 $X_t$ を覆うactual fibrationへ接着する。追加証明は別担当と内部点検済み。内側のprimitiveをcompact-relative Morse–Smaleに選び、index順の閉isotropic filtrationを得た。Skeletonの連結性は負時間像のnested intersectionから直接示す。各componentのcoreと変更collarは $C(1+\log(N_j+1))$ のactual ambient接続費用を持ち、十分遅い対角選択で正規化径が消える。

**指定collarの相対条件：** `ke:component-flux-space` は既知のCohen–Suciuの境界cohomologyを一般位置直線配置へ適用し、各componentの障害空間 $H^1(S;\mathbb R)/\operatorname{im}H^1(K;\mathbb R)$ の次元を $\binom{d-2}{2}$ とする。`ke:nonextendible-small-core-germ` は、同じactual形式を固定しても、恒等写像に任意に近いsymplectic collar germがcore全体へ延長できない例を与える。これは全域fibrationの不存在ではない。本構成は指定contact formを保つcone extensionと葉族の相対補間を用い、任意に先指定したcollar embeddingの延長を仮定しない（`ke:contact-rescaling-collar-scope`）。

**Core cutのtarget像：** 固定成分のstrictly plurisubharmonic potentialへ最大原理を使い、切り取った各coreの二つの独立深度を $CN_j$ 以下に抑えた。各capの旧softmax像は成分頂点の $\sqrt2\log(CN_j)/R_t$ 近傍に入る（`ke:removed-corner-target-cap`）。保持cornerには旧protected距離の評価が残り、旧corner内の経路は全曲面距離の上界に使える。旧softmax値と $p_T\pi_t$ の整合は次の構成で与える。

**全域基底の整合：** `ke:global-base-parameterization` により、全保持cornerで旧softmax値との誤差は $O((1+\log N_j)/R_t)$。正則torusを持つ旧辺をtriangleの少し内側へ送り、core panelsとneck stripsを明示的に貼り合わせる。潰される内部木には全枝共通のcanonical momentを使う。

**全域quotientとEuler予算：** `glue:closed-whole-fiber-quotient` は、有限閉piecesの全overlapが共通の全fibersで飽和することから閉同値関係とcompact Hausdorff quotientを与える。`topo:connected-preimages` と `topo:cubical-composite-connected` により、同じ $f_t=p_T\pi_t$ の全fibersも連結である。内部木上の合併は三次元部分を含み得るので、Lagrangian fibrationの主張は $\pi_t$ に属する。`inv:euler-pushforward` はfiber Euler関数の支持を有限個のnodesとcoresへ局在させ、`inv:cubical-fiber-euler` はcoarse fiberに入るnodeの重複度とcore寄与からそのEuler数を求める。Nodeの総数は $d\binom d2$ であり、各triangle/bigonへの配分は選んだ具体的recipeに依存する。

**全曲面の距離下界：** `ke:sharp-global-one-active` はsourceを含む正則normal frameに対する係数 $1+o(1)$ のscalar評価を与える。二active方向は既存full-triple比較で扱い、`ke:global-depth-lipschitz` で全曲線の長さを先に評価する。`ke:anchor-trimmed-neck-domain` で保持neckのmoment範囲を閉じ、`ke:same-moment-corner-reference` の同じmomentのcorner境界torusへ比較を移す。これにより `ke:global-depth-base-comparison` で同じ $f_t$ と一様に比較し、`ke:global-ambient-lower` を得る。経路の領域間往復回数を仮定しない。

**全曲面の距離上界とfiber合併：** `ke:global-ambient-upper` は、旧cornerの経路、全moment source退出、同じmomentのneck全体、各componentの対数費用と有限portal galleryを組み合わせる。Anchor interval外のneck尾部にも深度 $CN_j$ を証明し、残余基底の接続定数を先に選んで $1+\log(N_j+1)$ に吸収する。全接続予算は $H_{j,t}=C(1+\log(N_j+1))$、上界誤差は $C_d\{b_j^{-1}+(1+\log R_t+\log(N_j+1))/R_t\}$。このcut選択から最適収束速度は結論しない。`ke:collapsed-tree-full-fiber-collapse` は六次以上の内部木上の全fiber合併も評価する。各componentのcore径評価を、異なるcore全部の合併径やfiber内在径と取り違えない。これらを `ke:global-metric-realization` で同じ全射 $f_t=p_T\pi_t$ のdistortion消失へ統合した。`ke:eq:global-realization-explicit-cut-budget` は下界も合わせて、固定族の $C_d$ による $C_d\{\varepsilon_j+b_j^{-1}+K_j^{-2}+(1+\log R_t+\log\mathfrak m_j+\log K_j+\log(N_j+1))/R_t\}$ の一様評価を与える。Stageの定数はcutの下限とparameter閾値へ入り、これらの有効な成長率は未評価である。

公表前には、依存する既存証明と一次文献の包括的再点検、新規性確認、主稿の全体点検が必要である。確認済みの範囲は [検証状態](research/validation.json) に分けて記録する。

**SNCの固定collarとperiod障害：** `snc:reeb-leaf-kernel`、`snc:fixed-holonomy`、`snc:minimal-holonomy-controls` は、固定normal connection・coupling chartsの下でbasic formとexact cutoffによる相対接着が可能であることを、各成分の $g_a$ 個の独立な正則葉periodの消滅と同値にする。障害空間と必要なholonomy調整のrankはともに $\sum_a g_a$。全 $2g_a$ component periodsの消去は十分だが過剰である。Basic補正は全critical collarsの外に支持できるが、非零障害を消すconnection変更では一般に元のfull saddle collarsを動かす必要がある。Unitary holonomyの位相値だけの固定とconnection・normal gaugeの固定は異なる。既知のIKMの成分上の原理と、本稿の整数格子・SNC統合・couplingへの適用を区別する。詳細と一次資料は [研究ノート](research/notes.md#sncの固定coupling-chartsと葉のperiod障害) を参照。

**Normal actionと作用atlasの追加条件：** `neck:regular-period-matching` は、可縮な正則torus bandでの既定base同定に対し、独立第二作用が整数shear・符号・定数を除いて一致することをsymplectic matchingの必要十分条件とする。固定primitiveに関するexact matchingではその定数も零でなければならない。これは既知のaction-angle theoremの適用である。`ke:transition-residual-period` はcanonical frameのwindingによる残余period差を記録し、normal periodの一致から第二作用の原点まで一致とはしない。

**固定形式でもcritical actionは曲がる：** `atl:fixed-form-bent-branch` は、同じactual $\Omega$、normal action、両端・toric collars・saddle点のgerms、marked treeを保つLagrangian葉族でも、critical actionを非直線にできることを示す。`atl:critical-action-obstruction` により、二階微分が非零のbranch点には任意のdenominatorを許しても局所作用適合matroidal chartがない。既存の五次・六次atlas構成は、共通embedded marked classでcritical-region areasと切片を指定してこの障害を避ける。一般のLagrangian存在、P0のactual計量実現、選んだfibrationの作用atlasは別の主張である。

**七次以上のP0基底のcore障害：** `ke:global-core-nonmatroidal` は、$d\ge7$ の同じP0基底の各coreに、本稿の意味での局所作用適合matroidal chartが存在しないことを示す。Core linkの $b_1=\binom{d-2}{2}\ge10$ と三価matroidal linkの上限8による位相障害であり、同じcore・木系を保つ範囲の結論である。P0のactual Lagrangian性、同じ $p_T\pi_t$ によるGH実現と全fiber合併の収縮は維持される。別の基底や特異fiber型を許す全fibrationの不存在ではない。

**既存GH定理との比較：** Fernández de Bobadilla–Pełkaの [Proposition 6.13・Theorem 6.14](https://arxiv.org/html/2312.13248v4) は、部分Lagrangian fibrationに加え、properな族の全nearby fiberについて補助Kähler計量のGH収束と深度座標による明示的近似写像を与える。本稿の対象は、actual負KE形式でのcoreを含む全域π_tと同じp_Tπ_tによる全ambient距離比較、および五次/六次の指定範囲での作用atlasの同時実現である。FBPの補助形式のparameter qと、本稿のactual形式を固定したstage/cutsを区別する。標準flat三角形の双対複体とunit-square targetは位相的には同じでも、曲面点の接錐角2πと3π/2により定数倍を許しても等長でない。詳細は主稿 `intro:dual-complex-metric-scope`。

**Focus近傍全体と作用の保存：** `ke:source-focus-transversality` は指定した写像 $(\mu,A(\mu,p))$ の非退化focus型を $d_pA(0,q)\ne0$ と判定する。`ke:focus-neighborhood-period` は一重pinched torusの小さい飽和近傍でnormal cycleが消え、残余cycle一つのperiodがclosed primitive差のexactnessを判定することを示す。Node primitiveを固定しても残余作用の原点は変えられるが、外側regular torusでも固定すれば差はexactとなる。`ke:focus-whole-neighborhood-transport` は構成したfibrationを全近傍で運び、通常のTaylor不変量 $S$ を保存し、exact transportなら追加定数 $S_0$ も保存する。これは既知の半大域不変量の本稿への適用であり、独立に指定したfocus模型の同値や、異なる $t$・stage間での不変量一定は主張しない。

**Nodal surgeryの面積と支持：** `glue:area-normalized-blowup` は例外曲線の実面積 $e$ を用いて指定複素blow-up上のradial Kähler形式を直接構成する。Chakravarthy–Gromanの比較写像は選んだ飽和affine-convex patchの外で恒等とし、球の外まで恒等とはしない。固定patch、容量を決める $\epsilon$、compact nodal neighborhoods全体、collarsとcuts、最後に $t$ の順に選ぶ。既知の相対surgeryをactual成分へ適用する証明であり、任意の独立primitiveの一致を付け加えない。

## 極限候補の有限距離幾何

座標部分複体への明示的な非伸長retractionにより、全targetの最短路を六つ以下のlabelへ還元できる。Closed-cornerの三枚のsquareは全targetに等長に埋め込まれ、portal比較のgallery数は五次30、六次以上60で足りる。

六次以上では **$\operatorname{diam}(\mathcal C_d,d_\square)=2\sqrt5$**。最大対は互いに素な三元supportのall-ones頂点対に限る。四つのsquare galleryによる上界と120三角形のPL calibrationによる下界を証明し、有限部分を有理数演算で独立検算した。この直径定理は既存の五次の値 $\sqrt{13}$ に依存しない。全域実現定理と合わせ、六次以上ではactual KE曲面の $R_t^{-1}\operatorname{diam}(X_t,g_t)\to2\sqrt5$ を得る。

## ビルドと再現

repo直下で `latexmk papers/surface-lagrangian-torus-fibration.tex`、`latexmk papers/quintic-integer-gluing.tex`、`latexmk papers/meridian-surgery.tex`。LuaLaTeX、LuaTeX-ja、日本語フォント、TikZを使用し、PDF/SyncTeXは `build/`。計算の入口は `python3 verification/run_current_checks.py`。ソースと証明書は `papers/sections/` と `verification/`。PDFはGitで追跡しない。

**曲面主稿改訂47の検証（2026-11-23）。** Part IVの固定座標・模型に関する局所安定性率の最適性を引用し、指定証明と入力を独立に点検した。Zhang・Ruanの指定一次箇所を実読し、導入の比較範囲は別担当も確認した。LuaLaTeX/latexmkで324頁に組版し、主要log六分類は全て0。1・18–20・323–324頁の6頁を150dpiで実表示し、追加段落・隣接する改頁・関連書誌に欠字・重なり・切断・数式/URLの溢れを認めない。PDF/source hashと確認担当は検証JSONに記す。既存FBP・simplex・source・輸送・core・atlasの指定点検は保持し、一律に再実施したとはしない。全324頁の逐頁検査、全証明・全外部入力の再監査、外部査読、形式証明、包括的新規性確認ではない。静的構成検査は通過し、既存整数証明書は今回再実行していない。
