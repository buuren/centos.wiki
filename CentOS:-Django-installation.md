## Requirements
* `cat /etc/redhat-release`
> CentOS release 6.5 (Final)

* `uname -a`
> Linux centos.localdomain 2.6.32-431.17.1.el6.x86_64 #1 SMP Wed May 7 23:32:49 UTC 2014 x86_64 x86_64 x86_64 GNU/Linux

* `python2.7 --version`
> Python 2.7.6

* `pip2.7 --version`
> pip 1.5.6 from /usr/local/lib/python2.7/site-packages (python 2.7)

## Installation

* To-do: run all this stuff as a separate, dedicated django user... 
* `pip2.7 install uwsgi`
* `pip2.7 install pysqlite`
* `pip2.7 install django`
* `mkdir $HOME/django_projects`
* `django-admin.py startproject chea`
* vi $HOME/django_projects/chea/nginx_conf

## Fix missing sqlite headers:
* `yum install libdbi-dbd-sqlite`
* `yum install sqlite-devel`
* `pip2.7 install pysqlite`

## UWSGI

* Start uWSGI server: 

> uwsgi --socket :8001 --master --workers 2 --harakiri 30 --disable-logging --daemonize /tmp/daemonize.log --> > pidfile /tmp/pidfile.txt --vacuum --max-requests 100 --gid 500 --uid 500 **--pythonpath /django/chea** --> module chea.wsgi

## Nginx configuration
* `vi /etc/nginx/nginx.conf
* Comment out `#include /etc/nginx/conf.d/*.conf;`
* Add new line: `include /etc/nginx/sites-enabled/*.conf;`
* `mkdir -p /etc/nginx/sites-enabled/`
* Create symlink: `ln -s /django/chea/configs/nginx_django.conf /etc/nginx/sites-enabled/`
* restart nginx: service nginx restart

https://github.com/buuren/centos/blob/master/nginx_uwsgi.conf