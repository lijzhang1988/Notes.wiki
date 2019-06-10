1，需要安装一个系统级应用来创建虚拟环境  
$ sudo pip install virtualenv  # system-wide install  
  
2，创建python虚拟环境  
$ virtualenv --system-site-packages -p python2.7 ./venv  
$ source ./venv/bin/activate # activate virtual env  
(venv) # pip list # show packages installed within the virtual environment  
  
3，推出虚拟环境  
$ deactivate  
  