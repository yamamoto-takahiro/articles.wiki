## Research
tensor networkのレビュー
https://arxiv.org/abs/1708.09213

On SU(4) rotation gate:
GATE FABRICS
https://arxiv.org/abs/2104.05695

On truncation of bond dimensions:
The density-matrix renormalization group in the age of matrix product states
https://arxiv.org/abs/1008.3477

contraction is average case hard
https://link.aps.org/doi/10.1103/PhysRevResearch.2.013010

https://issp-center-dev.github.io/TeNeS/manual/master/ja/html/algorithm/algorithms.html

https://arxiv.org/abs/1502.05130

Robust Approximation of Tensor Networks: Application to Grid-Free Tensor Factorization of the Coulomb Interaction
https://pubs.acs.org/doi/10.1021/acs.jctc.0c01310

https://ieeexplore.ieee.org/abstract/document/9259933

Happy code, perfect tensor
https://arxiv.org/abs/1503.06237

MERAでの期待値計算やテンソルアップデート法はこれか
https://arxiv.org/abs/0707.1454

エンタングルメントの観点から言うと、コスト関数をグローバルにすればbarren plataeu避けられるのでは？と思っていたがこいつでは逆の主張になっている（localなほどplataeu出にくい)
https://qunasys.slack.com/archives/CCKSET01X/p1616641308023900

https://arxiv.org/abs/1908.07958

https://link.aps.org/doi/10.1103/PhysRevResearch.1.023025

昨日の参考文献をこちらにもメモ
https://arxiv.org/abs/1908.07958
https://link.aps.org/doi/10.1103/PhysRevResearch.1.023025

contraction is average case hard
https://link.aps.org/doi/10.1103/PhysRevResearch.2.013010

MERAを量子回路にした時のだいぶ先駆的な仕事がこれ
https://arxiv.org/abs/1711.07500

Crossing a topological phase transition with a quantum computer
https://arxiv.org/abs/1910.05351

あまり関係はないけれど、IBM Q上に状態（パラメータがあって、topological phase transitionをする）を用意してそれの物理量を測っている。top. phaseを測るための物理量がnon-localで大変だとすると、モチベは我々のものと似ている （編集済み） 
18:29
Measuring holographic entanglement entropy on a quantum simulator
https://www.nature.com/articles/s41534-019-0145-z
Happy codeの実験？ （編集済み） 
18:32
Robust entanglement renormalization on a noisy quantum computer
https://arxiv.org/abs/1711.07500
MERAを量子回路でノイズ入りシミュレーション？ 

Sequentially generated states for the study of two dimensional systems
https://arxiv.org/pdf/0802.2472.pdf

Exploring Interacting Quantum Many-Body Systems by Experimentally Creating Continuous Matrix Product States in Superconducting Circuits
https://journals.aps.org/prx/abstract/10.1103/PhysRevX.5.041044

Sequential Generation of Matrix-Product States in Cavity QED
https://arxiv.org/pdf/quant-ph/0612101.pdf

Preparing projected entangled pair states on a quantum computer
https://arxiv.org/pdf/1104.1410.pdf 

多体問題におけるテンソルネットワーク法(MERAの絵が綺麗)
https://www-np.acs.i.kyoto-u.ac.jp/~harada/study/doc/tn.pdf

分数量子ホール効果(fractional quantum hall effect; FQHE)の試行波動関数、ラフリン状態 
https://en.wikipedia.org/wiki/Laughlin_wavefunction

“Roadmap for quantum simulation of the fractional quantum Hall effect” 
https://arxiv.org/abs/2003.02517

