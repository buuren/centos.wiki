Task: Must install old version of php with all dependencies (OCI8 support).

Problem: Current Stable PHP 5.5.13, but we need 5.2.10

Solution:

1. Download and install required packages (http://www.iredmail.org/yum/rpms/5/) in the following order:
`rpm -ihv --nodeps`

> * php-cli-5.2.10-1.el5.centos.x86_64.rpm
> * php-5.2.10-1.el5.centos.x86_64.rpm
> * php-common-5.2.10-1.el5.centos.x86_64.rpm
> * php-devel-5.2.10-1.el5.centos.x86_64.rpm

And then optional packages

> * php-ldap-5.2.10-1.el5.centos.x86_64.rpm
> * php-mbstring-5.2.10-1.el5.centos.x86_64.rpm
> * php-pear-1.8.1-2.el5.centos.noarch.rpm
> * php-xml-5.2.10-1.el5.centos.x86_64.rpm
