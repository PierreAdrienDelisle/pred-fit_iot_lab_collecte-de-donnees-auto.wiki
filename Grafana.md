# How to install
You can install grafana via the basic tools of Linux [Official Doc](https://grafana.com/docs/grafana/latest/installation/debian/)
~~~
sudo snap install grafana
~~~
For windows, you can use this [link](https://grafana.com/docs/grafana/latest/installation/windows/)

Once your install is done, you have to start your service (if not already running):
~~~
sudo systemctl start grafana-server
sudo systemctl status grafana-server
~~~

By default the grafana server is running on localhost:3000
Go to that page, by default, one account exist, log: `admin` pass: `admin`

There you can setup your grafana, to put your datasource (InfluxDB) go to _Create your first data source_: 
![grafana](uploads/ce2c0ea28086e089087a7acd93ad5903/grafana.png)

Then choose an InfluxDB datasource, there configure the address of the DB running (by default localhost:8086) and the name of the database you created :
![grafana2](uploads/e04909e816e7a51d39ea1feee47966c6/grafana2.png)

 # How to use

When you have setup your grafana and the DB linked to it, you are ready to make your dashboards and panels.
A typical panel would be to show the global Pressure.

You need first to make a new dashboard where you will put your new panels.
Then create a new panel:
![newpanel](uploads/69fc1250f99e32708e59342ccd229c5a/newpanel.png)

You can make a raw InfluxQL query by cliking on this button.
For example, your query could be like :
~~~
SELECT mean FROM pressure GROUP BY node
~~~


 # Dashboard scheme

You can also import a dashboard scheme we made for m3 nodes.
![grafanaDashboard](uploads/5f32d6dc3dacece2183f6cc54fe41226/grafanaDashboard.png)

To find how to import it : [click here](https://grafana.com/docs/grafana/latest/reference/export_import/)

[DashBoard_Capteurs-1581599379182.json](uploads/c59cc9fe294f17f347a8b1716f22d733/DashBoard_Capteurs-1581599379182.json)