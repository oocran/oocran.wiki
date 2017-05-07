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
- Once the NS is running check the details of the Network Virtual Function, in this page you can find the database name where the samples are storage.

Now starts the grafana server using the following command: ```sudo service grafana-server start```. Next open your favorite browser and go to the Grafana server url, normally [www.localhost:3000](http://www.localhost:3000). For the login use ```admin``` for username and password.

![data_source](https://lh3.googleusercontent.com/NXM2qzinHFrdXXxCsvAnbUbKD1vFXYUnaMRh0QI-fheGWJtd7oR8aSt0pTpE_MYLgbr7_y8ny0vKei8=w1366-h644)

Then create a new data source on grafana, change the name of the database:
![create](https://lh4.googleusercontent.com/FpEJWpVrLtvZRMrpbBnfhodhBjS4szQmeUm86QRKUlt3iPkgNQWTXOWcCXyEcecPalZmsrC4c5rLrDg=w1366-h644)

Next create a new a dashboard and import the template.json that we are provide; click on the name of the data source->import
![import](https://lh3.googleusercontent.com/UPdJ7mJuz3egvg7UwwfEc8IhOe5iu1kOcEJ22Vym51dK2woRYmFhNsmXuT9aG77EJmjtVz8G_t_losY=w1366-h644) 

The last steps is change the name of the input source as the following image, click on the name of the graph->edit
![change](https://lh5.googleusercontent.com/Qkgt4fOK4v835tOB2IOO2jqywVIJUe-vKidRg-P-e1zW9XgYHh5MAPex07l5HM1MOl1F7Zbx9N0aPxE=w1366-h644)

![example](https://lh4.googleusercontent.com/dKqLgmq6WOt14tq5ci87B63v6IDRyjBf79PIR2Ke2BGAt10pd0HTZjX5bZYZy7Dbl1JmUMo_pgsGLcE=w1366-h644) 