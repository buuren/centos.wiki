### Working with repos

* All repos `yum -v repolist`
* All enabled/disabled repos `yum -v repolist enabled/disabled`
* Show all packages available for specific repo `yum --disablerepo="*" --enablerepo="webtatic-el5" list available`
* Delete repository:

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
