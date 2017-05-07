## About
OOCRAN use InfluxDB in order to monitor the VNFs. Operators can send samples of the Network Functions to InfluxDB server in order to monitor some parameters. After the data collection Operators can represent the results in multiples graphs and take decisions according to the state of the VNF.

## InfluxDB 
In order to send samples to the server InfluxDB has APIs in multiples languages, check is [webpage](https://www.influxdata.com/influxdb/) in order to used it.

## Grafana
There multiples tools in order to plot the influxdb collected data, we are choose Grafana for simplicity, clear interface and easy configuration. You can follow the installation instruction from its [webpage](https://grafana.com/) 

## Example
We are provide a simple example for test this functionality. You can found the necessary files on the example folder in the root of the project:
- monitor.py: a python code that collect computation resources (CPU, RAM, network usage).
- template.json: a grafana template that show the results of the collection.

### Steps
- Create a new Library that contain the ```monitor.py``` file, follow this [documentation](https://github.com/oocran/oocran/wiki/Libreries).
- Create a new Network Function that use this Library and configured for launch it at boot, follow this [documentation](https://github.com/oocran/oocran/wiki/Network-Function).
- Create a new VNF and installed the Network Function, follow this [documentation](https://github.com/oocran/oocran/wiki/Virtual-Network-Functions)
- Launch a new Network Service (NS) in this example we will use a UTRAN deployment, following this [documentation]()
- Once the NS is running check the details of the Network Virtual Function.

Now starts the grafana server using the following command: ```sudo service grafana-server start```. Next open your favorite browser and go to the grafana server url, normally [www.localhost:3000](http://www.localhost:3000). For the login use ```admin``` for username and password.  