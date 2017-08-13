## About
The VNF will be created from a specific image of the system. In OpenStack this is called "Image", whereas in Vagrant terminology it is called "Boxes", Docker is called "container", etc. OOCRAN can manage images from different providers in order to help the Infrastructure Provider to manage its infrastructure. 

## Steps
The current version of OOCRAN allows to discover vagrant boxes and docker containers and register OpenStack images. In order to do that as an ```admin``` user click on Images. Then, click on "Add Image", choose the name of the image (same name as the OpenStack instance) and the format. Otherwise click on "Synchronize".

![form](http://oocran.dynu.com/assets/images/form-6a1e0ce2780f2b108d95f3cb4d4ec3bc74be533043fc85d1608122f6c1efb12c.png)

Then check the results in the same page.

![list](http://oocran.dynu.com/assets/images/list-5a8c18039c042d460ea29988732af705b23f62d22e2dc16fb2a7d982dc9dc0a8.png)  