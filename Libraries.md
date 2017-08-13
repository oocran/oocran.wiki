## About

Commonly, Network Function packet software needs extra dependencies in order to run. Moreover, the BBUs need to connect with the RRH using an specific driver. For that reason, OOCRAN allows server-side driver storage and installation into the VNF when needed by the Operators.

## Steps
On the nav side bar under the Catalog section click on Scripts. 
![navside](https://lh6.googleusercontent.com/BluflAIdbE6CcETF78sRRc5tv3629bBjC9g_rlTzaMdYXM5jLKObHI0-5orCIMW4x_26vMEphmeeyQ0=w1366-h644)
In the next page you can check the available scripts and create new ones. Take into account that the Infrastructure Provider can make public scripts available in order to interconnect the VNF with external hardware. On the other hand, the scripts uploaded by the Operator will remain private.
![list](http://oocran.dynu.com/assets/libraries/list-1bd08daf07ddd67c3e690ed95f9a99f139d5b1957ba66ce421dda02b678b6ad6.png)

### Upload a new Library
First of all, click on "Create" and the following window will appear. In this section you can write the name and description of the script. 
![info](http://oocran.dynu.com/assets/libraries/info-65d55ad2b5f4bf81d74e009b97ff0fc23893ae3d92247d39abfb5d294186cbe1.png)

At this point, OOCRAN supports fourth ways to install scripts:
- Script: install dependencies from Ethernet, it can be useful to install source code or OS packages.  
- Direct Input: runs a several bash commands on the VNF.
- File: allows to upload a file that contains an installation script.
- Ansible: allows to upload a file that contains an installation script.

An example is provided in the images below:
![script](http://oocran.dynu.com/assets/libraries/script-ea7924f8ae78a2a8c2e6dd9e7ac3910170aef37cfecbfbfc3981afa474b78da0.png)
![file](http://oocran.dynu.com/assets/libraries/script-ea7924f8ae78a2a8c2e6dd9e7ac3910170aef37cfecbfbfc3981afa474b78da0.png)
 
Once all fields are filled in click on "Add".
![add](http://oocran.dynu.com/assets/libraries/add-94d57ed5b7081cbca0e673d894def9d6660da61c40b1c6550050a78acdc10a52.png)

Now, on the Scripts list, you will see that a new script was added. For this example we added the script as an Operator, therefore the script is set as private. In order to check the details of a script click on its name.

![description](http://oocran.dynu.com/assets/libraries/description-22c119470425060a3168fe80ef3b0da32dac8d8283eb9d16db5af90977f0f4c4.png)

