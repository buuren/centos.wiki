### chkconfig

If the start script is a LSB-compliant init script (that is, if it provides start, stop and other arguments), you can copy the script to /etc/init.d folder and run (as root):




<a href="#top"></a>

`vi /etc/rc.d/rc.local`

add your command, for examaple:

`/usr/sbin/cntlm -c /etc/cntlm.conf`