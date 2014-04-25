* Fix yum connection (temporary, to install CNTLM proxy server):

proxy=http://host.something:3128

proxy_username=DOMAIN\user

proxy_password=password

* Add more mirrors to yum:

`wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm`

`wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm`

`sudo rpm -Uvh remi-release-6*.rpm epel-release-6*.rpm`

`vim /etc/yum.repos.d/remi.repo`

> [remi]

> ...

> enabled=1

> ...

* Enable SSH

`yum -y install openssh-server openssh-clients`

`chkconfig sshd on`

`service sshd start`

Check if 22 port is open:

`netstat -tulpn | grep :22`

Firewall configuration.  (allow connections only from 192.168.1.0/24 network

`vi /etc/sysconfig/iptables `

`-A RH-Firewall-1-INPUT -s 192.168.1.0/24 -m state --state NEW -p tcp --dport 22 -j ACCEPT`

Save file and restart:

`service iptables restart`

Edit ssh config:

vi /etc/ssh/sshd_config

> PermitRootLogin no

> AllowUsers username

> Port 522 

`service sshd restart`

* 