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

          　
* g $\in G$ : labelを持つ場合は *labeled graph*, 持たない場合、*unlabeled*

  * label を保つ場合、one-hot vector $y \in \{0,1\}^c$ がlabelになる。

  * *unlabeled* である場合とは、割り当てるクラスを事前に知られていない $g$ のことを指す。

* $L$ 個の graph instance については、labeledであり、 $U$ 個のunlabeled な graph instance が存在する状況を想定する。

  * すなわち, $G = G_l \cup G_u$, $|G_l| = L, |G_u| = U$

  　
* $g \in G$ 同士の隣接行列を $\Theta$ とする。

* Figure 1 で言うところの $g_C,g_D$ を、$\Theta$ 及び $G_l$ から推定することが、今回のタスクである。

### 3 METHODOLOGY

#### 3.1 Problem Formulation

 * 以下の2つのloss を同時に最小化する必要がある。

   * 既に知っているgraph instance に対するsupervised loss

   * IC 及び HC 間のdisagreement loss

     * disagreement loss は、IC/HC 間のconsistency を保つ上で必要なloss である。

  　
* 最適化問題として、最小にするべきは

  $$ \min \zeta(G_l) + \zeta(G_u) \tag{1}$$

    * $\zeta(G_l)$ : 

　     

* supervised loss である
