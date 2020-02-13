# Repository environnement

You need first to connect to your SSH Frontend.
If you haven't configure it already, you can find [here](https://www.iot-lab.info/tutorials/ssh-access/) how to make it.
Then you just need to clone the repo anywhere you want on your frontend.

What would you find in the repo ?

rapport contains documentation we made about the project. It includes a state of the art, choices made, ... The document is in latex and in french.

 Scripts that contains everything you need for DataCollector to be working 
 - firmwares folder contains the firmware we developped "firmware-5donnees-iotlab-m3"
 - ConnectorDB.py aim to push json data into an InfluxDB database.
 - DataCollector.py, the core of the project, submit experiment and collect it
 - addLogs.py, a little script that will take every file in repo/Scripts/log/ and push it into the DB.
 - crontab_example.txt an example for crontab configuration.
 

# Setup crontab

- What is crontab ? 
It is a linux daemon that enables to schedule tasks according to a time pattern. [Official Doc](https://doc.ubuntu-fr.org/cron)

 -  How should I use it ?
You need to setup the cron task for your account by doing :
~~~
 crontab -e
~~~
Then you can edit your cron task.
An example is given for dataCollector in crontab_example.txt

crontab_example.txt :
~~~
# Edit this file to introduce tasks to be run by cron.
# 
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
# 
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').# 
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
# 
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
# 
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
# 
# For more information see the manual pages of crontab(5) and cron(8)
# 
# m h  dom mon dow   command
PATH=/sbin:/bin:/usr/sbin:/usr/local/sbin:/usr/local/bin:/usr/bin
*/30 * * * * python ~/pred-fit_iot_lab_collecte-de-donnees-auto/Scripts/DataCollector.py 70 lille
~~~
In the example, there are only two lines to setup cron.
The first one (_PATH=/sbin:/bin ..._) is providing cron an environnement where it will find ressources. For example, here we need to have 'python' to launch the script and can be found in the PATH we putted.
The second one is the command line you want to execute.
 - First, you have what defines the task schedule (_*/30 * * * *_). Here the task is setup to execute DataCollector every 30 mins. [A link that enables to make cron jobs easier](https://crontab.guru/)
 - Second, you have the task itself (_python ~/pred-fit_iot_lab_collecte-de-donnees-auto/Scripts/DataCollector.py 70 lille_) , here we execute Datacollector with python and for a ratio of 70 percent on Lille.

# Firmware
In this experiment, we advice you to use "firmware-5donnees-iotlab-m3" - Which gathers five values of each data we need: Light and Pressure. The firmware was developped using Contiki, and the basecode is fairly simple to understand.

If you want to gather other data, or make another type of experiment, you can easily make your own firmware by changing the code.

Once you have a basecode for your firmware, you will need to compile it. In order to perform this task, you can check the FIT IoT lab tutorial : https://www.iot-lab.info/tutorials/contiki-compilation/
