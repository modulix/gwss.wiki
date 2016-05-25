# gwss Documentation
## Overview
![gwss](http://gwss.modulix.net/static/img/gwss.svg)
## Prerequisites
You need to have python 2.7 minimum, the code is python 3.x compatible.
Used python libs:
### core
* argparse
* gevent
* requests
```bash
$ pip install argparse
$ pip install gevent
$ pip install gevent-websocket
$ pip install requests
```
### services
The ./service directory contain some examples, to be able run them, you need also to download this modules :
* stats
  * geoIP
  * pygal (with pygal_maps_world)
```bash
$ pip install python-geoip
$ pip install python-geoip-geolite2
$ pip install pygal
$ pip install pygal-maps-world
```
* logger
  * CouchDB
```bash
$ pip install CouchDB
```

## Installation
### Download

* https://github.com/modulix/gwss
```bash
$ git clone https://github.com/modulix/gwss.git
```
### Copy files
You need to choose a bin directory for gwss daemon, here we use /var/www/bin. Applications using this service are, by default in "services" subdirectory but you can change that in config file...
```bash
$ cp -r gwss/bin /var/www/bin
```
Edit /var/www/bin/config.py to update path if needed.

If you want to play with included html pages, you need also to copy content in the nginx server root directory. 
```bash
$ cp -r gwss/public_html /usr/share/nginx/html
```
Update your system services manager to be able to launch gwss as service :
#### systemd
```bash
$ cp gwss/etc/systemd/gwss.service /usr/lib/systemd/system/
```

#### init.d
```bash
$ cp gwss/etc/init.d/gwss /etc/init.d/
```
After copy, don't forget to update path as need in these files.

### Setup
In the same way, you can choice the front end you want to use. You can find some config file in etc directory :
#### nginx
```bash
$ cp gwss/etc/nginx/gwss.conf /etc/nginx/conf.d/
$ cp gwss/etc/nginx/site-gwss.conf /etc/nginx/sites-enabled/
```
#### apache2 (>= 2.4.5) wit mod_proxy_wstunnel
In progress...
