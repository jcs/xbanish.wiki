### Unit file

```bash
# ~/.config/systemd/user/xbanish.service
[Unit]
Description=xbanish
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/xbanish
Restart=on-failure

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