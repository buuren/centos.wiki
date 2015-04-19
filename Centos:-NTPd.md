`# by default act only as a basic NTP client`

`restrict -4 default nomodify nopeer noquery notrap`

`restrict -6 default nomodify nopeer noquery notrap`

`# allow NTP messages from the loopback address, useful for debugging`

`restrict 127.0.0.1`

`restrict ::1`

`# server(s) we time sync to`

`server 192.0.2.1`

`server 2001:DB8::1`

`server time.example.net`

Change time zone:

`rm /etc/localtime`

`ln -s /usr/share/zoneinfo/Europe/Tallinn /etc/localtime`

