### About
The most common VNF infrastructures use OpenStack as a VIM. In this tutorial we will explain our infrastructure and how to reproduce it. In order to make this process easier we strongly recommend using OPNFV. [OPNFV](https://www.opnfv.org/) is an open source platform that facilitates the installation of the OpenStack and SDN controllers and includes interesting plugins to improve the performance and monitor the infrastructure.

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

![alt text](https://lh6.googleusercontent.com/ZJtfpcPTlWrQdpxkZyu4PrMmiXd4v-GxMnxwhiQT_nQEM0clt4tX0PZ9m0BmzhiYws9ioLtoGqa3pJo=w1366-h644)

The networks of this infrastructure are described on the following table:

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
Once the infrastructure is mounted, we will install fuel. On the main view select the first option.  

![alt text](https://lh6.googleusercontent.com/Q0jMxprsNX5Zvn31326l2RTM6OxkUuOwI9oAdCp0PjxZyfp79kzbc0M2qefAgGLmiqq9ZJffCbnOEQA=w1366-h644)

![alt text](https://lh3.googleusercontent.com/RenrsQTQ9pnGFgd0KM5bw2S1Oa4vqRktRsQHHAJ4sEMGx8vcVgLxZXOlx91efpfaWWeDU7Els_qocXk=w1366-h644)

Then change the password of the Fuel GUI.

![alt text](https://lh5.googleusercontent.com/XWxYtpsy_oFCgWrl2GsTiLxqTOEpZexkPnW4DlTI955euClHRSBxLDVrn7KN-6Xu6VmUIyQfuvmmhYw=w1366-h644)

In the network tag we will configure the interfaces (PXE, Public). Note: the default gateway for the PXE interface must be black.

![alt text](https://lh5.googleusercontent.com/fvcw68n9xyUmhvL8cWgDlO4VocybOBgX8BsBMvQJ2KR2m7oFmYh_rLuHL6N4lUIQOaZcteAxMTutc1o=w1366-h644) 

![alt text](https://lh4.googleusercontent.com/zUXPiGt43yXZd0nqIeM0wlDNnsGtiAvNrRSd3jomU10g2pm5sZbySl6uy731mQfiy2oA_YAfo_Hi9rY=w1366-h644)

In the security tag we will allow SSH access to all networks.

![alt text](https://lh3.googleusercontent.com/nMfB8215XbjlvxMbOL8x51HN7jk-jQAZfGkzYx_OWn9xdzI0pJXh9q4_y15c7L0gy_298mqLf0Tr1k0=w1366-h644)

In the PXE tag we must select the interface where the PXE will work, in this example eth1.

![alt text](https://lh4.googleusercontent.com/gyY_RW6c0qcikGiliP_3maFffDdDSGM8ZqMEeL884SySmSqCIETpLHSYcC0DAnXwa_yvlDcv0XYznWA=w1366-h644)

Then change the root password.

![alt text](https://lh4.googleusercontent.com/pyA1oqIVF-AvkB3GFCYHB68H4rGsTBEhlZTXz8nkaYGTqcb5t5Excxrno3SidXv3cZL26a4qcorN1sM=w1366-h644)

Finally, save and start the installation.

![alt text](https://lh3.googleusercontent.com/725cTIwDTdlnVeTrvZ49ktmjmckutrnxhrIa32cpAYO43GIpl0ogu3iStUDcMhhdCAZaymyPSveZTWo=w1366-h644)

This process will take a lot of time depending on your Ethernet speed. Once the installation is complete a success message will be display.

#### Configure and install Plugins
First, connect with the fuel node. (password: r00tme)
~~~
ssh root@192.168.10.11
~~~
Then, create a local repository where the nodes will download the dependencies. You can avoid this step if you  provide Ethernet connectivity to all nodes.
~~~
fuel-bootstrap build --activate
~~~
Finally, let's install some extra plugins for Fuel, you can download it from this [repository](https://www.fuel-infra.org/plugins/catalog.html).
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
First access the Fuel GUI (https://192.168.10.11:8443 in this example) with the user name and password "admin".

#### Create Environment
Select new Environment in the main page.
![main](https://lh6.googleusercontent.com/dcrojYkKEKvsxpRvTAW3BGRfF-pJ8exntv5LGpi2oAHQ3kNZjqW-L8UpjiiFrfznCEBJh3mzUu8zlBg=w1366-h644)

Choose a name for the environment.
![name](https://lh5.googleusercontent.com/GCaNf8F0L65f76TYr-I_FUgmGqHXkfFi24hDjmaGXlNik2qfUytHZsnm-84chN4ZFR42LIncwqsqNvY=w1366-h644)

In hypervisor we select QEMU-KVM.
![compute](https://lh5.googleusercontent.com/a50U1nTZQv9xSYZZdbGZBptue8c0Vbw5S6GygxtJH8Ow_v-OSre1zww_YvAafyeFjIjJy1EQJeQvApo=w1366-h644)

OpenStack can work with multiple SDN Controllers. We will install ONOS as the SDN Controller using VLAN segmentation. We choose VLAN segmentation because with this option selected we can install Ironic as well.
![network](http://oocran.dynu.com/assets/opnfv/create_env/net-a6bff64f46843e1a162ad01170232b4f487b63c6a02d2966a3ec5d8f69ec84f2.png)

On the storage back-end select Ceph like in the image below. 
![storage](http://oocran.dynu.com/assets/opnfv/create_env/storage-5b9dcac40b6edbf0f29e45676c73d82c83cfc21bfe9e39ede1529a79edc2de41.png)

Then select the extra services.
![extra services](http://oocran.dynu.com/assets/opnfv/create_env/aditional-7d9485a4ba7e0e11a7f5272c3bcb39c2e260f105725d289d251938669319e5b3.png)

Finally, click Next and Finish!

#### Configure Environment 

Once the previous subsections are completed, you can click in the new environment (VIM) and configure it.

Let's start to configure the networks that we described in the network subsection.

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/public-822865202138ff48ef9c8e8a285f5601513681feb79bb1092db42c81a8e4be34.png)

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/sto-mngmt-5745389d874a05af56f3757a96c38c033a39fc1fc1b48bd820cc3535c517bab7.png)

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/netron3-3ab05cca32985e3ddb1c3ba1515616f5aa6320d832493700a623d29c07e43e2d.png)

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/netron3-2-406fa73b857845c4ab14f3dfa0387378a2279778d6c42578a47d9aeafe1cfd58.png)

On the other subsection we must activate some extra features, being careful with the NTP server list (we are assigning a Fuel node). 

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/netron3-3-ad3dee93c244ebbfa8ec1f3fe2a8f49d3e60defe35c8f44b96036dd6fb28be30.png)

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/netron3-4-6283a93f891300ba38f4dee46e8f44fbfb6e956e1dce8c3958ab5cedc5307095.png)

We are not providing Ethernet to the nodes, therefore they can not download the necessary dependencies. Fuel allows to create a local repository and make the nodes download the dependencies from this repository. It will be necessary to make some changes on the repository list.

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/setting-1-1e00451fbb4f8a4b622c23794735dac4279e39bd9977be763f931027e8a74ccd.png)

On the storage back-end change the CEPH replies.

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/setting-2-c1bae2cce844371fb67715d4d6e6fbf7a7abc3dd4614668de1845664eec51949.png)

Finally, you can activate extra plugins: 

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/setting-3-b206f159bb3c43ce45931f6355541127523495bdf87b5a73ab9f2e907374e72d.png)

![extra services](http://oocran.dynu.com/assets/opnfv/config_env/setting-4-e5cca1798f037b991dd43bdee6f5013e3e65b15b8d464a0dc2db939ab57ace05.png)

The installation will take around 30 minutes depending on your connection.

