Task: Must install old version of php with all dependencies (OCI8 support).

Problem: Current Stable PHP 5.5.13, but we need 5.2.10

Solution:

* `yum install createrepo`
* `mkdir /home/user/repo`
* `chown -R root.root /home/user/repo/`
* `createrepo /home/user/repo/`