### General information

1. Encrypt traffic in network
2. Minimize software
3. Minimize privileges
4. One network service per partition/filesystem
5. Use SELinux / iptables as much as possible
6. All logs should be exported to separate filesystem. 
7. Never log in as root (use sudo commands defined /etc/sudoers file also can be edited with the "visudo")
8. Keep system up to date (software, bios)

### Physical level: Hardening BIOS

* Disable CD/DVD, External Devices, Floppy Drive boot. 
* Enable BIOS password to prevent unauthorized BIOS changes.

### GRUB password protection

`/sbin/grub-md5-crypt`

`vi /etc/grub.conf`

> password --md5 _passwordhash_

### Advanced File System Partitioning

The idea is to minimize privileges via mount option. 

General tips:

1. File system separation: Use LVMs or partitions as much as possible.
2. Noexec on everything possible
3. Nodev everywhere except **/**and **chroot** partitions
4. Nosuid everywhere except **/**

![LVM structure](https://wiki.itcollege.ee/images/a/ad/Lvm%271.jpg)

| Partition      | FS type    | fstab options                                   | Description      |
|----------------|:----------:|:-----------------------------------------------:|------------------|
| /boot          | ext2       |defaults,nosuid,noexec,nodev 1 2                 | a                |
| /tmp           | tmpfs,ext3 |defaults,noatime,nodev,nosuid,noexec,size=2G 0 0 | a      	   |
| /var           |            |defaults,nosuid 1 2                              | a                |
| /var/log       |            |defaults,nosuid,noexec,nodev 1 2                 | a                |
| /var/log/audit |            |defaults,nosuid,noexec,nodev 1 2      			| a                |
| /var/tmp       |            |defaults,bind,nosuid,noexec,nodev 1 2 			| a                |
| /var/www       |            |defaults,nosuid,nodev 1 2             			| a                |
| /home          |            |defaults,nosuid,nodev,with quotas 1 2 			| a                |
| /sys           |            |defaults 0 0                          			| a                |
| /proc          |            |defaults 0 0                          			| a                |
| /              |            |defaults 1 1                          			| a                |
| /root          |            |   asd                                			| a                |
| /usr           |            |defaults,nodev                        			| asd              |




* /boot defaults,nosuid,noexec,nodev  1 2
* /tmp
* /var (apply restrictive mount options)
* /var/log 
* /var/log/audit
* /var/tmp
* /var/www
* /home
* /sys
* /proc
* /root

Test: mount | grep "on /tmp" Should return a line of /tmp has it's own partition of volume

Encrypt Partitions

https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/4/html/Cluster_Logical_Volume_Manager/LVM_examples.html

Useful commands:

> fdisk -l

> df -mh


### SSHD


#### Setup private/public key-pair for password-less login:

Download: putty and puttygen

run puttygen, click Generate. Move your mouse over the blank area...

Optionally: you can also enter passphrase

Click "Save private key" somewhere on your PC (remember the location)

Copy the ssh-rsa (Public key)

Ssh to server as user. 

`mkdir .ssh`

`vim .ssh/authorized_keys`

Paste the public key

`chmod 700 ~/.ssh`

`chmod 600 ~/.ssh/authorized_keys`

`sudo vim /etc/ssh/sshd_config`

Uncomment: AuthorizedKeysFile      %h/.ssh/authorized_keys

`sudo service sshd restart`

Now setup putty to use the key:

Connection -> Data -> auto-login username

Connection -> SSH -> Auth -> Browse the private key which was saved to PC

Open

If OK - disable password login

`vim /etc/ssh/sshd_config`

> PasswordAuthentication no

`service sshd restart`

Now it is only possible to login to server if you specify private key.

#### Other config changes to increase SSH security

Change port `Port 522`




### Updating Software


### SELinux

yum install policycoreutils setroubleshoot

vi /etc/selinux/config

SELINUX=enforcing

SELINUXTYPE=targeted

semanage port -a -t ssh_port_t -p tcp 1234

reboot



### Sources:

* https://www.nsa.gov/ia/_files/os/redhat/NSA_RHEL_5_GUIDE_v4.2.pdf
* https://www.nsa.gov/ia/_files/factsheets/rhel5-pamphlet-i731.pdf
* http://people.redhat.com/swells/scap-security-guide/RHEL/6/output/rhel6-guide.html