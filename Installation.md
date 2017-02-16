OOCRAN is a developed in python using Django framework therefore it can be installed into a virtualenv or into a physical computer.

##Download
Download the source code form github:
~~~
git clone https://github.com/oocran/oocran.git
~~~

##Dependencies
In both cases several dependencies are required:
* `RabbitMQ` for the queue management.
* `MySQL` as a database store (Another databases are available too).

On the root of the project you can find a script for the installation and configuration of this dependencies.
~~~
cd oocran
./dependencies.sh
~~~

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
Then you can launch OOCRAN executing:
~~~
./launch
~~~
On your favorite browser introduce the following url [http://localhost:8000](http://localhost:8000)
 the default credentials are:
~~~
username: admin
password: oocran
~~~
Once OOCRAN is running you can start to test it! Follow the instructions on [Get started page](https://github.com/oocran/oocran/wiki/Get-Started)!