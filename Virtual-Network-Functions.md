## About
The BBU pools are composed by at least one Virtual Network Function (VNF). Each one is composed by an image, hardware definition and group on installation and configuration scripts. In this tutorial we will show how create a new VNF in order to run into a BBU pool.   

## Create a new VNF
The creation of a new VNF is very simple, move to the VNF catalog and click to "Create". On the pop window you can see five tabs: Information, Hardware, Image, Script and Launch.

On the first tab just choose the VNF name and if you want write some notes about the VNF characteristics on the descriptions. 

![vnf/info](http://oocran.dynu.com/assets/vnf/info-b9f20bcd092fc81d95e92e37f082259a54e9175457aadbad7a5af8f1d413ed99.png)

On the Hardware tab, define the characteristics on the VM hardware: number of CPU, RAM and Disc storage.
 
![vnf/hard](http://oocran.dynu.com/assets/vnf/hardware-95c4f4916a4d0782abaded510bee71cba7f62a12541cbe5133b20a805f51b0d5.png)

On the Image tab, you must select first of all the provider. Several options are available (OpenStack, KVM, ...), once you choose the provider a new field will appear. Into that field scroll down and select one Image.   

![vnf/image](http://oocran.dynu.com/assets/vnf/image-febf3b26bd555cb93cdb7d40801b1a433880c46bf4287e311d4c089a81ff29c7.png)

On the Script tab, drag and drop the scripts that you want to execute on the VNF. 

![vnf/script](http://oocran.dynu.com/assets/vnf/scripts-d61f7429be22fd6757d18ee9346804627651afe9b9b51cc78f7a80175c8cc94b.png)

Finally write the commands that OOCRAN must run once the VNF configuration is done. Some parameters will be fill out by OOCRAN. This commands will be the name of the influxdb name, credentials, frequency assigned and database name. On the following illustration you can check how to write this command.

![vnf/launch](http://oocran.dynu.com/assets/vnf/launch-28011e9870d719a65c56922df57e98cb4e2948cc9c622fcc6d434e5b11f69f12.png)

Finally click on "Add" buttom and the VNF definition will be storage on the database.  