Ubuntu 14.04
=========================================

如果不出意外，下述命令就可以完成文档工具在Ubuntu 14.04上面的安装：

::

  sudo apt-get update
  sudo apt-get install python-sphinx python-yaml python-argparse inkscape python-    
  sudo pip install droopy fabric
  sudo apt-get install git
  sudo pip install giza

  git clone https://github.com/tjworks/docs
  python bootstrap.py
  make html