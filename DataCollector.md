# How to use ?
Once you have every other piece needed, you can launch the script on your ssh frontend. Here's a quick reminder of what you need:
 - Monitoring profile created on the web UI
 - Compiled firmware put in the right directory
 - A log directory to store your collected data

To begin a data collection, use the following command:

~~~
python3 DataCollector.py [-ratio = 30][-site = lille][-monitorProfile = TestMonitor]
~~~
There are two options available to you. If you want any other change to how the script works, you are going to have to change the base code.

The options are the following:
- ratio: Reserve a certain percentage of the testbed nodes - Ex: If 100 nodes are available, A value of 70 will reserve 70 nodes for your data collection
- site: Specify on which site you want to gather the data - Example: lille
- monitorProfile: the name of the monitor profile you are using

# Architecture
![diagseq](uploads/0ce7b09859974a1adf8574810f5cf567/diagseq.png)

The previous diagram presents the sequence of our experiment. Basically, you have every piece of the experiment on it, with how they interact together.

![diagrammeArchi-v2](uploads/d4b6bcf88826badee2437544063b7d02/diagrammeArchi-v2.png)

This other diagram presents how every piece of the experiment interact together and also, where they are located in real life. 