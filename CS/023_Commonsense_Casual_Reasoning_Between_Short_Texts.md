[Commonsense Casual Reasoning between Shorts Texts](https://www.aaai.org/ocs/index.php/KR/KR16/paper/view/12818)

submitted AAAI2016


[code](https://github.com/cs-zyluo/CausalNet)

## Task

* Webコーパスを用いたCommonsenseの獲得

## Research Question

* precisionとcoverageの両方を損なわない、常識対/Causal relation pair を獲得する手法が、これまでに存在しない。

  * manualによるデータ獲得(ConceptNet,Havasi 2010)

  * 構文解析、字句情報、意味解析による常識獲得(Rink et al, 2010)では、最初にmanualで用意するtraining dataによって、獲得される常識対が左右される。

  * Gordon,Kozareva,2012ではより深い構文解析により、*event* をまず構文解析により認識し、その後に2つの *event* にcausalな関係があるかを意味解析から判断する。

  * 総じて、上記の方法ではpresicionは高くなるが、coveageが小さくなる

  * 一方、PMI（共起カウント）ベースでは、coverageはともかくノイズにより、precisionが下がる。


## Approach  

* causal relationの目印となるキーワードに注目しつつ、PMIとは別に因果関係の新しい指標を提案した。

  * 因果関係の必要条件と十分条件の両方を加味した新しい評価指標を提案し、これを用いて因果度のコーパス内における相対的な強さを数値化した。

  ![CausalStrength](./img/CausalStrength.png)

  * 順序としては

    * キーワードルールベースで、frequencyで得た重み付きグラフから cause, effect の事前確率を定義 (3),(4),(5)式

    * (3),(4),(5)式から得た値で、 あるペア $i_c,j_e$ に対する必要条件スコアCSnec, 十分条件スコアCSsufを定義

    * (6)式により、その $i_c, j_e$ の結びつき強さ *Causal Strength* を計算


  $\lambda$ はハイパーパラメータ

## memo

* *Causality is expressed by natural language texts and can be identified by linguistic patterns known as causal cues (Chang and Choi 2004).*

* casual relation の元となるキーワードは以下

![CausalCues](./img/CausalCues.png)

* causal cue(上記テーブル)ベースでWebコーパス(10TB)を走査し、有効グラフ(CausalNet)を作成

![CausalGraph](./img/CausalGraph.png)

* CausalNetで得た知識をCOPAタスクで評価

  ![COPAeval](./img/COPAeval.png)

* *Causal Strength* が、あるしきい値を境目に、常識かそうでないかの判定を行えているか？→行えている！ Fig5, Fig6 を参照する


  ![classifier](./img/ikichi_commonsense_classify.png)

## links
[CausalNet repository](https://github.com/cs-zyluo/CausalNet)

## Another Reading
乾研の論文で、上記の論文を引用しており、Causal Strengthをそのまま同じ定義で用いている。

* [Handling Multiword Expressions in Causality Estimation](https://www.aclweb.org/anthology/W17-6937)

  * 同様に、得られた　Cause-Effect pairについてCOPAタスクで評価している。

## Causal Strength
[Inuiら](https://www.aclweb.org/anthology/W17-6937) のまとめが簡潔でわかりやすい。  

written 2019-03-24
