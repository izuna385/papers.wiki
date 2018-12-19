[title](https://linklink)

submitted 2018/09


[code](https://linklink)

## Task

* Entity Linking

## Research Question

*gせlobal model* が前提にある。

* 現存するKG内の、他のentityとのrelation(edge)が少ないentityは、似た意味やカテゴリに属するentityであったとしても、coherence判定時に弾かれる可能性がある。

  * 具体例 :

    ![pesudo entity](./img/00112.png)

    * *WWW* の正解entityは *WWW_conference*

    * 何もしない場合、coherence判定時に、より多くのedgeを持つ *World_Wide_Web* がcandidate entityから正解として選択される。

## Approach  

* 大規模Web Corpusを用いて既存entityとminor entity 間に *pesudo entity* を置く。

## memo

* ざっと発想を見るには、*pesudo entity* を用いてKnowledge Graph をdensificationすることにより、他entity と繋がるedge の少ないrare entity をELしやすくしているのではないか、と思える。(2018-12-17)

*

* Model

![model](img/00100.png)
*
written 2018-12-02
