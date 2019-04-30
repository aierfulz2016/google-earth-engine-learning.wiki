###  配置GEE Python开发的本地环境

- GEE必须可以访问google，但是国内是不能访问google的。因此需要一个可以全局翻墙的VPN。如果不能全局翻墙无论在Linux还是windows下都会有如下网络连接的错误。【注意】：蓝灯VPN是不能全局翻墙的, 在python中需要设置环境变量。
  `os.environ["HTTP_PROXY"] = "http://" + serive IP + ":" + PROT`
  `os.environ["HTTPS_PROXY"] = "https://" + serive IP + ":" + PROT`

- 搭建好了VPN之后配置GEE Python开发本地环境有3种选择：
   1. [python + PyCharm + Google Earth Engine Python API ](https://github.com/aierfulz2016/google-earth-engine-learning/wiki/PythonInstallGEE)
   2. IPython + Jupyter +  Google Earth Engine Python API 
   3. Docker + Google Cloud SDK
