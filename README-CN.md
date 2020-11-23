# TorchServe

***

TorchServe 可将PyTorch模型快速简单地挂载为服务端
**如需阅读全部文档，请查看[PyTorch模型服务端文档](https://github.com/Ricardo-GH/serve/blob/master/docs/README.md)**
# TorchServe 结构

***

![TorchServe 结构](https://user-images.githubusercontent.com/880376/83180095-c44cc600-a0d7-11ea-97c1-23abb4cdbe4d.jpg)
## 术语解释：
* **Frontend:**这是TorchServe request/response(请求/响应) 处理组件。Frontend用以处理来自客户端的request/response请求，管理Model的生命周期。
* **Model Workers:** Workers负责在模型上运行实时推理，它们是实时运行的模型实例。
* **Model:** Model 可以是`script_module`(使用[TORCH.JIT.SAVE()](https://pytorch.org/docs/stable/generated/torch.jit.save.html)保存)也可以是`eager_mode_models`。Model可以使用自定义的预处理或后处理方法，也可以使用例如`state_dicts`等Model参数。Model可以从云端存储或本地进行加载。
* **Plugins:**Plugins 可以是在TorchServe启动时进行加载的endpoints、authz/authn(认证类/授权类)或是批处理算法。
* **Model Store:**这是所有可加载模型的存放目录。
# 文档目录
***

* [TorchServe安装](https://github.com/Ricardo-GH/serve#install-torchserve)
* [Windows环境下安装TorchServe](https://github.com/Ricardo-GH/serve/blob/master/docs/torchserve_on_win_native.md)
* [WSL(Windows Subsystem for Linux)环境下安装TorchServe](https://github.com/Ricardo-GH/serve/blob/master/docs/torchserve_on_wsl.md)
* [装载Model](https://github.com/Ricardo-GH/serve#serve-a-model)
* [使用docker快速开始](https://github.com/Ricardo-GH/serve#quick-start-with-docker)
* [开源贡献](https://github.com/Ricardo-GH/serve#contributing)
