## About
OOCRAN uses InfluxDB in order to monitor the VNFs parameters. Operators can send samples of the Network Functions process to the InfluxDB server to supervise control parameters. After data collection, Operators can visualize the results in multiples graphs and take decisions according to the state of the network.

## InfluxDB 
In order to send samples to the server, InfluxDB has APIs in multiple programming languages, check in [webpage](https://www.influxdata.com/influxdb/) for instructions on how to use it.

## Grafana
There are multiple tools available to plot the Influxdb collected data, we have chosen Grafana due to its simplicity, clear interface and easy configuration. You can follow the installation instructions in its [webpage](https://grafana.com/) 

## Example
We provide a simple example to test this functionality. You can find the necessary files in the examples folder in the root path of the project:
- monitor.py: a Python code that collects the computational resources (CPU, RAM, network usage).
- template.json: a Grafana template that shows the results of the collection.

### Steps
- Create a new script that contains the ```monitor.py``` file, following this [documentation](https://github.com/oocran/oocran/wiki/Libreries).
- Create a new VNF and upload the monitor.py file, following this [documentation](https://github.com/oocran/oocran/wiki/Virtual-Network-Functions)
- Launch a new Network Service (NS), in the example we will use a BBU pool composed by one VNF, following this [documentation](https://github.com/oocran/oocran/wiki/BBU-Pool)
- Once the NS is running, check the details of the Network Virtual Function. In this page you can find the database name where the samples are stored.

Now, start the Grafana server using the following command: ```sudo service grafana-server start```. Next, open your browser of choice and navigate to the Grafana server url, normally [www.localhost:3000](http://www.localhost:3000). Log in using ```admin``` for username and password.

![data_source](http://oocran.dynu.com/assets/grafana/data_source-bdd3a3090a367edbaf5adc0f028902f0e27aa0e5638fe5959bcb29157bd087d9.png)

Then, create a new data source on grafana and change the parameters according to the informations of the VNF. You can check this infomation on the Pools->Scenario and clicking on the in use pool:

![create](http://oocran.dynu.com/assets/grafana/create-e02bf8aac999d95cebed72fd19ec33eda19cef19f0259199d6768b44b1ce9850.png)

Next, create a new dashboard and import the template.json file that we provide; click on the name of the data source->import

![import](http://oocran.dynu.com/assets/grafana/import-1ce834a385bb7a0d98296c212601f80a15bf90498fc97d455f5e79d9707a55e9.png) 

The last step is to change the name of the input source as in the following image by clicking on the name of the graph->edit

![change](http://oocran.dynu.com/assets/grafana/change-95cee5a9cde64df8f76360a9b4e7f2d69cd9317f6428c12a42aad6f6fb3a4c93.png)

![example](http://oocran.dynu.com/assets/grafana/example-304ba6a51ba811124e86736c4845ddc1327277cfb6cc33ad7a1390833e1958ee.png) 