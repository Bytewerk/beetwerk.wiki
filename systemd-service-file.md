systemd is not recommended. Put this in:
`/etc/systemd/system/beetwerk.service`

```
[Unit]
Description=beetwerk
After=network.target

[Service]
User=beets
ExecStart=/home/beets/beetwerk/beetwerk.sh

# make sure that exiftool is in the PATH! The line below works for arch linux:
# Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/bin:/usr/bin/site_perl:/usr/bin/vendor_perl:/usr/bin/core_perl"

[Install]
WantedBy=default.target
```