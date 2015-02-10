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


Configure NAT:

Copy current eth0 interface configuration:

cp -p /etc/sysconfig/network-scripts/ifcfg-eth0 /etc/sysconfig/network-scripts/ifcfg-eth1

ifcfg-eth1:

`DEVICE=eth1`
`TYPE=Ethernet`
`ONBOOT=yes`
`NM_CONTROLLED=no`
`BOOTPROTO=static`
`IPADDR=192.168.56.10`
`NETMASK=255.255.255.0`
`NETWORK=192.168.65.0`
`BROADCAST=192.168.56.255`

service network restart