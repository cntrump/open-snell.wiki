## Debian

Create service `/etc/systemd/system/snell.service`:

```ini
[Unit]
Description=Snell Server
After=network.target
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=www-data
ExecStart=/usr/local/bin/snell-server -c /usr/local/etc/snell-server/config.ini
Restart=on-failure
LimitNOFILE=65536
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

Enable service:

```shell
$ sudo systemctl daemon-reload
$ sudo systemctl enable snell
```

## FreeBSD
