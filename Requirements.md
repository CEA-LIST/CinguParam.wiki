# ArchLinux, Debian 9.2, Ubuntu 16.04

## Debian 9.2, Ubuntu 16.04 :

To build and install CinguParam, you will need to have installed the following packages or tools

* g++ (>=6) 
* git
* libxml2-utils
* libboost-all-dev
* libpugixml-dev
* mmv 
* parallel
* sagemath (optional, needed for database update)

To install the above common packages and tools, run on the command line:

```sh
sudo apt-get install git
sudo apt-get install libxml2-utils
sudo apt-get install mmv 

sudo apt-get install libboost-all-dev libpugixml-dev
sudo apt-get install parallel
```


* sage (Ubuntu 16.04)
```sh
sudo apt-add-repository -y ppa:aims/sagemath
sudo apt-get update
sudo apt-get install sagemath-upstream-binary
```

* g++ (>=6) (Ubuntu 16.04)
```sh
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
sudo apt-get install gcc-6 g++-6
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 60 --slave /usr/bin/g++ g++ /usr/bin/
```

* sage et g++ (Debian 9.2)
```sh
sudo apt-get install sagemath g++
```

## Archlinux

To build and install CinguParam, you will need to have installed the following packages:

* g++
* git
* boost-libs
* boost
* pugixml
* libxml2
* mmv 
* parallel
* sagemath (optional, needed for database update)

You can run the following commands:


```sh
sudo pacman -S gcc
sudo pacman -S git
sudo pacman -S sagemath
sudo pacman -S boost-libs
sudo pacman -S boost
sudo pacman -S pugixml
sudo pacman -S libxml2
sudo pacman -S parallel
```

For mmv, clone the [AUR repository](https://aur.archlinux.org/packages/mmv/):

```sh
git clone https://aur.archlinux.org/mmv.git
```

Go into the directory containing PKGBUILD, then execute:

```sh
git clone https://aur.archlinux.org/mmv.git
	makepkg -si
```