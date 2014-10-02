### Working with repos

* Show all repos `yum -v repolist`
* Show all enabled/disabled repos `yum -v repolist enabled/disabled`
* Show all packages available for specific repo `yum --disablerepo="*" --enablerepo="webtatic-el5" list available`
* Add repo: download RPM, install with `rpm -Uvh repo.rpm` or `rpm -Uvh http://pathtorpm.com/rpm.rpm`
* Delete repository: find exact repo name with `rpm -qa | grep repo`, then `yum remove reponame` and after that `yum clean all`. Verify repo is gone with `yum repolist`

"Good" repos:

1.Adding **RPMForge** Repository

* CentOS/RHEL 6, 32 Bit (i686): `rpm -Uvh http://packages.sw.be/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.i686.rpm`
* CentOS/RHEL 6, 64 Bit (x86_64): `rpm -Uvh http://packages.sw.be/rpmforge-release/rpmforge-release-0.5.3-1.el6.rf.x86_64.rpm`
* CentOS/RHEL 5, 32 Bit (i386): `rpm -Uvh http://packages.sw.be/rpmforge-release/rpmforge-release-0.5.3-1.el5.rf.i386.rpm`
* CentOS/RHEL 5, 64 Bit (x86_64): `rpm -Uvh http://packages.sw.be/rpmforge-release/rpmforge-release-0.5.3-1.el5.rf.x86_64.rpm`

2.Adding **EPEL** Repository

* CentOS/RHEL 6, 32 Bit (i386): `rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm`
* CentOS/RHEL 6, 64 Bit x86_64): `rpm -Uvh http://download.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm`
* CentOS/RHEL 5, 32 Bit (i386): `rpm -Uvh http://dl.fedoraproject.org/pub/epel/5/i386/epel-release-5-4.noarch.rpm`
* CentOS/RHEL 5, 64 Bit (x86_64): `rpm -Uvh http://dl.fedoraproject.org/pub/epel/5/x86_64/epel-release-5-4.noarch.rpm`

3.Adding **REMI** Repository

* CentOS/RHEL 6, 32 Bit (i386): `rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm`
* CentOS/RHEL 6, 64 Bit (x86_64): `rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm `
* CentOS/RHEL 5, 32 Bit (i386): `rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-5.rpm`
* CentOS/RHEL 5, 64 Bit (x86_64): `rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-5.rpm`

### Update system:

Update via certain repo:

1) Find all enabled repos

2) `yum update --disablerepo="*" --enablerepo="updates"`