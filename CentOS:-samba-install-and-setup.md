* Install dependencies

`yum install -y samba samba-commons samba-client cups-libs`

* Create directory to share

`mkdir -p /home/sambashare -m 775`

* Create group for samba users

`groupadd sambausers`

* Create and add some members to samba group

`useradd samba1 -G sambausers`

`useradd samba2 -G sambausers`