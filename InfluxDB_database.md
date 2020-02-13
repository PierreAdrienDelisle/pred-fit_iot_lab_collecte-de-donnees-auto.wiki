# How to install

To install InfluxDB, you can do it with many different OS [Official Doc for installing](https://portal.influxdata.com/downloads/). Choose the latest version available for InfluxDB (not beta ones).<br>
Some examples:
 - Linux
~~~
wget https://dl.influxdata.com/influxdb/releases/influxdb_1.7.9_amd64.deb
sudo dpkg -i influxdb_1.7.9_amd64.deb
~~~
Or simply :
~~~
sudo apt-get install influxdb
~~~
 
 - Windows
~~~
https://dl.influxdata.com/influxdb/releases/influxdb-1.7.9_windows_amd64.zip
unzip influxdb-1.7.9_windows_amd64.zip
~~~

# How to use
[Official Doc about InfluxDB 1.7](https://docs.influxdata.com/influxdb/v1.7/introduction/getting-started/)

In order to start influxDB, you can do it via CLI.
First, you need to start the service influxd which is the server hosting the databases : `service influxdb start` or `influxd`.

When your service is running, you can run `influx`, it will open the console for influxDB services.

There you can do whatever you want, you will need to create a database to host the m3 data by doing `CREATE DATABASE dbTest`. <br>
Note : we are creating a DB with the name dbTest because DataCollector is using by default this name but you can change it.

You can then access the data by doing `USE dbTest` and make your SQL requests in it like `SELECT * FROM pressure`
You don't need to create the tables (pressure/light/rssi), they will be created if dataCollector is pushing data and there isn't yet the table associated with.

# Push data

To push m3 nodes data into your DB, you will be using the script _ConnectorDB.py_.
~~~
> python.exe .\ConnectorDB.py -h
usage: ConnectorDB.py [-h] -i INPUT [host] [port] [database]

Connect to an influxDB database, the expected format is like DataCollector :
{rssi: ..., capturedData: ... }

positional arguments:
  host                  The ip adress of the DB, by default localhost
  port                  The port of the DB, by default 8086
  database              The name of the database

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT, --input INPUT
                        Input file name

----
~~~