Branching MERA (MERAの親戚）を量子回路で作ったもの？ 
https://arxiv.org/abs/2012.14439

考えたこと
- Sequentially generated states for the study of two dimensional systems (https://arxiv.org/pdf/0802.2472.pdf) は、2次元系の各行をMPSで作り、それらの間（行-行の間）をユニタリで繋いだようなansatzを考えている。
  - テンソルの最適化は、他のテンソルをcontractしてつくられる、当該テンソルに対する有効ハミルトニアンの最小化を逐次繰り返す
  - PEPSと結果を比べているがそこそこ精度は出ているっぽい
  - local observableはefficiently contractableと言っているが、たぶんglobal observableは無理
  - よって、このsequentially generated states (SGSs)を古典で最適化 -> 量コン上で生成して global物理量を測る、という流れは可能
  - 所見
    - そこそこ有望な気がするが、SGSの最適化プログラムを書くのが少し時間がかかるかも
    - どんな物理量を測るべきか？
- ベーテ仮設について：
  - レビューはこのへん 
    - https://arxiv.org/pdf/1704.01650.pdf  
    - https://repository.kulib.kyoto-u.ac.jp/dspace/bitstream/2433/96826/1/KJ00004709327.pdf
  - 代数的ベーテ仮説による波動関数がPEPSでかけること (https://arxiv.org/abs/1201.5627)
  - MPSベーテ仮設？ (https://arxiv.org/abs/0911.4215)
  - で、少し議論があったように、Bethe仮設で解ける系でも、エネルギーのみしかわからないことが多い。（固有エネルギーがわかっても固有波動関数を作るのが大変だから）
  - そこで、固有波動関数をMPSだかPEPSだかで量コン上に作り出して、エネルギー以外の物理量を測る。色々考えられるはず。
  - 所見
    - ちょっと難易度が高いので時間が足りないかも
    - そもそもうまく量子コンピュータ上で表現できるのかわからない、ゴリ押しのやり方はすでにあるので https://arxiv.org/abs/2103.13388 少なくともこれは超えたい
    - 産業上の応用はないがアカデミアの数理物理系の一部の人の興味はひける 
- 2020年のPRA論文に従えば、MPS状態を比較的浅めで複雑でない量子回路で生成することができる。これを使って、今までの色々な状態生成アルゴリズムや回路を簡略化できないか？
  - 例えば CISとか CISD 状態。 VQEの種状態として使えるし、位相推定の入力としても使える。CISDとか比較的良いところから出発すると Barren plateauも回避できる！とかだったら面白い（要出典）
  - 分数量子ホールのラフリン状態。あんま需要もなさそうだし見通しもたってないけれど。
  - CCSDとかUCCSD状態もなんとかMPS経由で簡単な回路表示に近づかないか？（適当）
  - 所見
    - CIS(D)のMPS表示は解析的に求められそうな気がする、少なくともRDMは割と簡単
- あとは、MPSであっても測るのが大変なものとして、エンタングルメント関連の量がある。このrandomized measurementは量子シミュレーションならではのエンタングルメントの測り方だと思うので、MPSでよく知られた状態を量コン上に生成してこの手法でエンタングルメントを測る、とかは考えられる使い方かもしれない。（連結領域間のbipartite entanglementだとMPSでもわかってしまうので、mutual informationにしたり領域を非連結にしたりする必要はある）
(https://arxiv.org/pdf/1806.05747.pdf)


https://arxiv.org/abs/1502.05130

https://arxiv.org/abs/1602.01145

https://tensornetwork.readthedocs.io/en/latest/stubs/tensornetwork.FiniteMPS.html#tensornetwork.FiniteMPS

最新のSymmetry preserving ansatz?
https://arxiv.org/abs/2104.05695

bond dimension=2に削減するにはこのレビューの4.5.2のように、各テンソルをiterativeにupdateする必要があるかもしれない
https://arxiv.org/abs/1008.3477

`get_number_preserving_sparse_operator`
https://github.com/quantumlib/OpenFermion/blob/master/src/openfermion/linalg/sparse_tools.py#L1268

例はとりあえず手頃そうなのでアンモニアかホルムアルデヒド

General construction of W-state
https://quantumcomputing.stackexchange.com/questions/4350/general-construction-of-w-n-state

## Private
https://twitter.com/calbornozanz/status/1386720686706724869?s=21

https://t.co/n7pU9RNmHW

https://www.quantamagazine.org/tensor-networks-and-entanglement-20150428/

https://futurism.com/the-byte/microsoft-researchers-claim-entire-universe-is-a-machine-learning-algorithm

https://www.nature.com/articles/d41586-021-00954-8

https://quantum-journal.org/papers/q-2021-04-20-436/

https://arxiv.org/abs/2104.10653

https://arxiv.org/abs/2104.03241

https://1qbit.com/people/yukio-kawashima/

https://twitter.com/quantumjournal/status/1384445502733885441?s=21

https://quandco.com/news/lge-collaboration

https://www.youtube.com/watch?v=ENNz0_lItZw

https://youtube.com/watch?v=cIj4Dp9C-BY&list=PL5DZ45amUsqIaqE9EIemfc9LzeWzXnGY_&index=88

https://www.nature.com/articles/s41467-021-22274-1

https://pennylane.ai/qml/demos/tutorial_jax_transformations.html

https://twitter.com/rraussendorf/status/1382172870235672576?s=21

https://arxiv.org/abs/2104.05822

https://twitter.com/quantumjournal/status/1381546396189396994?s=21

https://doi.org/10.22331/q-2021-04-08-426

https://aws.amazon.com/blogs/quantum-computing/designing-a-fault-tolerant-quantum-computer-with-cat-qubits/

https://www.nature.com/articles/s41586-021-03318-4

https://arxiv.org/abs/1601.07601

https://www.ibm.com/blogs/research/2021/04/qiskit-application-modules/

- D.W. Berry, “High-order quantum algorithm for solving linear differential equations” J. Phys. A: Math. Theor. 47, 105301 (2014)
- D.W. Berry et al, “Quantum algorithm for linear differential equations with exponentially improved dependence on precision” Communications in Mathematical Physics 356, 1057-1081 (2017)
- J. M. Arrazola et al., “Quantum algorithm for non-homogeneous linear partial differential equations”, arXiv:1809.02622
- T. Xin et al, “A Quantum Algorithm for Solving Linear Differential Equations: Theory and Experiment” arXiv:1807.04553

https://www.symmetrymagazine.org/article/the-many-paths-of-muon-math

https://optimized-einsum.readthedocs.io/en/stable/

Floquet theory
https://core.ac.uk/download/pdf/61403004.pdf

https://twitter.com/prx_quantum/status/1377647449112768515?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.020301

https://arxiv.org/abs/2103.14209

https://twitter.com/nature/status/1376305372017885184?s=21
https://www.nature.com/articles/s41586-021-03332-6.epdf?sharing_token=jt1yuOUwl01iLtLKg5oDr9RgN0jAjWel9jnR3ZoTv0M8_tFV6BqNVaCEofNtBhyqeD8LJQ7VWzotytaM3T_uY6tnRD_nra5hBs5pfxJ91Ls8Mbit16yjwNe4NSpF-_TflWmXlOxWbGY8IUKp13cR6G9zhMaxF9I7ZV_UWmz-GGU%3D

https://twitter.com/prx_quantum/status/1376643332672266240?s=21
Perspective: A back-of-the-envelope analysis shows the conditions for current quantum error-correcting codes and architectures to outperform classical computers.

https://www.youtube.com/watch?v=ZKlR2LAhINE

https://arxiv.org/abs/2103.08612

Schur–Weyl duality

https://arxiv.org/abs/2103.12109

https://pennylane.ai/qml/demos/tutorial_haar_measure.html

https://twitter.com/quantumjournal/status/1374313736987680772?s=21
https://doi.org/10.22331/q-2021-03-16-413

https://twitter.com/alekskissinger/status/1374001464255901701?s=21
https://www.youtube.com/channel/UCn31-2HxFWpcKnbdFi-wkdg/videos

https://twitter.com/wjzeng/status/1374050980543787011?s=21
https://www.youtube.com/watch?v=nrhjbSVN8Hg

https://twitter.com/frankwilczek/status/1373339019828953089?s=21
https://physicstoday.scitation.org/do/10.1063/PT.6.1.20210308a/full/

https://cloudblogs.microsoft.com/quantum/2021/03/15/microsoft-quantum-research-highlights-at-aps-march-meeting/

https://twitter.com/andreasateth/status/1373748519589253124?s=21
https://www.scottaaronson.com/blog/?p=5387

https://twitter.com/preskill/status/1373664066590281732?s=21
https://www.scottaaronson.com/blog/?p=5387

https://twitter.com/preskill/status/1373769579269218304?s=21
https://www.youtube.com/watch?v=ZAdCjuUzp2w&t=905s

https://arxiv.org/abs/2009.12472

https://twitter.com/tsumatomo_0727/status/1372674988516331520?s=21
https://science.sciencemag.org/content/371/6535/1265

https://arxiv.org/abs/2103.09976

https://twitter.com/ryanmlarose/status/1372594956536311809?s=21
https://scirate.com/arxiv/2103.09780

https://twitter.com/prx_quantum/status/1372625609483030531?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010345

https://meetings.aps.org/Meeting/MAR21/Session/X30.1
https://marchmeeting2021.onlineeventpro.freeman.com/sessions/19765942/subsession/25650971/Bounding-the-forward-classical-capacity-of-bipartite-quantum-channels

https://twitter.com/mitqpg/status/1372017593691697152?s=21
https://arxiv.org/abs/2103.07623

https://twitter.com/quantamagazine/status/1372141500067291143?s=21
https://www.quantamagazine.org/avi-wigderson-and-laszlo-lovasz-win-abel-prize-20210317/

https://cloudblogs.microsoft.com/quantum/2021/03/15/microsoft-quantum-research-highlights-at-aps-march-meeting/

https://twitter.com/ciaranryand/status/1371942896203558912?s=21

https://arxiv.org/abs/2009.12472

https://simons.berkeley.edu/events/quantum-colloquium

https://march.aps.org/program/kavli/

http://meetings.aps.org/Meeting/MAR21/Session/A33

https://events.withgoogle.com/google-at-aps-march-meeting-2021/

https://twitter.com/prx_quantum/status/1371588774937964551?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010342

https://twitter.com/quantumverd/status/1371543216328220672?s=21
https://arxiv.org/abs/2103.06159

https://twitter.com/roberthuanghy/status/1371658159102717955?s=21
https://arxiv.org/abs/2002.08953
https://arxiv.org/abs/2103.07510

https://twitter.com/peterlmcmahon/status/1371645961546698754?s=21
https://arxiv.org/abs/2103.08123

https://twitter.com/nic_delfosse/status/1371637308319965185?s=21
https://arxiv.org/abs/2103.08049

https://twitter.com/preskill/status/1371134998959427584?s=21
https://www.ft.com/content/a5af3039-abbf-4b25-92e2-c40e5957c8cd

https://twitter.com/jmchow/status/1371296734391975940?s=21

https://twitter.com/qiskit/status/1370402388427698180?s=21

https://physicsworld.com/a/programmable-photonic-chip-lights-up-quantum-computing/

https://arxiv.org/abs/2103.04915

https://www.scottaaronson.com/blog/?p=5376

https://twitter.com/prx_quantum/status/1369361853281865729?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010341

https://www.quantamagazine.org/new-algorithm-breaks-speed-limit-for-solving-linear-equations-20210308/

https://www.nature.com/articles/s41534-019-0213-4

https://journals.aps.org/prx/abstract/10.1103/PhysRevX.10.041038

https://twitter.com/jaygambetta/status/1369136131225378816?s=21
https://arxiv.org/abs/2103.04915

https://arxiv.org/abs/2103.03804

https://twitter.com/quantumjournal/status/1368877915883008000?s=21
https://doi.org/10.22331/q-2021-03-07-402

https://arxiv.org/abs/2006.00961

https://arxiv.org/abs/2103.03416

https://www.honeywell.com/us/en/news/2021/03/honeywell-sets-new-record-for-quantum-computing-performance

https://twitter.com/nature/status/1368390701961084928?s=21
https://www.nature.com/articles/d41586-021-00488-z

https://twitter.com/the_real_mware/status/1367819732641054729?s=21
https://arxiv.org/abs/2103.03008

https://twitter.com/prx_quantum/status/1367889150922416132?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010339

https://spectrum.ieee.org/tech-talk/computing/hardware/race-to-hundreds-of-photonic-qubits-xanadu-scalable-photon

https://twitter.com/prx_quantum/status/1367565567167758341?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010338

https://arxiv.org/abs/2103.03074

https://twitter.com/quantum_jake/status/1367500152878022664?s=21
https://github.com/AndrewGlaudell/GaussSynth
https://arxiv.org/abs/2001.05997

https://crypto.stackexchange.com/questions/88582/does-schnorrs-2021-factoring-method-show-that-the-rsa-cryptosystem-is-not-secur

http://users.cms.caltech.edu/~vidick/teaching/286_qPCP/lecture5-6.pdf

https://arxiv.org/abs/2009.05045

https://arxiv.org/abs/2002.08953

https://arxiv.org/abs/2009.12472

https://arxiv.org/abs/2011.03494

https://arxiv.org/abs/1508.02989

https://arxiv.org/abs/2103.00024

https://www.youtube.com/channel/UCsQHom4pSfPnjfiuK_Zrufg

https://twitter.com/_cweedbrook/status/1367159003659255811?s=21
https://www.nature.com/articles/s41586-021-03202-1

https://arxiv.org/abs/2101.07808

https://twitter.com/quantuminfosoc/status/1365987141952634881?s=21

https://arxiv.org/abs/2101.02138

https://twitter.com/prx_quantum/status/1365678126697742338?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010333

https://twitter.com/jenseisert/status/1364984350933200899?s=21

https://arxiv.org/abs/2102.12617

https://arxiv.org/abs/2102.12474

https://twitter.com/quantamagazine/status/1364629171180290056?s=21
https://www.quantamagazine.org/with-arithmetic-dynamics-mathematicians-unlock-new-insights-20210222/

https://twitter.com/abe_asfaw/status/1364538875625025538?s=21
https://arxiv.org/abs/2102.11521

https://twitter.com/ieeequantum/status/1364575943671619587?s=21
https://quantum.ieee.org/education/workforce-development?utm_source=Twitter&utm_medium=Social&utm_campaign=2021-Education&utm_term=24%20Feb%202021#2021-02-24

https://arxiv.org/abs/2009.13622

https://twitter.com/cambridgecqc/status/1364223448885710849?s=21
https://cambridgequantum.com/new-review-paper-on-zx-calculus-from-theory-to-practice-how-diagrammatic-calculus-aids-guides-quantum-computing-in-the-real-world/

https://twitter.com/physrevresearch/status/1364128113630851072?s=21
https://journals.aps.org/prresearch/abstract/10.1103/PhysRevResearch.3.013167

https://twitter.com/prx_quantum/status/1364334737356111873?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010329

https://twitter.com/preskill/status/1364323376660049920?s=21
https://www.youtube.com/playlist?list=PL0ojjrEqIyPy-1RRD8cTD_lF1hflo89Iu

https://arxiv.org/abs/2102.10081

https://twitter.com/preskill/status/1363628215332335619?s=21
https://www.nature.com/articles/d41586-021-00420-5

https://twitter.com/prx_quantum/status/1362471201298403332?s=21
https://journals.aps.org/prxquantum/abstract/10.1103/PRXQuantum.2.010326

https://arxiv.org/abs/2008.13774

https://arxiv.org/abs/1703.00111

https://twitter.com/ieeequantum/status/1362077374431563780?s=21
https://quantum.ieee.org/education/workforce-development?utm_source=Twitter&utm_medium=Social&utm_campaign=2021-Education&utm_term=24%20Feb%202021#2021-02-24

https://journals.aps.org/pra/abstract/10.1103/PhysRevA.85.030304

https://twitter.com/anuragsaharoy/status/1360152673375297537?s=21
https://scirate.com/arxiv/2102.06132

https://thequantumdaily.com/2021/02/13/paper-backing-microsofts-quantum-technology-to-be-retracted-quantum-hardware-field-narrows/

https://www.wired.com/story/microsoft-win-quantum-computing-error/

https://twitter.com/craiggidney/status/1360214525430087681?s=21
https://scirate.com/arxiv/2102.06132

https://github.com/mtfishman/GaussianMatrixProductStates.jl

https://twitter.com/andrewarrasmit2/status/1360060512780754945?s=21

https://www.youtube.com/watch?v=r04UW5WLQwE

## Others
https://network.mobile.rakuten.co.jp/campaign/rakuten-wifi-pocket/
一年間ただ
デザリングでも結構速い、今朝それでミーティングしました
楽天ひかりと一緒に入ると、楽天ひかりも一年ただ
お買い物パンダかわいい
楽天のポイント率がアップする

https://www.flypeach.com/um/specials/sale/sale_2
