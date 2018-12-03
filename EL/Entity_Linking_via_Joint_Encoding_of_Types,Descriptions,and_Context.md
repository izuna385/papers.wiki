[Entity Linking via Joint Encoding of Types,Descriptions,and_Context](https://aclanthology.info/papers/D17-1284/d17-1284)

submitted at EMNLP2017


[code](https://nitishgupta.github.io/neural-el/)


## Task
* task はentity linking

## Research Question

* 既存のneural entity linkingモデルは、与えられた（正解リンク付き）データセットを分割しそのデータセットの中で学習させていたり（これはデータセットのoverfitから避けられるべき）、domain-specificな正解リンクアノテーションデータを大量に必要とする。

* これらのモデルは現実の状況に対応しにくい、つまり、新しいエンティティが常に出現している現実に対して、ある限られたデータセット下でtrainしたlinking model は、

  * (A)新entityが出現するたびに正解リンクデータを付与しモデルをretrainしなくてはいけない。

  * (B)まだ今までKBに対応する正解link mentionを与えられていないentity の検出に極めて弱い。




## Approach  

* (A)に対するアプローチ: Entityがmentionされているlocal/Document context,entityのdescription,KB内のentity typing **のencoderを** jointlyに学習させる。（encoderを学習させれば、新entity 正解データが現れるたびにまたモデルをre-trainする必要がない。）

* (B)に対するアプローチ: 学習された上記の各 encoderがすでに存在している状態を考える。KBに新しいentityが追加された場合(descriptionのみ、typingのみ、descriptionとtypingの両方)、descriptionとtypingのどちらかが欠損していれば、欠損に対する　Loss function（図参照）が最適化されるようなembeddingをセットする。これによって得られたembeddingを用いてlinkingを試みる。

----

### memo

* Model

![model](./img/00100.png)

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

  * descriptionとtypingが両方存在する場合、それぞれを各encoderに通して得られたembeddingのsimilarityが高くなるように（つまり、対応する各Loss fnctionを最適化するように）encoderをアップデートする。

written 2018-12-02
