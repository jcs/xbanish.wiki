### Unit file

```bash
# Ensure path for `xbanish` binary matches ExecStart line in unit-file below
which xbanish
```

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
systemctl reload-units
systemctl --user enable xbanish
```

### Start

```bash
systemctl --user start xbanish
```