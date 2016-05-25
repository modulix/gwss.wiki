# gwss:systemd

Copy from sources the service definition file to systemd :

```bash
$ cp gwss/etc/systemd/gwss.service /usr/lib/systemd/system/
```

After copy, you can update the path of gwss in this file :

    ExecStart=/var/www/bin/gwss.py

Change if needed...