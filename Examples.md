'Examples'フォルダには、CNTKの利用を始めるためのデモや例があり、Image、Speech、Text、そしてOtherの4つのトピックで構成されています。
個々のフォルダは、それ自体で完結するような例が含まれています。
そして、FF、CNN、RNN、そしてLSTMの4つの異なるnetworkをカバーしています。
それぞれのカテゴリーの更なる例は'Miscellaneous'フォルダにあります。

Each folder contains a Readme file that explains how to run the example on Windows and Linux. 
How to run the examples on Philly (https://philly) is explained in the Philly portal wiki 
(Philly is an internal GPU cluster for Microsoft production runs).

The examples shown in the table below provide a good introduction to CNTK.
Please refer to the Readme file in the corresponding repository folder for further details (you can use the links in the table below to get to the corresponding Readme).

|Folder                   | Domain                                           | Network types   |
|:------------------------|:-------------------------------------------------|:----------------|
|[Other/Simple2d](https://github.com/Microsoft/CNTK/blob/master/Examples/Other/Simple2d/README.md) | Synthetic 2d data | FF (CPU and GPU)
|[Speech/AN4](https://github.com/Microsoft/CNTK/blob/master/Examples/Speech/AN4/README.md) | Speech data (CMU AN4) | FF and LSTM
|[Image/MNIST](https://github.com/Microsoft/CNTK/blob/master/Examples/Image/MNIST/README.md) | Image data (MNIST handwritten digit recognition) | CNN 
|[Text/PennTreebank](https://github.com/Microsoft/CNTK/blob/master/Examples/Text/PennTreebank/README.md) | Text data (penn treebank) | RNN
