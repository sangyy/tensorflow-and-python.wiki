Welcome to the tensorflow-and-python wiki!
window10 64 系统下  and mac os

conda --version

检测目前安装了哪些环境
conda info --envs


Change your current environment back to the default (base):
  ● Windows: deactivate
  ● Linux, macOS: source deactivate

Check to see if the newly installed program is in this environment:
conda list

python --version


创建环境
conda create --name tensorflow python=3.6.5
进入环境
activate tensorflow 
返回base环境
deactivate
删除环境
conda remove --name tensorflow1 --all

延长等待时间完美解决pip安装程序延迟问题
windows下在cmd中，linux在终端下输入如下命令：
pip --default-timeout=100 install tensorflow


https://conda.io/docs/user-guide/getting-started.html

https://blog.csdn.net/darlingwood2013/article/details/60322258

