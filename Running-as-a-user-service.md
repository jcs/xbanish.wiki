### Unit file

```bash
# ~/.config/systemd/user/xbanish.service
[Unit]
Description=xbanish
After=default.target

[Service]
Type=simple
ExecStart=/usr/local/bin/xbanish
Restart=on-failure
StartLimitBurst=10
RestartSec=30

[Install]
WantedBy=default.target
```

### Enable

```bash
systemctl --user enable xbanish
```

### Start

```bash
systemctl --user start xbanish
```