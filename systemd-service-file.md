systemd is not recommended.

```
[Unit]
Description=beetwerk
After=network.target

[Service]
User=beets
ExecStart=/home/beets/beetwerk/beetwerk.sh

[Install]
WantedBy=default.target
```