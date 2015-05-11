# Installing python 2.7.6 on centos:

### Requirements

`yum install zlib-devel openssl openssl-devel -y`

`yum groupinstall -y 'development tools'`

### Python 2.7 installation

`cd /tmp`

`wget http://www.python.org/ftp/python/2.7.6/Python-2.7.6.tgz`

`tar xvzf Python-2.7.6.tgz`

`cd Python-2.7.6`

`./configure --prefix=/usr/local --with-ssl`

`make && make altinstall`

Test using:

`python2.7`

Should output:

> bash2.0#: python2.7
>
> Python 2.7.6 (default, Jun 11 2014, 16:58:57)
>
> [GCC 4.4.7 20120313 (Red Hat 4.4.7-4)] on linux2
>
> Type "help", "copyright", "credits" or "license" for more information.


## Pip and easy_install installation

`wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py`

`wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py`

Install using **python2.7**

`python2.7 ez_setup.py`

`python2.7 get-pip.py`

Test with:

`pip2.7 --version`

Install virtual environment:

`pip2.7 install virtualenv`


### Installing packages locally (offline)

Download https://bootstrap.pypa.io/get-pip.py

Download pip and setuptools (whl files) and place to some folder /root/pip

cd /root/pip

Install: 

python3.4 get-pip.py --no-index --find-links=.

python2.7 get-pip.py --no-index --find-links=.

Install Virtualenvwrapper:

1) Download virtualenvwrapper wheel file (whl)
2) Download dependencies (tar.gz) for stevedore, pbr, virtualenv-clone, argparse, six, pip (from https://pypi.python.org/pypi)
3) Install via pip2.7 install package.tar.g.z
4) Install all dependencies, then virtualenvwrapper whl
