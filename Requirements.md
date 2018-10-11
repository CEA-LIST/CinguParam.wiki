ArchLinux, Debian 9.2, Ubuntu 16.04

Debian 9.2, Ubuntu 16.04 :to build and install CinguParam, you will need to have installed the following packages or tools

* g++ (>=6) ubuntu 16.04 only
* git
* libxml2-utils
* mmv 
* sagemath
* libboost-all-dev
* libpugixml-dev

To install the above common packages and tools, run on the command line:

```sh
sudo apt-get install  git
sudo apt-get install libxml2-utils
sudo apt-get install mmv 
sudo apt-get install sagemath
sudo apt-get install libboost-all-dev libpugixml-dev
```

* g++ (>=6) 

If needed ( dire pourquoi ) , to update gcc and g++ on Ubuntu 16.04, you can do the following:
```sh
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 60 --slave /usr/bin/g++ g++ /usr/bin/
```


Regarding Archlinux to build and install CinguParam, you will need to have installed the following packages:

* git
* mmv aur+
* clone  AUR repository  i.e mmv (url found in  web)
* sagemath
* boost-libs
* boost
* pugixml
* libxml2


You can run the following commands:


```sh
sudo pacman -S git
sudo pacman -S sagemath
sudo pacman -S boost-libs
sudo pacman -S boost
sudo pacman -S pugixml
sudo pacman -S libxml2
```
	for mmv, clone the repository  found under archlinux user (AUR)  (web link)
	go in the the relevant directory containing PKGBUILD then execute the following command:
```sh
	#!shell
	makepkg -si
```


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


