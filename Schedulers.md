## About
In order to improve the usage of the Network Service (NS), OOCRAN provide programmable schedulers. This scheduler allows to modify the cycle of live of the whole NS or just the cycle of live of a group of NVF. Schedulers can run periodically or in a specific hour of the day. At this point OOCRAN allows to start, stop and reconfigure the NVFs.

## Create a new Scheduler for a particular NS
First of all, let's move to Pools->Scenario and click on the "Schedulers" tab. 
Then click on "Add" and fill in the name of the scheduler and if you want a few description of the scheduler.

![info](http://oocran.dynu.com/assets/schedulers/info-f31d2a494664a9fe0068fad74186a0057598e952b03529a544ff9fa26a4a32be.png) 

The next step is to define the scheduler, click on "Details" and complete all the fields.

![details](http://oocran.dynu.com/assets/schedulers/details-5f44df05fb7d81c83a0fba2c7bf26d94443a53cda476dd76e84b947e28865363.png)

You can check if the scheduler was well define on the "Schedulers" tab or just take a look on the Pools-> Scenario.

![list] (http://oocran.dynu.com/assets/schedulers/created-28142a1b1f9f35b928d566672ab764dd5cdb3a670f080236980ffc2b4d19f956.png)

## Create a new Scheduler for NVF/s
Move in Pools->Scenario, once there click on the interested pool. Then click on "Schedulers" tab and "Add". On the first tab "Information" complete the fields.

![vnfinfo](http://oocran.dynu.com/assets/schedulers/infovnf-4097a422eb55692da0bcbeee324dccfc9afb3d7741439d51fb5f6c59fcc16fb2.png)

Then select the NVFs, where this scheduler will apply the changes on the "Elements" tab.

![vnfelement](http://oocran.dynu.com/assets/schedulers/elementsvnf-6f71a63115654ab5b839047ca7783753a3bd53fb0df23e5ff1e1746ed6ef67e2.png)

Finally define the scheduler parameters on the "Action" tab of the form.

![vnfaction](http://oocran.dynu.com/assets/schedulers/actionvnf-b7444f5dd152700dd1db035591e1647bb27da8357b721b638dbbd5b022d0b51a.png)

You can check if the scheduler was well created on the "Schedulers" in the side nav bar.
