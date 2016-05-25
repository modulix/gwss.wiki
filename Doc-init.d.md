# gwss:init.d

Copy from sources the service one of available scripts :

```bash
$ cp gwss/etc/init.d/gwss-debian /etc/init.d/gwss
or
$ cp gwss/etc/init.d/gwss-redhat /etc/init.d/gwss
```

After copy, you can update the path of gwss in this file :

     DAEMON=/var/www/bin/gwss.py
or
     gwss=${GWSS-/var/www/bin/gwss.py}

Change if needed.

Add this new service to services to be started by default on boot :
```bash
# update-rc.d gwss enable
```