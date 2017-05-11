## About
The VNF will be created from a specific image of the system. In OpenStack this is called "Image", whereas in Vagrant terminology it is called "Boxes". OOCRAN can manage images in order to help the Infrastructure Provider manage its infrastructure. Future releases of OOCRAN will be able to manage Images from multiples VIMs but in the current release it can only handle images from a single OpenStack instance.

## Steps
The current version only allows to register Images. In order to do that as an ```admin``` user click on Images. Then, click on "Add Image", choose the name of the image (same name as the OpenStack instance) and the format.

![create](http://oocran.dynu.com/assets/images/create-21b388be7b4e0bf63b6d688afd81a2ef5d3b2cf4df3acd5b08c31d2dd9bd9623.png)

Then check the results in the same page.

![list](http://oocran.dynu.com/assets/images/list-d4f0205133ac7f0bceeb872f1cadbab1256f6bbcf66eb0427e1679125a01c550.png)  