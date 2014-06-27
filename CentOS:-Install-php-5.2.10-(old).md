Task: Must install old version of php with all dependencies (OCI8 support).

Problem: Current Stable PHP 5.5.13, but we need 5.2.10

Solution:

* `yum install createrepo`
* `mkdir /home/user/repo`
* `chown -R root.root /home/user/repo/`
* `createrepo /home/user/repo/`


channel.xml
oci
php-5.2.10-1.el5.centos.x86_64.rpm
php-cli-5.2.10-1.el5.centos.x86_64.rpm
php-common-5.2.10-1.el5.centos.x86_64.rpm
php-common-5.2.10-1.el5.remi.i386.rpm
php-devel-5.2.10-1.el5.centos.x86_64.rpm
php-devel-5.2.10-1.el5.centos.x86_64.rpm.1
php-gd-5.2.10-1.el5.remi.x86_64.rpm
php-ldap-5.2.10-1.el5.centos.x86_64.rpm
php-mbstring-5.2.10-1.el5.centos.x86_64.rpm
php-pear-1.8.1-2.el5.centos.noarch.rpm
php-xml-5.2.10-1.el5.centos.x86_64.rpm
php-xml-5.2.10-1.el5.remi.x86_64.rpm
repodata
