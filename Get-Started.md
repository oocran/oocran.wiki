## About
In this quick tutorial we will show you how to get started with the OOCRAN project and explain how to:
+ Associate a VIM
+ Create a new Operator
+ Define a new Scenario
+ Create a VNF
+ Create a BBU pool
+ Launch a BBU pool

**Note**: the necessary files in order to follow along this tutorial are located on the project's root folder. (OOCRAN/examples)

## Steps
First of all, you need to have OOCRAN installed. If you have not installed it yet please check this [tutorial](https://github.com/oocran/oocran/wiki/Installation).

Once OOCRAN is installed go to your browser of choice and navigate to the following url http://localhost:8000.

![alt text](http://oocran.dynu.com/assets/get_started/login-a93cf6699e7595b2ea418bd0b3a8264ae9de94f601f21e2e1980eb7d9de754a3.png)

### Associate a VIM

First, we need to indicate at least one VIM. You can do it on the VIM tag and click on "Create VIM". Fill out the information and credentials fields.

![alt text](http://oocran.dynu.com/assets/get_started/vim_info-f1811ba121bcfd25daaae49b48efa1b42c171312fcc287588bca61a06bfbc635.png)

![alt text](http://oocran.dynu.com/assets/get_started/vim_crede-5506c177aecba9685856cf4d176b48c080356f352351f0cb6959c94ba845c87e.png)

![alt text](http://oocran.dynu.com/assets/get_started/vim_index-6e28008090e9be1d3a1d691114a86a0fa352b6cf3e4c4bff6528feadb3696ca2.png)

### Create Operator

The next step is to create a new operator. You can do it on the operator tag.

![alt text](http://oocran.dynu.com/assets/get_started/create_operator-ea628fd18c85970c4e30ee14de863e431e8681ab8037bdb6279d5c23f9eae217.png)

### Scenario definition

An Operator can create NVFIs that provide wireless service into an specific scenario. These scenarios are provided by the Infrastructure Provider (RRH allocation area). Therefore, the next step is to provide an scenario for the operators. You can do it on the scenarios tag. In the project (OOCRAN/examples/scenarios/eetac.yaml) you will find an example.

![alt text](http://oocran.dynu.com/assets/get_started/scenario_creation-c95916b2114f26d8c6096a2c03803fc86fe88f254682cc1d763937c4e28bf892.png)

Once the scenario is already created you can click on it to check the RRH allocations and the available bands.

![alt text](http://oocran.dynu.com/assets/get_started/rrh_allocation-4af29552ed6f10c4895c96be3eb3e3e4d7f70d6a2685dc5530a782efbfcdfb80.png)

![alt text](http://oocran.dynu.com/assets/get_started/rrhs_bands-0997d30abc5e410ddf95788cd6224f114b9474d482431d6204827aa8a3be2368.png) 

Next, we will log out and log in as the new operator that we created before. Once we are logged in the next step is to create a new VNF, therefore click on the VNF Catalog tag and then click on the "Create" button.

### VNF creation

The first fields correspond to the VNF information:

![alt text](http://oocran.dynu.com/assets/get_started/vnf_info-bac147f81fd7fb5b6dac93531c6537b1b2f02540a04b123486902b0c3b3e1993.png)

In this section, select the desired hardware features.

![alt text](http://oocran.dynu.com/assets/get_started/vnf_hardware-9a86b426ef88067469aa7bb3f4fe655161d5f73b110ce65204ed99bf58be2f8d.png)

Finally, indicate the command that OOCRAN needs to execute in order to launch the NF. As you can see, some parameter sare indicated with "{{}}". These parameters will be configured by OOCRAN or by the operator (configuration file) once the VNF is launched.

![alt text](http://oocran.dynu.com/assets/get_started/vnf_software-f4be4ea6c9c5142503367c607149381714b317e5430b5531c6d5ebd7f1b24598.png)

### Create a BBU Pool

The next step is to create a BBU pool that gives service to the previously created scenario. First, let's move to the BBU tag, where you will find the aforementioned scenario.

![alt text](http://oocran.dynu.com/assets/get_started/scenarios_list-b286a9df78176964a0fa62c8c9a6cbebe1a8a146fef60086960234eab9ef2ada.png)

Then, click on the scenario's name in order to see the BBU pool allocated.

![alt text](http://oocran.dynu.com/assets/get_started/scenario_bbus-e3e59a63705fa8b734dbd8a0e2e8ba9f7315093d12cbc7a96e7589999486701d.png)

Click on create BBU pool, indicate a name for this pool and select the configuration file (you will have and example on the project root/examples/bbus/36000000.yaml).

![alt text](http://oocran.dynu.com/assets/get_started/bbu_pool-2f710d5ce402cfd267b0d955cdc52d701be874ede83fa329686bc284c52e810c.png)

### Launch NVFI

The BBU pool is created and multiple information will be displayed but it hasn't been launched yet. So click on Launch.

![alt text](http://oocran.dynu.com/assets/get_started/bbupool_list-b357376e402b6ab46be9afe8fe7512891fba8cd7be0856b552275bb4ae7ebbd7.png)

Once the process is over you can see the price increase in time but we are more interested in the radio band frequency assignation. Click on the name of the BBU pool and OOCRAN will display extra information for each BBU.

![alt text](http://oocran.dynu.com/assets/get_started/bbupool_launch-9aa209c865531d3a9103af36a88d373d707796581dc16ed1a987385a0539787a.png)

![alt text](http://oocran.dynu.com/assets/get_started/bbupool_frec-972aabbd60518a9310c511a69a0f689fdf9f874f19d1cb1fe23fa652061ed9c6.png)

This configuration creates two BBUs on different radio bands (1.5 MHz and 3 MHz). Now you can create your own scenarios and BBU configuration files and test the radio frequency band assignation.