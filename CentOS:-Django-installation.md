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



## UWSGI

* Start: `uwsgi --socket :8001 --master --workers 2 --harakiri 30 --disable-logging --daemonize /tmp/daemonize.log --pidfile /tmp/pidfile.txt --vacuum --max-requests 100 --gid 500 --uid 500 --pythonpath /home/vladimir/chea --module chea.wsgi`

### example.conf nginx configuration

# the upstream component nginx needs to connect to
upstream django {
        server 172.28.54.157:8001; # for a web port socket (we'll use this first)
}

# configuration of the server
server {
# the port your site will be served on
        listen 80;

# the domain name used for the test, replace it with your own domain.
        server_name centos.localdomain;

# the default charset
        charset utf-8;

# Set max upload size
        client_max_body_size 100M; # adjust according to your needs

# Django media &amp; static files
        location /media {
                alias /home/vladimir/chea/chea/www_content/media;
                index  index.html index.htm;
        }

        location /static {
                alias /home/vladimir/chea/chea/www_content/static;
                index  index.html index.htm;
        }

# All the other stuff is handled directly by Django
        location / {
                uwsgi_pass django;
                include /home/vladimir/chea/config/uwsgi_params; # the uwsgi_params file you installed
        }
}
