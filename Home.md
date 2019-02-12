# TESStractor

[![N|Solid](https://cldup.com/dTxpPi9lDf.thumb.png)](https://nodesource.com/products/nsolid)

[![Build Status](https://travis-ci.org/joemccann/dillinger.svg?branch=master)](https://travis-ci.org/joemccann/dillinger)

Tesstractor is a software designed to read data from TESS photometers (http://tess.stars4all.eu/). It also reads data also from Unihedron SQM-LU photometers.

The data from the TESS photometers can be:
  - Written to a file using the IDA format
  - Sent via MQTT to the STARS4ALL server

In the case of SQM-LU, only the file output is supported. The STARS4ALL server doesn't handle the SQM data at the moment.

## Installation

TESStractor works with Python 3.6 and 3.7.
It could work with previous versions of Python 3 (we haven't tested).

You can install directly from [PyPI](https://pypi.org). We recomend installing in a virtual environment or with the ``--user`` option. Please do not [``sudo pip``](https://pages.charlesreid1.com/dont-sudo-pip/)

```sh
$ pip install tesstractor
```

## Using TESStractor

With tesstractor installed, you can generate a template configuration file with

```sh
$ tesstractor --generate-config > config.ini
```
Edit the file to configure it for your usage. Select the `[photometer]` section corresponding to you device and set `enabled: True`.
You can also remove the section that you are not using.

```ini
[photometer_tess]
model: TESS-R
name: test-tessr1
port: /dev/ttyUSB0
enabled: True
```

Update the `[location]` section. The values here will appear in the data files.

```ini
[location]
contact_name: Sergio Pascual
organization: UCM
locality: Physics building
province: Madrid
country: ES
site: simulated
latitude: -3.6919
longitude: 40.4189
elevation: 650
timezone: 'Europe/Madrid'
timesync: NTP
```

The following section, `[mqtt]` is currently only valid for TESS photometers with USB/Serial connection.
The support for SQM photometers will be added in the future. If you have a supported photometer, contact
Jaime Zamorano <correo@ucm.es> to obtain the value of the password field. Otherwise, keep it disabled.

```ini
[mqtt]
username: tess
password: xxxxxxxxx
hostname: astrix.fis.ucm.es
register_topic: STARS4ALL/register
publish_topic: STARS4ALL/{name}/reading
enabled: False
```

The `[file]` section controls the creation of files in IDA format. You can set here the directory where
the files are created and the `interval` in seconds to register the samples. The program creates one file
per day and rotates the file at local midday. Set `enabled: True` to activate this section.

```ini
[file]
dirname: /var/lib/tesstractor
interval: 300.0
enabled: False
```

If you activate a photometer with `[photometer_]` but leave `[file]` and `[mqtt]` disabled, the program will sample
from the device but the data will not be stored.


### Todos

 - Write tests

License
----

GPLv3+

[//]: # (These are reference links used in the body of this note and get stripped out when the markdown processor does its job. There is no need to format nicely because it shouldn't be seen. Thanks SO - http://stackoverflow.com/questions/4823468/store-comments-in-markdown-syntax)


   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>

