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
![alt text](http://oocran.dynu.com/assets/opnfv/network-538c4d12f352e59b5c9c962d735c3b06857049224f20c81017224b1d9997ab8a.png)

| Name       | CIRD             | VLAN      |
| -----------|:----------------:| :--------:|
| PXE        |192.168.50.0/24   | -         |
| Public     | 192.168.10.0/24  | -         |
| Private    | -                | 1000-1030 |
| Management | 192.168.0.0/24   | 101       |
| Storage    | 192.168.1.0/24   | 102       |
| Admin      | 192.168.111.0/24 | -         |

| IP/s              | Use             |
| ------------------|:---------------:|
| 10.0.2.0          | Public IP       |
| 192.168.50.2      | Fuel PXE IP     |
| 192.168.10.11     | Fuel GUI        |
| 192.168.10.1      | Gateway         |
| 192.168.10.2-10   | USRP Ips        |
| 192.168.10.20-50  | Nodes Ips       |
| 192.168.10.60-254 | VM floating IPs |


###Jumper Installation

###Install Plugins
~~~
ssh root@<ip>
cd /opt/opnfv/
fuel plugins --install <plugin-name>
~~~

###Create Environment 