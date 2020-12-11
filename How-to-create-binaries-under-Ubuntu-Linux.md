## install gcc
* sudo apt-get install gcc
* sudo apt-get install g++

## Install dependencies:
* sudo apt-get install libssl-dev
* sudo apt-get install libcurl4-openssl-dev
* sudo apt-get install libjansson-dev
* sudo apt-get install automake
* Go to the [Nvidia web page](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu) and follow the instructions there
* Reboot your system

## Compile the source code:
* Download the [release source code](https://github.com/KlausT/ccminer/releases) or the [latest source code](https://github.com/KlausT/ccminer/archive/windows.zip) and unzip it
* type `./build.sh` to make the binary

I can't guarantee that ccminer will work with all Ubuntu versions.
Look like it's working fine with Ubuntu 20.04 LTS.