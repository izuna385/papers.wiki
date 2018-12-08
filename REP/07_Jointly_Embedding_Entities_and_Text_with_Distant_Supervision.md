[Jointly Embedding Entities and Text with Distant Supervision](http://aclweb.org/anthology/W18-3026)

submitted ACL2018

[code](github.com/OSU-slatelab/JET)

## Task

* Representation Learning

## Research Question

* link annotation正解データ及び、それを用いたrepresentation alignment 無しで entity representationを得る。

  * 既存のモデルは正解link annotationデータを用いたalignmentを用いている。このannotationを用意しないで良いrepresentationを獲得したい。

  * 既存のモデルはgraph structureやKB entity が持つtyping をrepresentation learning に用いているが、textual feature をフルに用いてはいない。


## Approach  

* surface formを参照ながら、巨大コーパスでrepresentationを学習する。

## memo
* 獲得したrepresentationの評価をMSH-WSD datasetで評価している。

* *surface form* : あるentity を表しうるstringの集合。詳細は[Gathering Alternative Surface Forms for DBpedia Entities](http://ceur-ws.org/Vol-1581/paper2.pdf) などを参照せよ。

written 2018-12-08
