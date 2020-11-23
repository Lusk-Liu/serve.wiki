# TorchServe



TorchServe 可将PyTorch模型快速简单地挂载为服务端

**如需阅读全部文档，请查看[PyTorch模型服务端文档](https://github.com/Ricardo-GH/serve/blob/master/docs/README.md)**
# TorchServe 结构



![TorchServe 结构](https://user-images.githubusercontent.com/880376/83180095-c44cc600-a0d7-11ea-97c1-23abb4cdbe4d.jpg)
## 术语解释：
* **Frontend:** 这是TorchServe request/response(请求/响应) 处理组件。Frontend用以处理来自客户端的request/response请求，管理Model的生命周期。
* **Model Workers:** Workers负责在模型上运行实时推理，它们是实时运行的模型实例。
* **Model:** Model 可以是`script_module`(使用[TORCH.JIT.SAVE()](https://pytorch.org/docs/stable/generated/torch.jit.save.html)保存)也可以是`eager_mode_models`。Model可以使用自定义的预处理或后处理方法，也可以使用例如`state_dicts`等Model参数。Model可以从云端存储或本地进行加载。
* **Plugins:** Plugins 可以是在TorchServe启动时进行加载的endpoints、authz/authn(认证类/授权类)或是批处理算法。
* **Model Store:** 这是所有可加载模型的存放目录。
# 文档目录


* [TorchServe安装](https://github.com/Ricardo-GH/serve/wiki/README-CN/_edit#torchserve%E5%AE%89%E8%A3%85)
* [Windows环境下安装TorchServe](https://github.com/Ricardo-GH/serve/blob/master/docs/torchserve_on_win_native.md)
* [WSL(Windows Subsystem for Linux)环境下安装TorchServe](https://github.com/Ricardo-GH/serve/blob/master/docs/torchserve_on_wsl.md)
* [装载Model](https://github.com/Ricardo-GH/serve#serve-a-model)
* [使用docker快速开始](https://github.com/Ricardo-GH/serve#quick-start-with-docker)
* [开源贡献](https://github.com/Ricardo-GH/serve#contributing)

# TorchServe安装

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

2. 安装Python依赖包

    CPU或Cuda 10.2环境：

    ```shell
    pip install -U -r requirements.txt
    ```

    Cuda 10.1环境：

    ```shell
    pip install -U -r requirements_cu101.txt -f https://download.pytorch.org/whl/torch_stable.html
    ```

3. 安装`torchseve`和`torch-model-archiver`

    [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/)环境：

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

  如需查看有关 model archiver的更多信息，请参阅[细节文档]()
