## About
The VNF will be created from a specific image of the system. In OpenStack this is called "Image", whereas in Vagrant terminology it is called "Boxes". OOCRAN can manage images in order to help the Infrastructure Provider manage its infrastructure. Future releases of OOCRAN will be able to manage Images from multiples VIMs but in the current release it can only handle images from a single OpenStack instance.

## Steps
The current version only allows to register Images. In order to do that as an ```admin``` user click on Images. Then, click on "Add Image", choose the name of the image (same name as the OpenStack instance) and the format.

![add]()

Then check the results in the same page.

![list]()  