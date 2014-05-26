<a href="#top"></a>

1. Log as root:

`su root`

2. First of all, let's stop Network Manager - we don't need that.

`service NetworkManager stop`

3. Now disable Network Manager in config, so it doesn't start on boot:

`chkconfig NetworkManager off`

4. Enable default network tool, so it will be automatically started on boot

`chkconfig network on`

5. Start default network tool

`service network start`

6. Edit your eth0 config:

`vi /etc/sysconfig/network-scripts/ifcfg-eth0`

We need to have:

NM_CONTROLLED=no

ON_BOOT=yes

Save and close the file

7. Restart network:

`service network restart`

8. Verify your new IP:

`ifconfig eth0`

Done.