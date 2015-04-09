`yum -y install gcc gcc-c++ make zlib-devel pcre-devel openssl-devel`

`wget -P /tmp http://nginx.org/download/nginx-1.6.2.tar.gz`

`tar -zxvf /tmp/nginx-1.6.2.tar.gz -C /tmp`

`cd /tmp/nginx-1.6.2`

`vim src/http/ngx_http_header_filter_module.c`

> static char ngx_http_server_string[] = "Server: nginx" CRLF;

> static char ngx_http_server_full_string[] = "Server: " NGINX_VER CRLF;

install some additional libs:

yum install libgd2-xpm libgd2-xpm-dev gd gd-devel php-gd perl-ExtUtils-Embed google-perftools libgoogle-perftools-dev google-perftools google-perftools-devel

useradd -r nginx

configure arguments: --prefix=/usr/local/nginx --sbin-path=/usr/local/sbin/nginx --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/run/nginx.pid --lock-path=/run/lock/subsys/nginx --user=nginx --group=nginx --with-file-aio --with-http_ssl_module --with-http_spdy_module --with-http_realip_module --with-http_addition_module --with-http_xslt_module --with-http_image_filter_module --with-http_geoip_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_random_index_module --with-http_secure_link_module --with-http_degradation_module --with-http_stub_status_module --with-http_perl_module --with-mail --with-mail_ssl_module --with-pcre --with-rtsig_module --with-select_module --with-poll_module --with-google_perftools_module --without-mail_pop3_module --without-mail_smtp_module --without-mail_imap_module --without-http_autoindex_module

`make && make install`+

Check ` /usr/local/sbin/nginx -V`