# Prerequisites
You need to have python 2.7 minimum, the code is python 3.x compatible.
Used python libs:
## core
* argparse
* gevent
* requests
```bash
$ pip install argparse
$ pip install gevent
$ pip install gevent-websocket
$ pip install requests
```
## services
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
