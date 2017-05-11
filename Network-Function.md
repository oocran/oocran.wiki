## About

The Network Functions (NF) emulate the behavior of an IT hardware device in software. Virtual Network Functions (VNF) are composed of at least one NF. OOCRAN allows NF storage in a catalog for reproducible VNFs.  

## Steps
On the nav side bar under the Catalog section click on Network Functions. In the next page you can check the available NFs and create new ones, taking into account that the Infrastructure Provider can make available public NFs. On the other hand, NFs created by the Operator will remain private.
![list](http://oocran.dynu.com/assets/nfs/list-0d3ae1a97d31769ce40f6271396144b6d01465a764d1df82450492b461f37264.png)

### Create new Network Function
First of all, click on "Add NF" and the following window will be appear. In this section you can write the name and description of the NF. 
![info](http://oocran.dynu.com/assets/nfs/info-7aa57953dc11bab72566d9ad1d9cd89a4b0d7c325ba797adb28f4c4a2f1c16d5.png)

In the next tab, "Libraries", select and drag the necessary packages in order to run correctly the NF.

**Note**:If the NF works with several Libraries the installation order will be important, so put the Libraries in the corresponding order into the box.  
![libraries](http://oocran.dynu.com/assets/nfs/libraries-69e5562caf9598ba0d7c21271f9e6ad46ac91ad05375629789c45c662f452796.png)

In the last tab you can write an script to configure and run the Network Function correctly.
![function](http://oocran.dynu.com/assets/nfs/function-270987db204a275fc74a230cf48eecbd9030688ba87e41409cc0d56b4999a882.png)

Once all the fields are filled in click on "Create NF".
![add](http://oocran.dynu.com/assets/nfs/add-029d474de04df548337c6e0c7536367eba9bf071df6100420bd94f3bebc090c3.png)

Now, on the NF list, you will see that a new NF was added. For this example, we added the NF as an Operator, therefore the NF will be set as private. In order to check the details of a NF click on its name.

![description](http://oocran.dynu.com/assets/nfs/description-a5d851887c0c14f404412b0a69bf223474a0646d2f277e2fdba6eaa9be850c42.png)

