### About
Commonly, VNF infrastructures use OpenStack as a VIM. In this tutorial we will explain our infrastructure and how to reproduce it. In order to ease this process we strongly recommend using OPNFV. [OPNFV](https://www.opnfv.org/) is an open source platform that facilitates the installation of the OpenStack and SDN controllers and includes interesting plugins to improve the performance and monitor the infrastructure.

For the installation we are using [OPNFV colorado](https://www.opnfv.org/software/downloads) version 2.0.

### Requeriments

+ At least one NIC, we recommend to use two.
+ All nodes must activate PXE booting as the first option.  
 
### Hardware
| Name      | Num CPUs | RAM  | Storage | Interfaces |
| --------- |:--------:| :---:| :------:| :---------:|
| Front-End | 4        | 8GB  | 220 GB  | 2          |
| Controller| 8        | 8GB  | 120 GB  | 2          |
| Compute 1 | 48       | 32GB | 1 TB    | 2          |
| Compute 2 | 48       | 32GB | 1 TB    | 2          |

### Roles
| Name      | Roles                                 |
| --------- |:-------------------------------------:|
| Front-End | Router, OOCRAN, Apache Server         |
| Controller| OpenStack Controller, ONOS, Telemetry |
| Computes  | OpenStack Compute, CEPH OSD Node      |
 
### Network
The elements of the infrastructure and the connections between them are described in the next figure:

![network](http://oocran.dynu.com/assets/opnfv/network-538c4d12f352e59b5c9c962d735c3b06857049224f20c81017224b1d9997ab8a.png)

The networks of this infrastructure are described in the following table:

| Name       | CIRD             | VLAN      |
| -----------|:----------------:| :--------:|
| PXE        | 192.168.50.0/24  | -         |
| Public     | 192.168.10.0/24  | -         |
| Private    | -                | 1000-1030 |
| Management | 192.168.0.0/24   | 101       |
| Storage    | 192.168.1.0/24   | 102       |
| Admin      | 192.168.111.0/24 | -         |

The IPs and ranges are described with more detail in the following table:

| IP/s              | Use                      | Configuration      |
| ------------------|:------------------------:|:------------------:|
| 10.0.0.2          | Public IP (Ethernet)     | Manual             |
| 192.168.50.2      | Fuel PXE IP              | OPNFV Installation |
| 192.168.10.11     | Fuel GUI                 | OPNFV Installation |
| 192.168.10.1      | Gateway (Public Network) | Manual             |
| 192.168.10.2-10   | USRP IPs                 | Manual             |
| 192.168.10.20-50  | Nodes IPs                | OPNFV              |
| 192.168.10.60-254 | VM floating IPs          | OPNFV              |

### Jumper Installation
The Jumper is a node where we will install OPNFV. Download the iso image from the [OPNFV webpage](https://www.opnfv.org/software/downloads) and install it. The requeriments are:
+ At least one NIC.
+ At least 50 GB free space in the hard disk drive.

#### Jumper Configuration
Once the infrastructure is mounted, we will install Fuel. On the main view select the first option.  

![iso/main](http://oocran.dynu.com/assets/opnfv/iso/main-845d3ae6fe3292c672edd8fc90175d0efd7b26f75bce51062a939156ad5ba4e4.png)

![iso/principal](http://oocran.dynu.com/assets/opnfv/iso/principal-12495a335d2fef75c89fb9ce088db95c9c1a8583a3897d51d3ee4e6ec6cfe4a1.png)

Then change the password of the Fuel GUI.

![iso/fuel_user](http://oocran.dynu.com/assets/opnfv/iso/fuel_user-e03b52fffd97cceca9c94fa0f480f597fe04c20fb58f3012bfa0c154b8b86e59.png)

In the network tag we will configure the interfaces (PXE, Public). Note: the default gateway for the PXE interface must be black.

![iso/eth0](http://oocran.dynu.com/assets/opnfv/iso/eth0-6eada81077ecec8a99fbf234562fa6b9b7e6285357ebf4b2111d543febb9c9fa.png) 

![iso/eth1](http://oocran.dynu.com/assets/opnfv/iso/eth1-1ddf8c526ac40512f4e9ce6ce09515cedf580792085ff01d87c248821075d71b.png)

In the security tag we will allow SSH access to all networks.

![iso/ssh](http://oocran.dynu.com/assets/opnfv/iso/ssh-109bbc6c6b76cb13d37e7ce1ff5dcc58c694216ea13cfb464877c275cc667b06.png)

In the PXE tag we must select the interface where the PXE will work, in this example eth1.

![iso/pxe](http://oocran.dynu.com/assets/opnfv/iso/pxe-12a379d69057d59b3e6020abfde04124bbbf0c3cee0d4fc83ccaa80979d08a97.png)

Then change the root password.

![iso/pass](http://oocran.dynu.com/assets/opnfv/iso/pass-05006589e4afed65cc4b575b4940e74b74da7d67dd6ff2b8993256233576211a.png)

Finally, save and start the installation.

![iso/finish](http://oocran.dynu.com/assets/opnfv/iso/finish-cbd8832ac6af4fd9c93aa24c9dabede65290bcd29dd6f8417ae73911f9497307.png)

This process will take a lot of time depending on your Ethernet speed. Once the installation is complete a success message will be displayed.

#### Configure and install Plugins
First, connect with the Fuel node. (password: r00tme)
~~~
ssh root@192.168.10.11
~~~
Then, create a local repository where the nodes will download the dependencies. You can avoid this step if you  provide Ethernet connectivity to all nodes.
~~~
fuel-bootstrap build --activate
~~~
Finally, let's install some extra plugins for Fuel, you can download them from this [repository](https://www.fuel-infra.org/plugins/catalog.html).
~~~
cd /opt/opnfv/
fuel plugins --install fuel-plugin-kvm-0.9-0.9.0-1.noarch.rpm
fuel plugins --install fuel-plugin-collectd-ceilometer-0.9-0.9.0-1.noarch.rpm
fuel plugins --install fuel-plugin-ovs-0.9-0.9.0-1.noarch.rpm
fuel plugins --install opendaylight-0.9-0.9.0-1.noarch.rpm
fuel plugins --install onos-0.9-0.9.0-1.noarch.rpm
fuel plugins --install tacker-0.2-0.2.0-1.noarch.rpm
fuel plugins --install bgpvpn-0.9-0.9.0-1.noarch.rpm
~~~

### Provision and Deploy Environment
First, access the Fuel GUI (https://192.168.10.11:8443 in this example) with the username and password "admin".

#### Create Environment
Select new Environment in the main page.
![main](https://lh6.googleusercontent.com/dcrojYkKEKvsxpRvTAW3BGRfF-pJ8exntv5LGpi2oAHQ3kNZjqW-L8UpjiiFrfznCEBJh3mzUu8zlBg=w1366-h644)

Choose a name for the environment.
![name](https://lh5.googleusercontent.com/GCaNf8F0L65f76TYr-I_FUgmGqHXkfFi24hDjmaGXlNik2qfUytHZsnm-84chN4ZFR42LIncwqsqNvY=w1366-h644)

In Hypervisor we select QEMU-KVM.
![compute](https://lh5.googleusercontent.com/a50U1nTZQv9xSYZZdbGZBptue8c0Vbw5S6GygxtJH8Ow_v-OSre1zww_YvAafyeFjIjJy1EQJeQvApo=w1366-h644)

OpenStack can work with multiple SDN Controllers. We will install ONOS as the SDN Controller using VLAN segmentation. We choose VLAN segmentation because with this option selected we can install Ironic as well.
![network](http://oocran.dynu.com/assets/opnfv/create_env/net-a6bff64f46843e1a162ad01170232b4f487b63c6a02d2966a3ec5d8f69ec84f2.png)

On the storage back-end, select Ceph like in the image below. 
![storage](https://lh6.googleusercontent.com/DHWSh1p0VqQDSK6tZuOCKUVY0ijtOfcRJ-2RyGDDZFrB6wbfnbv3GMOPidc-jg2IlmYafs9a2AfFbHQ=w1366-h644)

Then, select the extra services.
![extra services](https://lh6.googleusercontent.com/YmOs2Jg-ch2MpPEs6CM7SsrGUzy9NyoGxOQMTJGB62DnxB7-chxNfcdq0srgRp1yCPlLmrRZYPaNNOE=w1366-h644)

Finally, click Next and Finish!

#### Configure Environment 

Once the previous subsections are completed, you can click in the new environment (VIM) and configure it.

Let's start to configure the networks that we described in the network subsection.

![extra services](https://lh6.googleusercontent.com/IU5bg4c_cVfkT_1kKwB9tLUNjEE4AGR20RgC7FHhPkK6QHsfpDmFCcwP4q911eQ86fEBCN7zbd_NTew=w1366-h644)

![extra services](https://lh3.googleusercontent.com/7oB2dqdX8BlBAMPKHynQzgl23JBBQD3NYGBcAQ3C8MnbMbwCpauXj4UychRi7Sqkl5ma3AUyycZE8s4=w1366-h644)

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/netron3-3ab05cca32985e3ddb1c3ba1515616f5aa6320d832493700a623d29c07e43e2d.png)

![extra services](https://lh5.googleusercontent.com/u774fyQzHNuIPveEIcy9jgmS2Baj9xxSGNLkuNPbHYPEdQLCsnNcoylSq0lIDxDo2dXVadkunRu9xgc=w1366-h644)

On the other subsection, we must activate some extra features, being careful with the NTP server list (we are assigning a Fuel node). 

![extra services](https://lh4.googleusercontent.com/M57kEMUtCpfpfXC5xVqDfgTz5cx1jDPk18IGmTpi44iWfy9x_1KrFW9fZKKm_boIKVBTFhBgBXyeIVE=w1366-h644)

![extra services](https://lh6.googleusercontent.com/214W8Cwcof3D7LTpckUfcX6gtZUqzmrFQqcVi6Qa36aH-LeLjEZpb3mKaX2pj7hNga_3KsvFphkd8FU=w1366-h644)

We are not providing Ethernet connectivity to all nodes, therefore they can not download the necessary dependencies. Fuel allows to create a local repository from where the nodes can download the dependencies. Some changes in the repository list are needed.

![extra services](https://lh3.googleusercontent.com/FI_iw1HcmiSC59wpSObSH5RUnEotMNw26ATHMRv37KZ40DXupyLOg4LxZdTI_bd2JQzpnJzpdZDTbw4=w1366-h644)

On the storage back-end change the CEPH replies.

![extra services](https://lh5.googleusercontent.com/cxML2gaRWXLBXrMADmukIwoTC5Mn10lnvdyjtCij5jcNGk26oEydQJb0RXLmRvp9sABZHl25FFdRoYg=w1366-h644)

Finally, you can activate extra plugins: 

![extra services](https://lh5.googleusercontent.com/7D5VdGbY53emirMWGjBhGTxvnfpGM56j2kspB5VnjfYOqW0GEiQiBQyBjuFYv-kdzzardV7x6jAlyBE=w1366-h644)

![extra services](https://lh6.googleusercontent.com/_JZOvh8DMwUgIRBRIzIJMfJB2wllnSlRiIEmCFPX-XlYfBXuszzdU-mknWzH4X2TtxMCXUFJ-zYbOUc=w1366-h644)

The installation will take around 30 minutes depending on your connection speed.

