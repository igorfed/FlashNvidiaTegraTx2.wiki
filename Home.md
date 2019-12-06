# Flash Jetson Nvidia TX2
## How to flash Jetson Nvidia TX2 devkit with Jetpack3.3.1 
Configuration

Run `lsb_release -a` on a Linux machine

It is necessary to have Ubuntu 14 version to install Jetpack 3.3
In my case, it has Ubuntu 14.04.5, trusty

1. Download JetPack-L4T-3.3-linux-x64_b39.run from this link [Jetpack3.3](https://developer.nvidia.com/embedded/dlc/jetpack-l4t-3_3)
2. Run the installer as `./JetPack-L4T-3.3-linux-x64_b39.run`. 

In the component manager select full installation for Jetson TX2. It has to be installed OpenCV 3.3.1, TensorRT 4.0, cuDNN 7.0, Cuda toolkit 9.0 
Put device to Forse USB recovery mode. (hold FORSE RECOVERY BUTTON and press and release RESET BUTTON)

Enter the command in terminal to check if we can see Nvidia `lsusb`
## Install SSD
follow by this instruction [Install Samsung SSD on NVIDIA Jetson TX2](https://www.youtube.com/watch?v=KxZ-e6G7INg)

1. Open Disk in Applications
2. Format Partition 
3. Mount Partition
4. Copy content from the root directory on sudo cp -ax / ‘/media/ubuntu/JetsonSSD-256’

