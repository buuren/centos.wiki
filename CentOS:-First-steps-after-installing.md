<a href="#top"></a>

### Run in text mode:

`vi /etc/inittab`

look for:

`id:X`

replace X with runlevel:

> Runlevel 0 and 6: halt and reboot the machine, respectively.
>
> Runlevel 1: No services running, only root can login.
>
> runlevel 2: Users can login but no networking.
>
> Runlevel 3: Networking and text-mode.
>
> Runlevel 4: unused.
>
> Runlevel 5: GUI.

### Fix yum connection (temporary, to install CNTLM proxy server):

> proxy=http://host.something:3128

> proxy_username=DOMAIN\user

> proxy_password=password

### Add more mirrors to yum:

`wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm`

`wget http://rpms.famillecollet.com/enterprise/remi-release-6.rpm`

`sudo rpm -Uvh remi-release-6*.rpm epel-release-6*.rpm`

`vim /etc/yum.repos.d/remi.repo`

> [remi]

> ...

> enabled=1

> ...

Enable RPMForge (for CentOs 6 x86-64):

```bash
wget http://packages.sw.be/rpmforge-release/rpmforge-release-0.5.2-2.el6.rf.x86_64.rpm

rpm -Uvh rpmforge-release-0.5.2-2.el6.rf.x86_64.rpm

wget http://dag.wieers.com/rpm/packages/RPM-GPG-KEY.dag.txt

rpm --import RPM-GPG-KEY.dag.txt
```

Installing:

`yum --enablerepo=rpmforge install PACKAGENAME`


### Intall CNTLM proxy

`yum install cntlm`

Gerenate and copy the hash keys:

`cntlm -v -H -c /etc/cntlm.conf`

Edit cntlm config:

`vi /etc/cntlm.conf`

Should be:

> Username        USERNAME

> Domain          DOMAIN

> Proxy           PROXY.SOMETHING.LOCAL:PORT

> NoProxy         localhost, 127.0.*

> PassLM          COPYFROMTERMINAL

> PassNT          COPYFROMTERMINAL

> PassNTLMv2      COPYFROMTERMINAL

> Auth            NTLMv2 #or something else

> Listen          PortGoeshere (usually 3128)


`cntlm -c /etc/cntlm.conf`

If you get errors, check if cntlm is already running:

`ps aux | grep cntlm`

if yes ->` kill -9 PROCESSID`

After cntlm is started, go back to your yum.conf and use http://127.0.0.1:3128 as proxy server (remove user/pass from yum.conf) 


### Enable SSH 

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

###  Fix proxy globally

`vi /etc/profile.d/proxy.sh`


> export http_proxy=http://127.0.0.1:3128

> export ftp_proxy=http://127.0.0.1:3128

> export https_proxy=http://127.0.0.1:3128


### Custom Bash Propmpt 

vi /etc/bashrc

```bash
OUTPUT=$(hostname -I)

ipadd=`echo $OUTPUT`

export PS1='\[\033[0;36m\][\t]\[\033[0;36m\]\[\033[0;31m\]\[\033[0;36m\]\[\033[0;36m\][\[\033[0;32m\]\u\[\033[0;36m\]@\[\033[0;31m\]\h_$ipadd:\[\033[0;36m\]\w\[\033[0;36m\]]\n\[\033[0;32m\]\$ \[\033[0m\]'
```