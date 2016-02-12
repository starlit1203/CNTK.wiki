'Examples'フォルダには、CNTKの利用を始めるためのデモや例があり、Image、Speech、Text、そしてOtherの4つのトピックで構成されています。
個々のフォルダは、それ自体で完結するような例が含まれています。
そして、FF、CNN、RNN、そしてLSTMの4つの異なるnetworkをカバーしています。
それぞれのカテゴリーの更なる例は'Miscellaneous'フォルダにあります。

それぞれのフォルダにはReadmeファイルがあり、Windows、またはLinux上でフォルダ内の例を動かす方法を説明しています。
Philly (https://philly)上の例を動かす方法は、Philly portal wiki上で説明されています。
（Phillyは、Microsoftの製品を走らせるための内部GPUクラスタです。_（訳者注：社内システム？）_）

以下の表に示す例は、CNTKの良い導入となるでしょう。
詳細は、対応するrepositoryフォルダのReadmeを参照してください（表のリンクが利用できます）。

|Folder                   | Domain                                           | Network types   |
|:------------------------|:-------------------------------------------------|:----------------|
|[Other/Simple2d](https://github.com/starlit1203/CNTK/blob/master/Examples/Other/Simple2d/README.md) | Synthetic 2d data | FF (CPU and GPU)
|[Speech/AN4](https://github.com/starlit1203/CNTK/blob/master/Examples/Speech/AN4/README.md) | Speech data (CMU AN4) | FF and LSTM
|[Image/MNIST](https://github.com/starlit1203/CNTK/blob/master/Examples/Image/MNIST/README.md) | Image data (MNIST handwritten digit recognition) | CNN 
|[Text/PennTreebank](https://github.com/starlit1203/CNTK/blob/master/Examples/Text/PennTreebank/README.md) | Text data (penn treebank) | RNN
