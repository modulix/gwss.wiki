# gwss Documentation
## Overview
![gwss](http://gwss.modulix.net/static/img/gwss.svg)
## Prerequisites

First you need to check the [prerequesites dedicated page](Doc-Prerequesites) to see if you can run gwss on your system.

## Installation
### Download
Download the project on the web server, get archive or directly clone :
```bash
$ git clone https://github.com/modulix/gwss.git
```
### Copy files
You need to choose a bin directory for gwss daemon, here we use /var/www/bin. Applications using this service are, by default in "services" subdirectory but you can change that in config file...
```bash
$ cp -r gwss/bin /var/www/bin
```
If you want to play with included html pages, you need also to copy content in the nginx server root directory. 
```bash
$ cp -r gwss/public_html /usr/share/nginx/html
```
## Setup
To setup you server, you need to follow this : 
* Setup your front end : [nginx](Doc-nginx) or [apache](Doc-apache)
* Setup your system services manager [systemd](Doc-systemd) or [init.d](Doc-init.d)
* Setup gwss, create working directories, update path...
* Setup [services](Doc-services), for example if you want to use gwss logger you will need to setup [CouchDB](Doc-couchdb) 

## Start/Stop
### init.d
```bash
$ /etc/init.d/gwss start
$ /etc/init.d/gwss stop
```
### systemd
```bash
$ systemctl gwss start
$ systemctl gwss stop
```
