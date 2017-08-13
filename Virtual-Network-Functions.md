## About
The BBU pools are composed by at least one Virtual Network Function (VNF). Each one is composed by an image, hardware definition and group on installation and configuration scripts. In this tutorial we will show how create a new VNF in order to run into a BBU pool.   

## Create a new VNF
The creation of a new VNF is very simple, move to the VNF catalog and click to "Create". On the pop window you can see five tabs: Information, Hardware, Image, Script and Launch.

On the first tab just choose the VNF name and if you want write some notes about the VNF characteristics on the descriptions. 

![vnf/info](http://oocran.dynu.com/assets/vnf/info-9ce0855084bc1ed9505b1ecbe5cc74b7ad1b7afcfd70e893e6b10098e0959aea.png)

On the Hardware tab, define the characteristics on the VM hardware: number of CPU, RAM and Disc storage.
 
![vnf/hard](http://oocran.dynu.com/assets/vnf/vnf-f1ac6e9027d6970819885d0468e22f470a085c0c0f168fc98b2b405d7693ece8.png)

On the Image tab, you must select first of all the provider. Several options are available (OpenStack, KVM, ...), once you choose the provider a new field will appear. Into that field scroll down and select one Image.   

![vnf/image](http://oocran.dynu.com/assets/vnf/vnf-f1ac6e9027d6970819885d0468e22f470a085c0c0f168fc98b2b405d7693ece8.png)

On the Script tab, drag and drop the scripts that you want to execute on the VNF. 

![vnf/script](http://oocran.dynu.com/assets/vnf/vnf-f1ac6e9027d6970819885d0468e22f470a085c0c0f168fc98b2b405d7693ece8.png)

Finally write the commands that OOCRAN must run once the VNF configuration is done. Some parameters will be fill out by OOCRAN. This commands will be the name of the influxdb name, credentials, frequency assigned and database name. On the following illustration you can check how to write this command.

![vnf/launch](http://oocran.dynu.com/assets/vnf/vnf-f1ac6e9027d6970819885d0468e22f470a085c0c0f168fc98b2b405d7693ece8.png)

Finally click on "Add" buttom and the VNF definition will be storage on the database.  