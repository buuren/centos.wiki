<a href="#top"></a>

### chkconfig

If the start script is a LSB-compliant init script (that is, if it provides start, stop and other arguments), you can copy the script to /etc/init.d folder and run (as root):

`chkconfig sshd on`

`chkconfig sshd off`

### run commands on boot

`vi /etc/rc.d/rc.local`

add your command, for examaple:

`/usr/sbin/cntlm -c /etc/cntlm.conf`