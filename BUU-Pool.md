## About
In this quick tutorial we will show you how to get started and deploy a BBU pool that provide LTE service into specific scenario. This tutorial assume that the necessary VNFs are created, if you are not familiarize with the creation of VNF please check the [documentation](https://github.com/oocran/OOCRAN/wiki)

**Note**: the necessary files in order to follow along this tutorial are located on the project's root folder. (OOCRAN/examples)

## Steps
Log in the OOCRAN webpage and click on the "BBU" subsection, then select the scenario where the BBUs will provide some service. Next step is to create a new Network Service. Click on the "Add Pool", and choose the name and one of the template files that you can found on the examples folder.

![add]()

The final step is to launch the NS, click on "Launch". The creation process can take much time depending of the libraries and if OOCRAN has create a snapshot before. Once the NS is running the price of the infrastructure will be increase and you can check the details of the NS and his BBU on the details button.

![frequecencies]()

![details]()  