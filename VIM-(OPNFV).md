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

###Jumper Installation

###Install Plugins
~~~
ssh root@<ip>
cd /opt/opnfv/
fuel plugins --install <plugin-name>
~~~

###Create Environment 