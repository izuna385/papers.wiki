[Semi-Supervised Graph Classification: A Hierarchical Graph Perspective](https://linklink)

submitted at WWW2019

[code/paper](https://arxiv.org/abs/1904.05003)

## Task

* Graph Classification.

## Research Question

* Hierarchical Graph Representation をどう与えるか？

* 一部の unlabeled graph instances に対して、どのようにgraph instance label を付与するか。


## Approach  

* 1 graph instance内でGCN

* 少ないtrain data から

  * SEAL-CI: graph instance level でのclassifier

  * SEAL-AI: hierarchical graph level でのclassifier

  の2つのclassifierを、iterative(semi-supervised) に訓練する。

---
## supplement slide for paper-reading presentation

  * https://speakerdeck.com/izuna385/semi-supervised-graph-classification-a-hierarchical-graph-perspective-www19

## memo

### Abstract

 * Node classification / graph Classification の二つは重要なタスクである。

 * 本研究では、ノード自体がgraph instanceであるという、（現実的には有用な）問題設定を考える。

   * biological network, document collection, ...

   * > in a social network, a group of people with shared interests forms a user group, whereas a number of user groups are interconnected via interactions or common members.

 * Node classification を、Node自体がgraph instance であるという状況下で解く。(上のsocial network がわかり易い例)

 * nodeに付与されるlabelは、現実的な設定では、限られたデータにしか付与されていない。この問題を解決する SEAL-CI/SEAL-AI iterative frameworkを提案する。

   * SEAL-CI: graph instance level でのclassifier

     SEAL-AI: hierarchical graph level でのclassifier

 * SAGE(**S**elf **A**ttentive **G**raph **E**mbedding) の提案

### 1 INTRODUCTION

* Node classification / Graph classification の問題設定について

  * Node Classification

    >  [25] enhances the recommendation precision in LinkedIn by taking advantage of the interaction network

    >  [27] improves the performance of document classification by exploiting the citation network

  * Graph Classification

    > to predict the class label of graphs

* 本論文では、node 自体が graph instance である状況を考える。

  > This leads to a hierarchical graph in which a set ofgraph instances are interconnected via edges.

  ![HierGraphSAGE](/img/HierGraphSAGE.png)

  * Hierarchical Graph は現実的な問題設定であることの裏付け。

    > for example, a social net- work can be modeled as a hierarchical graph, in which a user group is represented by a graph instance and treated as a node in the hierarchical graph, and then a number of user groups are interconnected via interactions or common members

    > a document collection can be modeled as a hierarchical graph, in which a document is regarded as a graph-of-words [26], and then a set of documents are interconnected via the citation relationship.

* Hierarchical Graph 自体が、分類器を作るのには複雑すぎるinputである。

  * これを解決する新しいGraph Embedding method(SAGE) を提案。　

　
* **IC**: Instance-level classifier

  graph instances からembedding を吐き出す。

  1つの graph instances に対して、embedding vector 及び、　class probabilities を吐き出すモデル。

* **HC**: graph embedding vectors 及び、graph instances 同士のconnection を隣接行列として受け取って、全てのグラフに対してclass probabilities を吐き出す。

* 2つのclassifier間のconsistency　が取れるように、HC及びICが学習される。

* 別の問題：

  > the amount of available class labels is usually very small in real-world data.

  * semi-supervised approach によりこれを解決する。

    HCとICをiterative に学習させる。ただし、Hi-confidence であるgraph-label をtraining set とする。(**C**autious **I**teration)(SEAL-CI)

* SEAL-CIを、active learning frameworkへと拡張したSEAL-AIも提案する。この場合、manual annotation されたgraph instances から最もinformative であるものをtraining set として選択する。

### 2 PROBLEM DEFINITION

* 本論文のメインタスクは **Graph Classification** である。

  * > ,which determines the class label of the unlabelded graph instances in $G_u$ from the available class labels in $G_l$ and the hierarchical graph topological structure.

* NOTATIONS

  $O = {o_1,o_2,...o_N}$ : real world entities

  $\phi$ : properties of objects

    * age, gender, etc

      　

  $g$ : graph instance

    * $g$ models the relationships between objects in $O$

    *  $g = (V,A,X)$

      * $V \in O$ : node sets in $O$

      * $|V| = n$

      * $A$ : $n \times n$ adjacent matrix

      * $X$ : $n \times \phi$ : one graph instance feature matrix

        * $X$ includes all node features in $g$  

          　
* $g$ $\in G$ : labelを持つ場合は *labeled graph* $(G_l)$, 持たない場合、*unlabeled* $G_u$

  * label を保つ場合、one-hot vector $y \in \{0,1\}^c$ がlabelになる。

  * *unlabeled* である場合とは、割り当てるクラスを事前に知られていない $g$ のことを指す。

* $L$ 個の graph instance については、labeledであり、 $U$ 個のunlabeled な graph instance が存在する状況を想定する。

  * すなわち, $G = G_l \cup G_u$, $|G_l| = L, |G_u| = U$

  　
* $g_i,g_j \in G$ adjacency matrix $\Theta$

* Figure 1 で言うところの $g_C,g_D$ を、$\Theta$ 及び $G_l$ から推定することが、今回のタスクである。

### 3 METHODOLOGY

#### 3.1 Problem Formulation

 * 以下の2つのloss を同時に最小化する必要がある。

   * 既に知っているgraph instance に対するsupervised loss

   * IC 及び HC 間のdisagreement loss

     * disagreement loss は、IC/HC 間のconsistency を保つ上で必要なloss である。

  　
* 最適化問題として、最小にするべきは

  $$ \min \zeta(G_l) + \zeta(G_u) \tag{1}$$

    * $\zeta(G_l)$ : supervised loss

　　　

* supervised loss である $\zeta(G_l)$ は更に

  $$ \zeta(G_l) = \sum_{g_i \in G_l} (\mathcal{L}(y_i,\psi_i) + \mathcal{L}(y_i, \gamma_i)))$$


* 一方で $\zeta(G_u)$ は IC, HC それぞれの予測に対するKL-divによって定義される。

#### 3.2 Design of Classifiers

* IC(graph Instance Classifier) は graph instance $g_i$ をembeddingに変換した $e_i$ を入力に受け取る。

* HC(graph Hierarchical Classifier) は $g_i$ の集合行列及び、 $g_i$ 同士の隣接行列 $\Theta$ を入力に受け取る。

* NOTATION

  $$e_i, \psi_i = IC(A_i, X_i)$$

  $$E = \{e_i\}_{i=1}^{L+U}, \space\Gamma=\{\gamma_i\}_{i=1}^{L+U}$$

  $$\Gamma = HC(E, \Theta)$$

##### 3.2.1 Discriminative graph Embeddings

* Graph embedding 獲得における3つの問題点

  * Permutation Invarianceについては

    https://github.com/yoheikikuta/paper-reading/issues/6#issuecomment-369275468

  * Size Invariance

  * Node Importance

* self-attentive 機構を用いて、各 $g_i$ に対して embedding $e_i$ を獲得する。

  * $\to$ Graph Attentive networks[18]

* (5)式で表されるように、この論文では2層のネットワーク

  学習されるのは一層目の $W_0$, 二層目の $W_1$

* [17] では、GCN＝Laplacian smoothing operator for node features over graph structures という指摘がある。

* 1 graph instance $g_i$ に対して、(5)式から、GCNを2層噛ませたあとの、 $g_i$ 内の node feature representation matrix $H$ を得る。

* $H$ 自体には、$g_i$ 内のnode importance は加味されていないことに注意する。

* $W_0 \in \phi \times h$

  * $\phi$ : Hierarchical graph 全てのnode が持つ、node feature の次元

  * $h$ : 隠れ層の次元

  * $v$ : 最終的に、Hierarchical Graph 内のnodeあるいは、各 $g_i$ 内 のnode が持つ feature dim

    * GCNを噛ませたあとであることに注意する。

* $S: r \times n$

  * 1つのgraph内の各nodeに対する重み付けを、 $r$ 人の専門家で判断する、という解釈。

    * [18] を読む必要あり。



* $e: r \times v$

  * $g_i$ に対する embedding vector

  * attention は node feature のみに依存し、隣接行列などの構造情報に依存していないことに注意する。

  * self-attention mechanism について再び調べる必要あり。

    self-attentive mechanism  についての分かりやすい図

    https://speakerdeck.com/fhiro/zui-jin-falseshen-ceng-xue-xi-niokeruattentionji-gou-cvtonlpwozhong-xin-ni

* Node importance が各グラフに対して似通ってしまうことのないように、正則化を(8)式によって加える。

  * Frobenius norm of a matrix

#### 3.2.2 Graph-based classification

* Hierarchical Graph に対して再びGCNを二層噛ませる。

  * この時、各 $g_i$ から得られた $e_i$  が　GCN で言うところのnode feature に相当する。

  * 最終的に、Hierarchical Graph 内の各 graph instance に対して、クラス確率行列 $\Gamma$ を得る。


### 3.3 The Proposed SEAL_CI Model

* 現実的な設定では、labeled graph instance は非常に少ない。よって、IC/HC をiterative に学習させる。

  * [20,27]に拠れば、global optimum には到達しないかもしれないが、この方法は有効であると述べられている。

#### 3.3.1

  * Cautious inference in collective classification[20] の案に則り、$t\lambda$ most confident predicted label を用いて $t+1$ step目のtrain を行うとしている。

  * SEAL-Cautious Iteration(CI)

  * $\lambda$ は一回のstep で更新する、unlabeled graph instance の個数


### 3.4 SEAL-AI Model

* active learning について調べる必要あり。

  * Budget?

    * https://www.slideshare.net/kanojikajino/ss-43890991

      p23

      限られた予算の中で、アノテーションを要求し追加学習する、という舞台設定。

   * > In active learning, the choice of candidate generator is a key component.

   * これまでのtrain data によって作られたIC, HCが、別々のpredictionを行うようなサンプルに対して、アノテーションを要求するということ。

### 3.5 Complexity Analysis

  * 結論: node数に対してlinear

## 4 Experiments

  * 1つのgraph instances に対して、$r \times v$ の行列が吐き出されることに注意する。

    $r$ とは？ attentionを付ける専門家の人数次元

### 4.1 Performance of SAGE

  PROTEINS, D&D データによる実験

### 4.2 SEAL-C/AI on Synthetic data

#### 4.2.1 synthetic data generation

  * Cora dataset has 2708 citation papers which are connected by the citation relationships.

  * Cora has 7 classes so we adopt 7 different graph generation algorithms.

  * $\Theta$(how to define adjacency matrix) については、著者にメールして返答待ち。

#### 4.2.2 Visualization

* SAGE にはGCNも含まれる。test data をSAGEに通したあとのgraph instance embedding を可視化している。

#### 4.2.3 Baselines and Metrics

* ()

#### memo

* attention weight matrix

  $W_{s1},W_{s2}$

  は当然ながら、$n$ には非依存

* 何に使うか？

  * Hierarhical graph におけるgraph classification という問題設定自体は、自分のEntity Typing タスクに活かすことは難しそうではある。

  * 実際のEntity typing の舞台設定における半教師学習

  * グラフのnodeをnode情報あるいは、GCNを通したあとのnode情報のみから classification する、というのがこれまでの node classification task

    * これに加えて、2つのclassifier の整合性が取れるような学習を行えば、より良いtype embedding が獲得される可能性がある?

  * Entity Typing Correlation を上手く捉えるのに、GAT は有用

    * Hierarchical graph に釣られてしまった感がある。読む論文のchoiceについては、吟味すべき。

    * この論文ではgraph instance 同士をつなげるのは人と人のconnection であるが、Hierarchical typing の場合、

      * graph instance をどう定義する?

      * graph-graph 間のconnection をどう定義する?

      * graph instance の正解は何?

    という問題がある、よってFine-grained entity typing (Hierarchical annotation 無し) には適用することは難しい...

* 結論: すぐに自分のタスクに適用することは難しいが、こういう舞台設定があるというのに気づけたことは、どこかで活かせれば良い。


---
## 発表の準備に向けた補足資料

* 全部まとめた表がほしい！

  * Fig1 + 2 + 3

  * 全てのNOTATION

* 入出力

* permutation invariance?

* $v$は全てのノードが持つ、**GCNを噛ませたあとの**特徴量次元

  * かませる前は $\phi$

* intractable: 扱いにくい

* SEAL-AI では、最もHCとICのdisagreement loss が高くなってしまうものをtrainにしている。(6行目)

  * SVM　の例を出してあげる。

* GAT の簡単な説明
