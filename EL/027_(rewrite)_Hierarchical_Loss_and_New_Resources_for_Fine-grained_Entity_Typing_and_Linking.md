
* DMLA用であるので、通常のテンプレとは異なる。

* ベースラインとその背景について、もう一度理解する。

[Hierarchical Losses and New Resources for Fine-grained Entity Typing and Linking](https://aclweb.org/anthology/papers/P/P18/P18-1010/)

submitted ACL2018

## Task

* Entity Representation

## Research Question

* もし既存の「良くない」モデルを改良した研究であれば、既存の研究では **何が原因で** 良い精度を出していなかったのか

* 一番根源にあるRQを書く

* 要点を簡潔に


## Approach  

* RQに対応するアプローチと、なぜそのアプローチが有効であるか、なぜそのアプローチを採用したかを書く。

## memo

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

### 3 Model
