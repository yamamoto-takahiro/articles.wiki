## Research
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

## Others
https://network.mobile.rakuten.co.jp/campaign/rakuten-wifi-pocket/
一年間ただ
デザリングでも結構速い、今朝それでミーティングしました
楽天ひかりと一緒に入ると、楽天ひかりも一年ただ
お買い物パンダかわいい
楽天のポイント率がアップする