## About
For multiples reasons there can be users that do not have access to a cloud platform or that want to test procedures before uploading the Network Service (NS) into a real environment. For these particular users it is possible to run OOCRAN using Vagrant as a virtual machine creator.  

## Features
The features that OOCRAN can offer with Vagrant are:
- Manage the life cycle of the VNF (creation, configuration, execution...).
- Works with multiple Hypervisors: Virtualbox, Docker, libvirt, VMware.
- Create virtual infrastructures as a bridge between VNF and the RRH (USRP) and more.

## Deploy NS on a local environment
This procedure starts when the Infrastructure Provider creates a new Operator. Select Vagrant as the VNFM and the desired Hypervisor in the Operator creation form.
![info](http://oocran.dynu.com/assets/vims/info-7c3c19c6697cbb97f2d2be0ac9d66ecd97319792fdd3ba605b78954c3e213fc5.png)

Then, click on "Add Operator"

You can check the results in the Operators list.
![add](http://oocran.dynu.com/assets/vims/add-09edfced70033a67afa59ed6e22d3af5181dfe8fa31962268533522b8f53d1b0.png) 
