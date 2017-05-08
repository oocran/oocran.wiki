## About
OOCRAN uses InfluxDB in order to monitor the VNFs. Operators can send samples of the Network Functions to the InfluxDB server to supervise control parameters. After data collection, Operators can visualize the results in multiples graphs and take decisions according to the state of the VNFs.

## InfluxDB 
In order to send samples to the server, InfluxDB has APIs in multiple programming languages, check in [webpage](https://www.influxdata.com/influxdb/) for instructions on how to use it.

## Grafana
There are multiple tools available to plot the influxdb collected data, we have chosen Grafana due to its simplicity, clear interface and easy configuration. You can follow the installation instructions in its [webpage](https://grafana.com/) 

## Example
We provide a simple example to test this functionality. You can find the necessary files in the examples folder in the root path of the project:
- monitor.py: a Python code that collects the computational resources (CPU, RAM, network usage).
- template.json: a Grafana template that shows the results of the collection.

### Steps
- Create a new Library that contains the ```monitor.py``` file, following this [documentation](https://github.com/oocran/oocran/wiki/Libreries).
- Create a new Network Function that uses this Library and configure it to launch at startup, following this [documentation](https://github.com/oocran/oocran/wiki/Network-Function).
- Create a new VNF and install the Network Function, following this [documentation](https://github.com/oocran/oocran/wiki/Virtual-Network-Functions)
- Launch a new Network Service (NS), in the example we will use a UTRAN deployment, following this [documentation]()
- Once the NS is running, check the details of the Network Virtual Function. In this page you can find the database name where the samples are stored.

Now, start the Grafana server using the following command: ```sudo service grafana-server start```. Next, open your browser of choice and navigate to the Grafana server url, normally [www.localhost:3000](http://www.localhost:3000). Log in using ```admin``` for username and password.

![data_source](https://lh3.googleusercontent.com/NXM2qzinHFrdXXxCsvAnbUbKD1vFXYUnaMRh0QI-fheGWJtd7oR8aSt0pTpE_MYLgbr7_y8ny0vKei8=w1366-h644)

Then, create a new data source on grafana and change the name of the database:
![create](https://lh4.googleusercontent.com/FpEJWpVrLtvZRMrpbBnfhodhBjS4szQmeUm86QRKUlt3iPkgNQWTXOWcCXyEcecPalZmsrC4c5rLrDg=w1366-h644)

Next, create a new dashboard and import the template.json file that we provide; click on the name of the data source->import
![import](https://lh3.googleusercontent.com/UPdJ7mJuz3egvg7UwwfEc8IhOe5iu1kOcEJ22Vym51dK2woRYmFhNsmXuT9aG77EJmjtVz8G_t_losY=w1366-h644) 

The last step is to change the name of the input source as in the following image by clicking on the name of the graph->edit
![change](https://lh5.googleusercontent.com/Qkgt4fOK4v835tOB2IOO2jqywVIJUe-vKidRg-P-e1zW9XgYHh5MAPex07l5HM1MOl1F7Zbx9N0aPxE=w1366-h644)

![example](https://lh4.googleusercontent.com/dKqLgmq6WOt14tq5ci87B63v6IDRyjBf79PIR2Ke2BGAt10pd0HTZjX5bZYZy7Dbl1JmUMo_pgsGLcE=w1366-h644) 