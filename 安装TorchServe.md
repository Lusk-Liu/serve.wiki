1. 安装Java 11

   Ubuntu:

   ```shell
   sudo apt-get install openjdk-11-jdk
   ```

   MacOS: 

   ```shell
   brew tap AdoptOpenJDK/openjdk
   brew cask install adoptopenjdk11
   ```

   安装Python依赖包

* CPU或Cuda 10.2环境：

  ```shell
  pip install -U -r requirements.txt
  ```

* Cuda 10.1环境：

  ```shell
  pip install -U -r requirements_cu101.txt -f https://download.pytorch.org/whl/torch_stable.html
  ```

* 安装`torchseve`和`torch-model-archiver`

  [Conda]([Installation — conda 4.9.1.post8+e5a59643 documentation](https://docs.conda.io/projects/conda/en/latest/user-guide/install/))环境：

  ```shell
  conda install torchserve torch-model-archiver -c pytorch
  ```

  Pip环境：

  ```shell
  pip install torchserve torch-model-archiver
  ```

  **注意**：Conda环境下需要python3.8来运行`TorchServe`

现在你已经可以[使用TorchServe打包和装载模型]()了

#### 安装TorchServe用作开发

如果你计划使用TorchServe进行开发并且想更改其中的源代码，你必须使用源代码安装TorchServe。

如果你在Conda环境中，请停用并退出。在源代码根目录运行以下脚本。

**注意**：这个脚本将会卸载已经安装的`torchserve`和`torch-model-archiver`

基于Debian的系统或MacOS：

```shell
python ./scripts/install_from_src.py
```

如需查看有关`torch-model-archiver`的更多信息，请参阅[细节文档]()