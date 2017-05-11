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
![create_env/enviornament](http://oocran.dynu.com/assets/opnfv/create_env/enviornament-39f4a7ac34361a3e4020d8ed9e9b31dfb79f3ce2b524bf46786a3b31b094a15c.png)

Choose a name for the environment.
![create_env/name](http://oocran.dynu.com/assets/opnfv/create_env/name-4bcfb5954f82e4917a55ab383c162c886ddde17239546b5dab3a0f0ac901569f.png)

In Hypervisor we select QEMU-KVM.
![create_env/hypervisor](http://oocran.dynu.com/assets/opnfv/create_env/hypervisor-df01fd9cfb39b362f27e10c5f47a106acbc48560b96906daaac0cf3d28d31392.png)

OpenStack can work with multiple SDN Controllers. We will install ONOS as the SDN Controller using VLAN segmentation. We choose VLAN segmentation because with this option selected we can install Ironic as well.
![create_env/net](http://oocran.dynu.com/assets/opnfv/create_env/net-a6bff64f46843e1a162ad01170232b4f487b63c6a02d2966a3ec5d8f69ec84f2.png)

On the storage back-end, select Ceph like in the image below. 
![create_env/storage](http://oocran.dynu.com/assets/opnfv/create_env/storage-5b9dcac40b6edbf0f29e45676c73d82c83cfc21bfe9e39ede1529a79edc2de41.png)

Then, select the extra services.
![create_env/aditionals](http://oocran.dynu.com/assets/opnfv/create_env/aditional-7d9485a4ba7e0e11a7f5272c3bcb39c2e260f105725d289d251938669319e5b3.png)

Finally, click Next and Finish!

#### Configure Environment 

Once the previous subsections are completed, you can click in the new environment (VIM) and configure it.

Let's start to configure the networks that we described in the network subsection.

![/config_env/public](http://oocran.dynu.com/assets/opnfv/config_env/public-822865202138ff48ef9c8e8a285f5601513681feb79bb1092db42c81a8e4be34.png)

![config_env/sto_mngmt](http://oocran.dynu.com/assets/opnfv/config_env/sto-mngmt-5745389d874a05af56f3757a96c38c033a39fc1fc1b48bd820cc3535c517bab7.png)

![config_env/netron3.png](http://oocran.dynu.com/assets/opnfv/config_env/netron3-3ab05cca32985e3ddb1c3ba1515616f5aa6320d832493700a623d29c07e43e2d.png)

![config_env/netron3-2](http://oocran.dynu.com/assets/opnfv/config_env/netron3-2-406fa73b857845c4ab14f3dfa0387378a2279778d6c42578a47d9aeafe1cfd58.png)

On the other subsection, we must activate some extra features, being careful with the NTP server list (we are assigning a Fuel node). 

![config_env/netron3-3](http://oocran.dynu.com/assets/opnfv/config_env/netron3-3-ad3dee93c244ebbfa8ec1f3fe2a8f49d3e60defe35c8f44b96036dd6fb28be30.png)

![config_env/netron3-4](http://oocran.dynu.com/assets/opnfv/config_env/netron3-4-6283a93f891300ba38f4dee46e8f44fbfb6e956e1dce8c3958ab5cedc5307095.png)

We are not providing Ethernet connectivity to all nodes, therefore they can not download the necessary dependencies. Fuel allows to create a local repository from where the nodes can download the dependencies. Some changes in the repository list are needed.

![config_env/setting-1](http://oocran.dynu.com/assets/opnfv/config_env/setting-1-1e00451fbb4f8a4b622c23794735dac4279e39bd9977be763f931027e8a74ccd.png)

On the storage back-end change the CEPH replies.

![config_env/setting-2](http://oocran.dynu.com/assets/opnfv/config_env/setting-2-c1bae2cce844371fb67715d4d6e6fbf7a7abc3dd4614668de1845664eec51949.png)

Finally, you can activate extra plugins: 

![config_env/setting-3](http://oocran.dynu.com/assets/opnfv/config_env/setting-3-b206f159bb3c43ce45931f6355541127523495bdf87b5a73ab9f2e907374e72d.png)

![config_env/setting-4](http://oocran.dynu.com/assets/opnfv/config_env/setting-4-e5cca1798f037b991dd43bdee6f5013e3e65b15b8d464a0dc2db939ab57ace05.png)

The installation will take around 30 minutes depending on your connection speed.

