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

## memo

* *Causality is expressed by natural language texts and can be identified by linguistic patterns known as causal cues (Chang and Choi 2004).*

* casual relation の元となるキーワードは以下

![CausalCues](./img/CausalCues.png)

* causal cue(上記テーブル)ベースでWebコーパス(10TB)を走査し、有効グラフを作成

![CausalGraph](./img/CausalGraph.png)

## links
[CausalNet repository](https://github.com/cs-zyluo/CausalNet)


written 2019-03-24
