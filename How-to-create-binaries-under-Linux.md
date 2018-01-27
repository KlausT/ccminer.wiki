## Install dependencies:
* sudo apt-get install libssl-dev
* sudo apt-get install libcurl4-openssl-dev (I think??)
* sudo apt-get install libjansson-dev
* sudo apt-get install automake
* Go to the [Nvidia download page](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64) and follow the instructions there
* Reboot your system
* check if your system is using the Nvidia drivers

## Compile the source code:
* Download the [release source code](https://github.com/KlausT/ccminer/releases) or the [latest source code](https://github.com/KlausT/ccminer/archive/cuda9.zip) and unzip it
* ./build.sh
