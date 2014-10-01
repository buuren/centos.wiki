Task: Must install old version of php with all dependencies (OCI8 support).

Problem: Current Stable PHP 5.5.13, but we need 5.2.10

Solution:


1. Install spell check library:

`yum install apsell`

2. Download and install required PHP packages (http://www.iredmail.org/yum/rpms/5/) in the following order:

`rpm -ihv package.rpm`

Most packages will fail on dependency checks - this is "OK" and expected. Record missing libraries and then install package with (you can fix missing stuff later):

`rpm -ihv --nodeps package.rpm`

> * php-cli-5.2.10-1.el5.centos.x86_64.rpm
> * php-5.2.10-1.el5.centos.x86_64.rpm
> * php-common-5.2.10-1.el5.centos.x86_64.rpm
> * php-devel-5.2.10-1.el5.centos.x86_64.rpm

And then optional packages

> * php-ldap-5.2.10-1.el5.centos.x86_64.rpm
> * php-mbstring-5.2.10-1.el5.centos.x86_64.rpm
> * php-pear-1.8.1-2.el5.centos.noarch.rpm
> * php-xml-5.2.10-1.el5.centos.x86_64.rpm

3. Fix dependency issues:

* ` ln -s libcurl.so.4.1.1 libcurl.so.3`
* ` ln -s libssl.so.1.0.1e libssl.so.6`
* ` ln -s libcrypto.so.1.0.1e libcrypto.so.6`
* ` ln -s liblber-2.4.so.2.5.6 liblber-2.4.so.2`
* ` ln -s liblber-2.4.so.2.5.6 liblber-2.3.so.0`
* ` ln -s libldap_r-2.4.so.2.5.6 libldap-2.3.so.0`


4. Installing OCI8 PHP extension:
* Install SQL instantclient-basic, SDK, devel
* `pear download pecl/oci8`
* `tar xvzf oci8-YOUR_VERSION_HERE`
* `cd oci8-YOUR_VERSION_HERE`
* `./configure --with-oci8=shared,instantclient,/usr/lib/oracle/11.2/client64/lib/`
* `make && make install`
* `setsebool -P httpd_execmem 1`
* `service httpd restart`

http://pecl.php.net/package/oci8