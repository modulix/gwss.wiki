# gwss Documentation
## Overview
![gwss](http://gwss.modulix.net/static/img/gwss.svg)
## Prerequisites
You need to have python 2.7 minimum, the code is python 3.x compatible.
Used python libs:
### core
* optparse
* gevent
* requests
```bash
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

### Install
```bash
$ git clone https://github.com/modulix/gwss.git
```
#### systemd
```bash
$ cp gwss/etc/systemd/gwss.service /usr/lib/systemd/system/
```

#### init.d
```bash
$ cp gwss/etc/init.d/gwss /etc/init.d/
```

### Setup
First you need to choice the front end you want to use:
* nginx
* apache2 (>= 2.4.5) wit mod_proxy_wstunnel
* standalone (do not use in production)
