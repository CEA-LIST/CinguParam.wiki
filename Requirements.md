Tested on ArchLinux, Debian 9.2, Ubuntu 16.04


* g++ (>=6)
* git
* libxml2-utils
* mmv 
* sagemath
* libboost-all-dev
* libpugixml-dev

To update gcc and g++ on Ubuntu 16.04, you can do the following:

```sh
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test
$ sudo apt-get update
$ sudo apt-get install gcc-6 g++-6
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 60 --slave /usr/bin/g++ g++ /usr/bin/g++-6
```


