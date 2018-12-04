[Entity Linking via Joint Encoding of Types,Descriptions,and_Context](https://aclanthology.info/papers/D17-1284/d17-1284)

submitted at EMNLP2017


[code](https://nitishgupta.github.io/neural-el/)


## Task
* task はentity linking

## Research Question

linking 正解trainデータありきのモデルは、KBの実情に対応していない。その具体例として

* KBに常に新entityが追加されれば、その度にre-training の手間が必要(1)

* 正解mentionがtrainデータに無い新entityの検出に極めて弱い(2)

* KBに追加された新entityは、一部の情報を持っていないこともある。(3)

* domain-specificなtrainデータの場合、正解link annotationを用意すること自体が高コスト(4)

## Approach

これらを解決でき、かつ情報が密なentity embedding( ≡ link候補を探す時に用いるembedding) を吐くモデルを提案した。

主役はlinking algorithmではなく、entity embeddingをどう作るか？

そのために

* train時に各要素(local/global context, entity type/description)のencoderを独立させた(for 1,4)

* 要素欠損のあるKB内のentity について、他の情報から欠損した要素を推論する最適化関数を定義することで、欠損に対応するembeddingを推定する機構を提案した。(for2,3)

* 上記の手続きを経て得た各要素(local/global context, entity type/description)のembeddingを統合することで、旧entityにも新entityに対してもdense な表現(entity embedding)を与えるモデルを提案した。

---

### memo

* (A)に対するアプローチ: Entityがmentionされているlocal/Document context,entityのdescription,KB内のentity typing **のencoderを** jointlyに学習させる。（encoderを学習させれば、新entity 正解データが現れるたびにまたモデルをre-trainする必要がない。）

* (B)に対するアプローチ: 学習された上記の各 encoderがすでに存在している状態を考える。KBに新しいentityが追加された場合(descriptionのみ、typingのみ、descriptionとtypingの両方)、descriptionとtypingのどちらかが欠損していれば、欠損に対する　Loss function（図参照）が最適化されるようなembeddingをセットする。これによって得られたembeddingを用いてlinkingを試みる。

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
