
* DMLA用であるので、通常のテンプレとは異なる。

* ベースラインとその背景について、もう一度理解する。

[Hierarchical Losses and New Resources for Fine-grained Entity Typing and Linking](https://aclweb.org/anthology/papers/P/P18/P18-1010/)

submitted ACL2018

## Task

* Entity Representation

## Research Question

* 階層構造を考慮しない、Entity Linkingへの問題提起。

  * 既存のELはラベル = flatなラベルセットと捉え、ラベル間の包含関係を考慮していない。

    * (2018年現在は、Shimaoka,Choiらの研究もあり、そうではないように思えるが...)　→ [Imposing Label-Relational Inductive Bias](EL/028_Imposing_Label-Retlational_Inductive_Bias_for_Extremely_Fine-Grained_Entity_Typing.md) のnext to read 参照　

## Approach  

* 階層構造が非対称性を持つことによる、Complexを用いたIS-A relation及びentity embeddingの学習及び、CNNフィルタの学習を、ロスをくっつけて同時に行う。

  * Entity Linkingの正解信号をentity embeddingに送っている、とも解釈できる。

## memo

---



### Abstract

* 既存のEntity Linking、Entity Typingは、flatなラベルセットへのcast であった。

* Previous at- tempts to incorporate hierarchical structure have yielded little benefit and are restricted to shallow ontologies.

* FIGER datasetでEnd-to-End ELではSoTA.

* 新データセットの提供

  * *MedMentions*: UMLS へのアノテーションがなされた、バイオ分野のEL大規模データセット

  * *TypeNet*: Freebaseのタイピングに、WordNetの階層構造をアノテーションしたデータ。

* FIGER, MedMentions, TypeNet で検証

### 1.Introduction

* Entity Linking は有用である。なぜ？

  * QA

  * Relation Extraction

  * Web Search

* 既存のELモデルは、オントロジーやTypesetの階層構造を無視しているという問題点があった。

* Shimaoka,2017 らで、階層構造を組み込む試みはあったが、精度向上には程遠かった。

* 既存のtypeset は非常に少ない粒度のアノテーションでしかなかった。

  * FIGERデータセットでは、depth2 の 113タイプしかラベルは存在していない。

* 本論文では、DNNの損失関数に階層構造の情報を組み込む。

  * よりrich, robustなrepresentationを得られるのではないか？というモチベーション

* 本論文では、entity と typeの埋め込み空間に、階層の情報を組み込んだ場合（= loss関数に、Hierarchical な情報を組み込む）

* まず、もともとのFIGERデータセット（階層depth 2）に対して、階層情報を付与したentity embeddingを考えたとき、SoTAを達成したということを確認。

* 上記の、たかが階層深さ２のデータセットでも、階層の付与によってELの精度が上昇するということは、階層２でも、embeddingがより良くなったことによる、と解釈できる。

  → 更に階層構造を深くしたデータで試したい！

* このようなモチベーションで、MedMentionsとTypeNetは生まれた。

* 著者らの支持するところであるが、対象のUMLSはentityとtypingとを区別していない。

* TypeNet: Freebaseのtypingに対して、WordNetの階層情報を付与したもの　も合わせて提供する。TypeNetは1900typeを持ち、階層の深さは平均して7.8である。

* 通常のベースラインに比べて、MenMentionsのEntity Linkingでは6 % の向上が見られた。

* Wikipedia の、TypeNetへの typingタスクでは、29 % の精度向上が見られた。

### 2 New Corpra and Ontologies

* 新しく製作した、MedMentionsとTypeNetに関する説明

  * MedMentionsについては、既存のPubMedデータセットとの差分を強調。BC5CDR, BC2-GN などの、bio domain の中の更に特定の分野に対するアノテーションデータセットとは異なり、bio全般に渡る包括的なデータセットであること、mention数が20万とDNNに突っ込んでも良さそうなほどの数であること。を強調している。

  * TypeNetについては、どのようにして構成したかの詳細が述べられている。

    Freebaseのtypingを、WordNetの階層構造へと充てがうことで作製した。

    * まず、マイナーで、specificすぎるタグ、 より具体的には、20以下のentityにしか付与されていないtypingについては、事前に取り除く

    * FreebaseAPItypes(?) についても除去

    * substringマッチで、WordNetに存在する、typingにあてがうべきWordNet内wordの候補をまず取ってくる。

    * それらのcandidateの中から、 *parent-of, child-of, equivalence* の関係の中で正しいと思うものをアノテーションする。

    * string matchでは候補がWordNet内に見つからな語ったときのみ、手動でWordNetにクエリを投げて、正しいもの（上記３つのうち、正しいrelationに相当するもの）をアノテーションする。

* ここまで書いていて気づいたが、Entity Linkingは、今回のモデルが現実世界を反映するよりよいrepresentation獲得に寄与しているかをチェックする手段であって、目的ではない。
　たまたま、Entity Linkingがその手段として選ばれただけ。
　もしかしたら、他のタスクが、よりよいrepresentation 獲得の立証に使われた可能性も、無きにしもあらず。

### 3 Model

#### 3.1 BackGround: Entity Typing and Linking

  * *Entity Linking*, *mention-level typing*, *entity-level typing* のタスク説明

  * *Entity Linking* : 1 mention に対する、KBidの割当

    *mention-level typing* : 1 mention に対して、予め決められたtypingのセット $T$ が存在し、その中で、適するtyping を1 mention に割り当てる。

    例：　**Barak Obama** ← $t^m$ = {president, leader, politician}

    *entity-level typing* : 同じentity に紐付けられる mentionのBag $B_e$ に対して、$B_e$ 内に含まれる各mention $m$ をすべて鑑みた上で、適する typing set $t^e$ を、$B_e$ に与える。

    例: $B_e$ = {Obama, US president, He}  ← $t^m$ = {president, leader, politician}

#### 3.2 Mention Encoder

  * > The basic model depicted in Figure 1 concatenates the averaged word embeddings of the mention string with the output of a convolutional neural network (CNN).


    なので、mentionそのものを平均で潰してしまっており、かつCNNだけでコンテキストの概況を得て、MLPに突っ込む。

    ここには改善の余地はある？

##### 3.2.1 Token Representation

  * RE、MTで有用と判明しているPosition Embeddingを採用

  * > Each word embedding is concatenated with a $d_p$ dimensional learned position embedding encoding the token’s relative distance to the target entity.



  * 要するに、position embedding をconcatすることで、Entity周辺の語彙に、位置情報も付与していることになる。

  * 一つのsentenceに対して複数のentityが存在するときの、mention周りのコンテキストで近いものを拾ってくるという寄与のために、position embeddingを用いたのだと考えられる。

##### 3.2.2 Sentence Representation

  * 3.2.1の手続きで、文章行列 $M$ が得られる。(通常の表現だと $\boldsymbol{X}$ が 良くある表現だと思われる)


  * $i$ 番目のwordに対して context vector $\boldsymbol{c}_i$ を表記の手続きで得て、横並びにしてmaxpoolingすることで、 $\boldsymbol{m}_
  {CNN}$ を、一つのmention に対して獲得する。

#### 4. Training

##### 4.1 Mention-Level Typing

 * あるmention vector $\boldsymbol{m}_F$ が、gold typing に近い場合はLossが小さくなるようなLoss関数を定義する。

 * $Y_j$ は、MCEにかける以上、0-1の間を取りうる、確率と解釈して良い。
  コード上ではsigmoidを挟んでいる？はずだが見当たらない...

##### 4.2 Entity-Level Typing

  * TypeNet で用いる、Entity-Level Typingの場合、mention ごとのアノテーションが存在しない。この場合は、Multi-instance Multi-label学習を行う。

  * 4.1 の手続きと基本的には同じだが、MCEに突っ込むlogitを、mention-bag $B_e$ から $k$ サンプルだけサンプリングし、それをLogSumExp poolingすることでlogitを決定する。

    そのlogit(いわゆる、そのEntityがあるtypingを持つかどうかの確率)をMCEに掛ける。

##### 4.3 Entity Linking

  * mention typingについて、タグ $T$ のセットが膨大（KBに存在するentity の数だけある） になり、かつその中でたった一つのentity を決定する。候補対象となるタグの数が増え、かつ一意に紐づけしなくてはならないという、mention typing の難化版とも捉えることができる。

  * 実際の Entity Linkingにおけるtest dataでは、string類似度関数を定義し、ある程度候補を絞ってから、その中で一意に結びつけるEntity を定める。

  * train時はcosine類似度をmultinominal cross entropy に組み込む。

    $$
    \phi(\boldsymbol{m,e}) = \alpha \boldsymbol{e} ^ T \boldsymbol{m}_F + \beta\space csim(\boldsymbol{m,e})

    $$

  * test　時は、mention をencodingした後、100候補の中で最も近い距離の entity embedding を予測とする。

#### 5.Encoding Hierarchies

  * 既存のEntity Linkingにおける問題点を再び強調している。

    既存のEntity Typing、Entity Linkingでは、実世界における包含関係、階層構造を無視していた。

  * 今回は、階層構造として、real bilinear mapping及び、complex bilinear mapping の2つを用いる。

##### **Bilinear**

  * RESCAL(Nickel et al, 2011) を用いる。 IS - a relationのみを、実対角行列を用いてマッピングする。

    RESCAL については、原著も重要だが、A Review of Relational Machine Learning for Knowledge Graphs(Nickel, 2011)の方（著者は同じ）が分かりやすく書かれているように感じる。

  * 実際には、正解のrelationスコアが与えられ、それに対するmean lossが小さくなるように、各entityのrepresentation を連ねた　entity 行列及び、Relation行列が同時に学習されることになる。　

    → A Three-Way Model for Collective Learning on Multi-Relational Data に詳細がある

      A Review of Relational Machine Learning for Knowledge Graphs(Nickel, 2011)の方 が、定式化は分かりやすいように感じた。

##### **Complex Bilinear**

  * WordNetのhypernym(上位概念語)予測タスクで高いパフォーマンスを発揮

  * dot productが順番によって変わることから分かるように、asymmetricな関係の反映に効く。

  * Ishihara(2018)も参考にする

  * Complexで、Knowledge Graph内のentity/type embedding（及びRelation embedding) を学習するとき、複素になってしまう。

    一方、実際のlinking（word側）は実で行われる。

    知識グラフの複素空間へ、 $\boldsymbol{m}_F$ を飛ばすため、別途affine層を付け加えている。

    mentionを複素にencodingしているが、解釈が？
    実mentionの中に、複素に関わる部分も存在し、複素空間に飛ばせるという仮定がある？（著者に質問）

