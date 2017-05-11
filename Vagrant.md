## About
For multiples reasons there can be users that do not have access to a cloud platform or that want to test procedures before uploading the Network Service (NS) into a real environment. For these particular users it is possible to run OOCRAN using Vagrant as a virtual machine creator.  

## Features
The features that OOCRAN can offer with Vagrant are:
- Manage the life cycle of the VNF (creation, configuration, execution...).
- Works with multiple Hypervisors: Virtualbox, Docker, libvirt, VMware.
- Create virtual infrastructures as a bridge between VNF and the RRH (USRP) and more.

## Deploy NS on a local environment
This procedure starts when the Infrastructure Provider creates a new Operator. Select Vagrant as the VNFM and the desired Hypervisor in the Operator creation form.
![operators/info_vagrant](http://oocran.dynu.com/assets/operators/info_vagrant-f5ed0cbe565a917a32410a65c3414cf0cde2c518f7e1d01ce9bff2c2e65299b2.png)

Then, click on "Add Operator"

You can check the results in the Operators list.
![add](http://oocran.dynu.com/assets/operators/add-5b7ebb318c1fc2b679136310e3f5dc4431fe0ecae552ff8b4410472a9a979a22.png) 
