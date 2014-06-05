* Install dependencies

`yum install -y samba samba-commons samba-client cups-libs`

* Create directory to share

`mkdir -p /home/sambashare -m 775`

* Create group for samba users

`groupadd sambausers`

* Create and add some members to samba group

`useradd samba1 -G sambausers`

`useradd samba2 -G sambausers`

* Change owner of shared folder to samba users group:

`chgrp -R sambausers /home/sambashare`

* Grant everybody RWX access (note: this is not a security flaw, you can set proper permissions for the share in samba conf)

`chmod -R 777 /home/sambashare`

* SELinux configuration

`chcon -R -t samba_share_t /home/sambashare/`

`semanage fcontext -a -t samba_share_t /home/sambashare/`

`setsebool -P samba_enable_home_dirs on`