##### 5.2 Training with Hierarchies

  * 今回は、"Hierarchical"　な関係のみに注目しているので、relationも hypernym/IS_A relation のみを用いる。

    positive link + negative sampling で訓練を行う。

  * かつ、mention encodingとKnowledge Graph representation の学習を同時に行う。

#### 6　Experiments

##### 6.1 Models

  * FIGER: mention-level entity typing

    Wikipedia, TypeNet: entity-level typing

    MedMentions: Entity Linking

  * Wikipedia + TypeNetの場合のみ、*Transitive* 条件を比較実験に追加している。

    *Transitive* 条件の場合、entity のBagに訓練時のみ、そのtypeのAncestorをすべて加える。

      学習時に、良いシグナルを与える効果があるらしい

##### 6.2 Mention-Level Typing in FIGER

* Shimaokaの舞台設定と比較するため、同じアノテーション、評価セットを用いる。

  * train はRenらのW2Mデータセット、評価はLing, Weldらのマニュアルアノテーションデータセット(比較実験のために同じにしている。)

  * 階層構造のincorporateによって、出現頻度の少ないtypeも予測可能になると、著者らは述べている。

##### 6.3 Entity-Level Typing in TypeNet

* Entity-typing については 3.1 を見る。
  
  → アノテーションはどう行っている？

##### 6.3.1 Results

  * Real + Hierarchiy _ transitive が最も高いことについてへの言及

  * > the complex embeddings being more difficult to optimize and therefore more susceptible to variations in hyperparameters.

  * 最適化の余地がまだ存在する？

  * mentionをcomplex空間に飛ばすときにパラメタを増やしているのが問題なのでは？

##### 6.4 MedMentions Entity Linking with UMLS

###### 6.4.1 Results

  * 推移閉包の実装が難しかったらしく、次の課題として残している。

  * *Normalized metric* では、stringベースでcandidateを生成した後、そのcandidate list の中に候補が存在したものだけを対象にAccuracyの評価を行っている。

  * structure, complex全部コミコミで、tf-idfと比較して6%上昇(Normalized metric)したと述べている。

#### 8 Couclusion

 * Box Embeddings, Poincare embeddings の適用や、candidate generation についての改善余地について述べている。

### Next to read

A Three-Way Model for Collective Learning on Multi-Relational Data

Complex Embeddings for Simple link Prediction
