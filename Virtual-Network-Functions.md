## About
The Network Functions (NFs) will be executed into a Virtual Machine (VM), this VM is common called Virtual Network Function. It is possible to run multiple NF in the same VM but in that case it will be obligatory to assign more computation resources to the VM through the Network Service descriptor. On the creation of the VNF is necessary to indicate the image (OpenStack) or box (Vagrant) which are the OS under the NF will be executed   

## Create a new VNF
The creation of a new VNF is very simple, move to the VNF catalog and click to add. On the pop window you should indicate the name and a few description, then the image/box and the NFs that this VNF will be execute.
![vnf/info](http://oocran.dynu.com/assets/vnf/info-9ce0855084bc1ed9505b1ecbe5cc74b7ad1b7afcfd70e893e6b10098e0959aea.png)
![vnf/image](http://oocran.dynu.com/assets/vnf/vnf-f1ac6e9027d6970819885d0468e22f470a085c0c0f168fc98b2b405d7693ece8.png)

Finally click on "Add" buttom and the VNF definition will be storage on the database.  