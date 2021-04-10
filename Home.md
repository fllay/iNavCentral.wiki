Robot upstart

systemd

service file location

```/lib/systemd/system/agv.service```

service file content

```
# THIS IS A GENERATED FILE, NOT RECOMMENDED TO EDIT.

[Unit]
Description="bringup agv"
After=network.target

[Service]
Type=idle
ExecStart=/usr/sbin/agv-start

[Install]
WantedBy=multi-user.target


```



