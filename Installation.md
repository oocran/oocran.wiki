OOCRAN is a developed in python using Django framework therefore it can be installed into a virtualenv or into a physical computer.

Moreover we are provide a DockerFile in order to launch OOCRAN into a Docker container.

##Run OOCRAN into a Docker Container
This repository has a Dockerfile that can be used to create a container that build and start OOCRAN. You need a linux with working docker installation to use it.

To build the container:
~~~
git clone https://github.com/oocran/oocran.git
cd oocran
docker build -t oocran/oocran .
~~~
To start it:
~~~
docker run -d -p 8000:8000 --name oocran oocran/oocran
~~~
Once the container is running you can interact with OOCRAN, please see subsection Interact with OOCRAN.

##Download
Download the source code form github:
~~~
git clone https://github.com/oocran/oocran.git
~~~

##Dependencies
In both cases several dependencies are required:
* `RabbitMQ` for the queue management.
* `MySQL` as a database store (Another databases are available too).

Those components are typically installed as part of the bootstrap installation scripts provided.
~~~
cd oocran
./dependencies.sh
~~~

##Technical Requirements
In orther to execute OOCRAN is necessary at least one Virtualized Infrastructure Manager (VIM). OOCRAN provides APIs for the interaction with OpenStack (>= release Mitaka). The installation of OpenStack can be done following the [OpenStack manual](https://docs.openstack.org/mitaka/install-guide-ubuntu/index.html) or using [OPNFV](https://www.opnfv.org/software/downloads).  

##Installation
Once dependencies are correctly installed you can start the OOCRAN installation. If you are interested on installed it on a virtualenv please follow this steps, if not avoid the first instructions:
~~~
virtualenv oocran
source bin/active
~~~
Into the virtualenv or your favorite folder download the OOCRAN source code and execute the following commands:
~~~
chmod +x setup
./setup
~~~
##Launch
Then you can launch OOCRAN executing:
~~~
./launch
~~~

##Interact with OOCRAN
On your favorite browser introduce the following url [http://localhost:8000](http://localhost:8000)
 the default credentials are:
~~~
username: admin
password: oocran
~~~
Once OOCRAN is running you can start to test it! Follow the instructions on [Get started page](https://github.com/oocran/oocran/wiki/Get-Started)!