## About
The external hardware that the Infrastructure Provider offer is researchable from the VNFs in this particular example are RRH (USRP) distributed along a specific scenario. The VNFs, BBUs in this case will be process the data from the RRH and Operators will select with RRH will want to use according to his requeriments.

## Create new Scenario
In order create a new Scenario log in OOCRAN as `admin`, password `oocran` and click the navside panel on Scenarios.

![list](https://lh6.googleusercontent.com/H34xLhbEsyw7s9edmymNvlUa3vIu7qNrjitBVARmUykW6Fsc2NnEZkLTXDuhwNa8GJbvIQWuDHlqFOE=w1366-h644)

Then click on "Create Scenario", on the pop-on windows configure the following fields:

![info](https://lh6.googleusercontent.com/A4m3IkXoYserC-WwOtVV86AMRvYxFMoVQ4tgztc8XZvJxZkog-L1foIr-s9KZw-u7y4dyVq49yavlts=w1366-h644)

According to the coordinates, OOCRAN will deploy the Network Services as close as possible in order to reduce the delay between the BBU and the RRH.
The Scenario will be created according to the specification of a template, you can find the eetac.yaml template on the root of the project in `example/senarios/eetac.yaml`.

The template infrastructure is the following:
~~~
rrh1:
    name: <name of the device>
    ip: <IP of the RRH>
    latitude: 
    longitude: 
    pt: <max power transmitted>
    first_band: <start>-<finish> Hz # Frequency bands of 1.5MHz
    second_band: <start>-<finish> Hz # Frequency bands of 3MHz
    third_band: <start>-<finish> Hz # Frequency bands of 5MHz
    neighbor:
    - <IP of the neighbor1>
    - <IP of the neighbor1>

rrh2:
    name: rrh2
...
~~~

Finally click on "Add" button.

You can check the created Scenario on the Scenarios subsection, click on the Scenario name in order to see the details of the RRH. In this particular case each RRH works in three different radio bands. The Operators will pay to use this RRH and according to the band, the BBU will use a bandwidth of 1.5, 3, 5MHz.
 
![add](https://lh5.googleusercontent.com/50kAroyRxIRrebv5VQYw5YUgwwSfLvMxyU_OKdiMSa67YdDXFZItAk3U15Gz7cskJ1tdpD9xiSeXvjc=w1366-h644)

 