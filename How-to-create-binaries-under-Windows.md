Note: I only support Windows 10. Supporting older Windows versions would be a PITA.

1. Download [Visual Studio](https://visualstudio.microsoft.com/vs/community/) and install it
1. Download [Nvidia CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) and install it
1. Reboot your system
1. (optional) Install the latest Nvidia Graphics Driver
1. Download the [release source code](https://github.com/KlausT/ccminer/releases) or the [latest source code](https://github.com/KlausT/ccminer/archive/windows.zip) and unzip it
1. Open the file ccminer.sln with Visual Studio
1. Select "Release" and "x64"
1. In the Build menu click on Rebuild solution
1. When it's done you can see `========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========` in the output window. ccminer.exe has now been created
