**About**
In order to improve the usage of the Network Service (NS), OOCRAN provide programmable schedulers. This scheduler allows to modify the cycle of live of the whole NS or just the cycle of live of a group of NVF. Schedulers can run periodically or in a specific hour of the day. At this point OOCRAN allows to start, stop and reconfigure the NVFs.

**Create a new Scheduler for a particular NS**
First of all, let's move to Pools->Scenario and click on the "Schedulers" tab. 

[scheduler/nslist]

Then click on "Add" and fill in the name of the scheduler and if you want a few description of the scheduler.

[scheduler/nsadd] 

The next step is to define the scheduler, click on "Details" and complete all the fields.

[scheduler/nsdetails]

You can check if the scheduler was well define on the "Schedulers" tab or just take a look on the Pools-> Scenario.

[scheduler/nslist]

**Create a new Scheduler for NVF/s**
Move in Pools->Scenario, once there click on the interested pool. Then click on "Schedulers" tab and "Add". On the first tab "Information" complete the fields.

[scheduler/vnfinfo]

Then select the NVFs, where this scheduler will apply the changes on the "Elements" tab.

[scheduler/vnfelement]

Finally define the scheduler parameters on the "Action" tab of the form.

[scheduler/vnfaction]

You can check if the scheduler was well created on the "Schedulers" in the side nav bar.
