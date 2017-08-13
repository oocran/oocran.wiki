## About
In this quick tutorial we will show you how to get started and deploy a BBU pool that provides LTE service into specific scenarios. This tutorial assumes that the necessary VNFs are already created and infrastructures provider has at least one scenario, if you are not familiar with the creation of VNF and Scenarios creations check this link [documentation](https://github.com/oocran/OOCRAN/wiki)

**Note**: the necessary files in order to follow along this tutorial are located in the project's examples folder. (OOCRAN/examples)

## Steps
Log in the OOCRAN webpage and click on the "Pools" subsection, then select the scenario where the BBU pool will provide the service. The next step is to create a new Network Service. Click on the "Add Pool", and choose the name and one of the template files that can be found in the examples folder.

The structure of the template is:
~~~
bbu1:
  name: <name>
  ip: <rrh IP>
  vnf: <VNF name>
  bw_dl: <Bandwidth Downlink>
  bw_ul: <Bandiwidth Uplink>
  pt: <maxim Power Transmitted>

bbu2:
  name: bbu2
...
~~~

![get_started/bbu_pool](http://oocran.dynu.com/assets/get_started/bbu_pool-2f710d5ce402cfd267b0d955cdc52d701be874ede83fa329686bc284c52e810c.png)

The final step is to launch the NS by clicking on "Launch". The creation process can take a long time depending on the libraries and if OOCRAN has created a snapshot before. Once the status field become green the BBU pool will be correctly created, you can check the parameters of the pool and each BBU surfing around the tabs.

![get_started/bbupool_frec](http://oocran.dynu.com/assets/get_started/bbupool_frec-972aabbd60518a9310c511a69a0f689fdf9f874f19d1cb1fe23fa652061ed9c6.png)

![get_started/bbupool_list](http://oocran.dynu.com/assets/get_started/bbupool_list-b357376e402b6ab46be9afe8fe7512891fba8cd7be0856b552275bb4ae7ebbd7.png)  