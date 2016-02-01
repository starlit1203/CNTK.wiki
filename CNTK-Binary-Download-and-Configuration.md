CNTKはWindows/Linux(64bit)環境をサポートします。

我々は、重要な更新があったリリースバージョンのみビルドします。
ユーザーには、より多くの機能を追加し、バグをなくすために、ツールキットのコミュニティに貢献するために開発に参加してほしいと思っています。

#### Windows版
以下の環境でコンパイルされています：

Microsoft Visual Studio 2013, ACML 5.3.1, and gpu versions with CUDA 7.0. 

##### GPU(CUDA)を利用できる場合: 

1. [release page](../releases)からダウンロードし、インストールしたいフォルダへ解凍して下さい。
2. Visual C++ 再頒布パッケージ for Visual Studio 2013がインストールされていない場合は、次のページからインストールしてください：
http://www.microsoft.com/en-us/download/details.aspx?id=40784.
3. GPUについては、CUDAが利用できるGPUに対して最新のNVIDIAのドライバーをインストールしてください。
4. _ビルド版を利用する場合においてはCUDA SDKをインストールする必要がありません。_**（翻訳のレビュー求む）**
5. Microsoft MS-MPI SDKをインストールして下さい。runtimeはこちら：
https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx
6. 環境変数にACML_FMA=0をセットしてください。

##### CPUのみで利用する場合：

1. [release page](../releases)からダウンロードし、インストールしたいフォルダへ解凍して下さい。
2. 環境変数にACML_FMA=0をセットしてください。

以上で、CMTK(cntk.exe)を実行する準備ができました。


### Linux Version:

##### For GPU machine
1. Download and unzip from the [release page](../releases)
2. Download and install CUDA for your Linux distro 
https://developer.nvidia.com/cuda-downloads?sid=742762
3. Install the GPU deployment kit from NVIDIA by going to 
https://developer.nvidia.com/gpu-deployment-kit Download the .run file, make it 
executable and run it.
4. Download and install the latest video driver for your CUDA-enabled GPU: 
http://www.nvidia.com/download/driverResults.aspx/84721/en-us
5. Set your cuda path (you can follow: 
http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-linux/#environment-setup ).
6. Install OpenMPI 1.10.0. Install OpenMPI 1.10.0 
from http://www.open-mpi.org/software/ompi/v1.10/ 
7. Set the environment variable ACML_FMA=0

For CPU-only machine

1. Download and unzip CNTK-20151208-Linux-64bit-ACML5.3.1-cpu-only.tar.gz.
2. Set the environment variable ACML_FMA=0

You are ready to run CNTK (bin/cntk)

### Downloads location

To download the binaries, go to [Releases page](../releases).