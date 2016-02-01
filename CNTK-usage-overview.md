CNTKを使うには、実行ファイルをダウンロードするか、ソースコードをダウンロードしてビルドする必要があります（[詳細](Setup CNTK on your machine)）。
そして、CNTKによって主に以下の3つのことを行います：
* **Train** - ネットワークを定義し、学習データを利用してモデルに学習させる。
* **Evaluate** - テストデータを利用して学習モデルをテストする。
* **Deploy** - 課題解決のために学習モデルを利用し、新たに得られたデータを分類する。

以下にそれぞれの簡単な概要と、詳細な説明へのリンクを記述します。
加えて、その他に実行できること、たとえば既存モデルの編集や、ノードの出力の書き出しなどについても記述します。
これらの記述は、[[Top-level commands]]のAdvanced Topics sectionに記述されています。

## Training a model using CNTK

To train a model using CNTK you need to provide a configuration file as the first argument when calling the CNTK executable `cntk configFile=yourExp.config` (see also [examples](Simple2d example) for a detailed walk through) 
The following snippet provides an overview of the contents of a configuration file.

    ModelDir = "../Models"
    command = "TIMIT_TrainNDL"
    
    TIMIT_TrainNDL = [
        action = "train"
        deviceId = "auto"
        modelPath = "$ModelDir$/timitModel.dnn"
    
        NDLNetworkBuilder = [...]
        SGD = [...]
        reader = [...]
    ]

The above code snippet defines a command called `TIMIT_TrainNDL` with `action = "train"`. Other supported actions are for example `test` or `write`. The `deviceId` parameter specifies whether to use CPU or GPU. When set to `auto` CNTK picks the best available device. Set it to `-1` to use the CPU or to a value >=0 to use a specific GPU. The `modelPath` defines where to store the intermediate and final trained models. In this example it uses the `ModelDir` variable defined at the beginning of the configuration file.

The three main configuration blocks for training define the network itself and the parameters for the training algorithm and the data reader. 
* Network builder - here you define the topology and the details of the network such as the size and number of layers and the type of nodes. You can use the [[Simple Network Builder]] or the [NDL Network Builder](Network Definition Language (NDL)). Please refer to the corresponding wiki pages for details.
* SGD - this block lets you parameterize the training algorithm (stochastic gradient descent). Options include using momentum, adaptive learning rate, adaptive minibatch size or parallel training. See [[SGD block]] for more details.
* reader - the reader block defines which reader to use and where the corresponding input files are. CNTK provides several data readers for different formats and tasks (see [[Reader block]]).

Finally, the line `command = "TIMIT_TrainNDL"` specifies which of the defined tasks to execute. To execute several tasks consecutively, e.g. training and evaluation, simply add more tasks to the command separated by a colon.

## Evaluating a trained model

TODO

## Using a trained model in your own solution

TODO

**Next steps**
* [[Examples]]
* [[Config file overview]]
* [[Command line parsing rules]]
