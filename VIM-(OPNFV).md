###About
The most common VNF infrastructure use OpenStack as a VIM. In this tutorial we will explain our infrastructure and how to replay it. In order to make this process easier we strongly recommend use OPNFV. [OPNFV](https://www.opnfv.org/) is an open source platform that facilitate the installation of the OpenStack and SDN controller and include interesting plugins for improve the performance and monitor the infrastructure. 
   
###Hardware
| Name      | Num CPUs | RAM  | Storage | Interfaces |
| --------- |:--------:| :---:| :------:| :---------:|
| Front-End | 4        | 8GB  | 220 GB  | 2          |
| Controller| 8        | 8GB  | 120 GB  | 2          |
| Compute 1 | 48       | 32GB | 1 TB    | 2          |
| Compute 2 | 48       | 32GB | 1 TB    | 2          |

###Roles
| Name      | Roles                                 |
| --------- |:-------------------------------------:|
| Front-End | Router, OOCRAN, Apache Server         |
| Controller| OpenStack Controller, ONOS, Telemetry |
| Computes  | OpenStack Compute, CEPH OSD Node      |
 
###Network
The Elements of the infrastructure and the connections between them are described on the next figure:

![alt text](http://oocran.dynu.com/assets/opnfv/network-538c4d12f352e59b5c9c962d735c3b06857049224f20c81017224b1d9997ab8a.png)

The networks of this infrastructure are described on the following table:

| Name       | CIRD             | VLAN      |
| -----------|:----------------:| :--------:|
| PXE        | 192.168.50.0/24  | -         |
| Public     | 192.168.10.0/24  | -         |
| Private    | -                | 1000-1030 |
| Management | 192.168.0.0/24   | 101       |
| Storage    | 192.168.1.0/24   | 102       |
| Admin      | 192.168.111.0/24 | -         |

The IPs and rangs are described with more detail in the following table:

| IP/s              | Use                      | Configuration      |
| ------------------|:------------------------:|:------------------:|
| 10.0.2.0          | Public IP (Ethernet)     | Manual             |
| 192.168.50.2      | Fuel PXE IP              | OPNFV Installation |
| 192.168.10.11     | Fuel GUI                 | OPNFV Installation |
| 192.168.10.1      | Gateway (Public Network) | Manual             |
| 192.168.10.2-10   | USRP IPs                 | Manual             |
| 192.168.10.20-50  | Nodes IPs                | OPNFV              |
| 192.168.10.60-254 | VM floating IPs          | OPNFV              |


###Jumper Installation

###Install Plugins
~~~
ssh root@<ip>
cd /opt/opnfv/
fuel plugins --install <plugin-name>
~~~

###Create Environment 