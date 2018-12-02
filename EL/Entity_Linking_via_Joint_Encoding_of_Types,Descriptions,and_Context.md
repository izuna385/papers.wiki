[Entity Linking via Joint Encoding of Types,Descriptions,and_Context](https://aclanthology.info/papers/D17-1284/d17-1284)

submitted at EMNLP2017


[code](https://nitishgupta.github.io/neural-el/)


## Task
* task はentity linking
* hand featureなしでend-to-end でneuralのみ、かつdomain特化でないモデルを作ることが目標
* KBの一部の欠損に対してrobustなモデルを作る。
* new entityが出現した時に、representation re-trainingが必要ないモデルを作る。


## Research Question
* Entityがmentionされているcontext、entityのdescription,KB内のentity typingの３つをentity linkingの手がかりにする。multiple jointly learning自体が新しいということ。

* jointlyに学習させることのメリットは？（単に情報量が多いということ以外で）→ KBのentityの要素の一部が欠損していたとしても、他の情報があればrobustに学習をすすめることが可能である。


## Approach  
* Model

![model](img/00100.png)

* 各情報のencodingは次の通り。

  * mention vector (context内のentityの表現)

    * entity が存在するlocal context: Bi-LSTM

    * Document context : 全entity 語彙次元で、対象ドキュメント内にentity mentionがされていればその部分を1 としてfeed forward に噛ませる。

    * 上記2つをconcat してfeed forwardに噛ませる。これをmention vectorとする。

  * KB内のentity vector

    * entity のdescriptionをWikipedia からCNNで取る。

    * entity がどのtypingに属するかをsigmoidに噛ませて予測する。

    * 表記のLoss関数が小さくなるようにentity typingとentity representation を同時に学習させる。

  * typing vector も用意する。これはtyping word にembedding を与えるだけ

  * train時は、mention vector が正しく属するentity を予測できるようなLoss関数を設定し、context encoderとtyping entity を同時に学習させる。

written 2018-12-02
