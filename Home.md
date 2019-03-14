aWelcome to the heroku-buildpack-squid wiki!

:memo:

```
$ heroku run bash -a YOUR_HEROKU_APP_NAME
# /app/.apt/etc/squid/squid.conf に必要な情報を追加
# e.g. <HOSTNAME>: example.com, <PORT>: 9293, <USERNAME>: alice, <PASSWORD>: password
$ echo cache_peer <HOSTNAME> parent <PORT> 7 no-query login=<USERNAME>:<PASSWORD> >> /app/.apt/etc/squid/squid.conf
$ echo never_direct allow all >> /app/.apt/etc/squid/squid.conf

# このままだと squid がエラーで起動しないので /app/.apt/etc/squid/squid.conf に設定を追加して回避
$ echo mime_table /app/.apt/usr/share/squid/mime.conf >> /app/.apt/etc/squid/squid.conf
$ echo unlinkd_program /app/.apt/usr/lib/squid/unlinkd >> /app/.apt/etc/squid/squid.conf
$ echo logfile_daemon /app/.apt/usr/lib/squid/log_file_daemon >> /app/.apt/etc/squid/squid.conf
$ echo icon_directory /app/.apt/usr/share/squid/icons >> /app/.apt/etc/squid/squid.conf
$ echo cache_log /app/.apt/var/log/squid/cache.log >> /app/.apt/etc/squid/squid.conf
$ echo access_log daemon:/app/.apt/var/log/squid/access.log squid >> /app/.apt/etc/squid/squid.conf
$ echo pid_filename /app/.apt/var/run/squid.pid >> /app/.apt/etc/squid/squid.conf
$ echo pinger_program /app/.apt/usr/lib/squid/pinger >> /app/.apt/etc/squid/squid.conf
$ tail -n 20 /app/.apt/etc/squid/squid.conf

# squid 起動
$ /app/.apt/usr/sbin/squid -f /app/.apt/etc/squid/squid.conf
```