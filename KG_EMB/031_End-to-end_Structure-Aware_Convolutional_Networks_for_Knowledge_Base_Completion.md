[End-to-end Structure-Aware Convolutional Networks for Knowledge Base Completion](https://arxiv.org/pdf/1811.04441.pdf)

submitted at AAAI2019

[code](https://github.com/JD-AI-Research-Silicon-Valley/SACN)

## Task

* KBC

## Research Question

* ConvEが無視している、KBのstructure(edge)情報はKBCに効くか？

## Approach  

* 多relation typeに対応したGCNで、自身のノード情報+relationに応じた周囲のノード情報を(multi-relational)GCNでencodeし、decoder側では $C$ カーネル分 $e_s, e_r$に対し1-DConvで特徴量を生成

## memo

* GCN時、最初は各ノードに対してGaussianからランダムに値が振られる。その後、

$$ dim2 \to dim 3 \to ... dim F^l$$

と、隠れ層を重ねるごとに拡張される。

* 1d conv

  https://qiita.com/niisan-tokyo/items/a94dbd3134219f19cab1

  https://speakerdeck.com/niisantokyo/ci-yuan-die-miip-mihuirutaniyoruyin-sheng-detafalseotoenkoda?slide=65

## Next to read
