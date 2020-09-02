### Unit file

```bash
# ~/.config/systemd/user/xbanish.service
[Unit]
Description=xbanish
After=home.mount
Requires=home.mount

[Service]
Type=simple
ExecStart=/usr/local/bin/xbanish
Restart=on-failure
StartLimitBurst=10
RestartSec=30

[Install]
WantedBy=multi-user.target
```

### Enable

```bash
systemctl --user enable xbanish
```

### Start

```bash
systemctl --user start xbanish
```