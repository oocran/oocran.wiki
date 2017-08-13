## About
The VNF will be created from a specific image of the system. In OpenStack this is called "Image", whereas in Vagrant terminology it is called "Boxes", Docker is called "conatiner", etc. OOCRAN can manage images from different providers in order to help the Infrastructure Provider to manage its infrastructure. 

## Steps
The current version of OOCRAN allows to discover vagrant boxes and docker containers and register OpenStack images. In order to do that as an ```admin``` user click on Images. Then, click on "Add Image", choose the name of the image (same name as the OpenStack instance) and the format. Otherwise click on "Sincronize".

![create](http://oocran.dynu.com/assets/images/create-21b388be7b4e0bf63b6d688afd81a2ef5d3b2cf4df3acd5b08c31d2dd9bd9623.png)

Then check the results in the same page.

![list](http://oocran.dynu.com/assets/images/list-d4f0205133ac7f0bceeb872f1cadbab1256f6bbcf66eb0427e1679125a01c550.png)  