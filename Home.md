# Flash Jetson Nvidia TX2
## How to flash Jetson Nvidia TX2 devkit with Jetpack3.3.1 
Configuration <br />
Run `lsb_release -a` on a Linux machine <br />
It is necessary to have Ubuntu 14 version to install Jetpack 3.3 <br />
In my case, it has Ubuntu 14.04.5, trusty<br />
1. Download JetPack-L4T-3.3-linux-x64_b39.run from this link [Jetpack3.3](https://developer.nvidia.com/embedded/dlc/jetpack-l4t-3_3)<br />
2. Run the installer as `./JetPack-L4T-3.3-linux-x64_b39.run`. <br />
In the component manager select full installation for Jetson TX2. It has to be installed OpenCV 3.3.1, TensorRT 4.0, cuDNN 7.0, Cuda toolkit 9.0 <br />
Put device to Forse USB recovery mode. (hold FORSE RECOVERY BUTTON and press and release RESET BUTTON)<br />
2. `sudo apt-get update`<br />
3. `sudo apt-get upgrade`<br />
4. Check Cuda version <br />
`git clone https://github.com/jetsonhacks/jetsonUtilities.git`<br />
`cd jetsonUtilities`<br />
`python  jetsonInfo.py`<br />
> NVIDIA Jetson TX2 <br />
>  L4T 28.2.1 [ JetPack 3.3 or 3.2.1 ]<br />
>  Board: t186ref<br />
>  Ubuntu 16.04.6 LTS<br />
>  Kernel Version: 4.4.38-tegra<br />
>  CUDA 9.0.252<br />
## Install SSD
follow by this instruction [JetsonHacks](https://www.jetsonhacks.com/2017/01/28/install-samsung-ssd-on-nvidia-jetson-tx1/)<br />
1. Open Disk in Applications
2. Format Partition 
3. Mount Partition
4. Copy content from the root directory to the mounted SSD named JetsonSSD-250.<br />
`sudo cp -ax / '/media/nvidia/JetsonSSD-250'`<br />
5. Modify extlinux.conf on the eMMC.<br />
`cd /boot/extlinux`<br />
6. Make a backup of the existing extlinux file <br />
`sudo cp extlinux.conf extlinux.conf.original`<br />
7. Edit the configuration to setup SSD<br />
`sudo nano /boot/extlinux/extlinux.conf`<br />
Source file <br />
> TIMEOUT 30  <br />
> DEFAULT primary<br />
> <br />
> MENU TITLE p2771-0000 eMMC boot options<br />
> <br />
> LABEL primary<br />
>       MENU LABEL primary kernel<br />
>       LINUX /boot/Image<br />
>       APPEND ${cbootargs} root=/dev/mmcblk0p1 rw rootwait rootfstype=ext4<br />

Change to <br />

>TIMEOUT 30<br />
>DEFAULT satassd<br />
><br />
>MENU TITLE p2771-0000 eMMC boot options <br />
><br />
>LABEL satassd<br />
>      MENU LABEL primary SATA SSD<br />
>      LINUX /boot/Image<br />
>      APPEND ${cbootargs} root=/dev/sda1 rw rootwait rootfstype=ext4<br />
><br />
>LABEL eMMC<br />
>      MENU LABEL Internal eMMC<br />
>      LINUX /boot/Image<br />
>      APPEND ${cbootargs} root=/dev/mmcblk0p1 rw rootwait rootfstype=ext4<br />
><br />
8. `sudo reboot`<br />
## Install OpenCV3.4

(Using instruction [Opencv 3.4 ](https://www.jetsonhacks.com/2018/05/28/build-opencv-3-4-with-cuda-on-nvidia-jetson-tx2/))<br />
OpenCV installs into `/usr/local`<br />
1. Remove opencv installed by Jetpack.
`sudo apt-get purge libopencv*`<br />
2. Download the sourse OpenCV <br />
`git clone https://github.com/jetsonhacks/buildOpenCVTX2.git`<br />
> Cloning into 'buildOpenCVTX2'... <br />
> remote: Enumerating objects: 133, done. <br />
> remote: Total 133 (delta 0), reused 0 (delta 0), pack-reused 133 <br />
> Receiving objects: 100% (133/133), 40.62 KiB | 0 bytes/s, done. <br />
> Resolving deltas: 100% (61/61), done.<br />
> Checking connectivity... done. <br />
3. Change directory <br />
`cd buildOpenCVTX2`<br />
4. Build Opencv <br />
`./buildOpenCV.sh`<br />
> OpenCV installed in: /usr/local
5. Test Opencv <br />
`cd /buildOpenCVTX2/Examples` <br />
`./cannyDetection.py --video_device=1` <br />
It will run Canny edge Detector withe a web camera <br />
`./cannyDetection.py --video_device=0` <br />
It will run Canny on devkit camera.<br />
`python cannyDetection.py`<br />
5.1. Check Opencv version in Python <br />

`python`<br />

> Python 2.7.12 (default, Oct  8 2019, 14:14:10)<br />
> [GCC 5.4.0 20160609] on linux2<br />
> Type "help", "copyright", "credits" or "license" for more information.<br />
> import cv2<br />
> print (cv2.__version__)<br />
> 3.4.1-dev<br />
> exit() <br />

`python3`<br />

> Python 3.5.2 (default, Oct  8 2019, 13:06:37)<br />
> [GCC 5.4.0 20160609] on linux<br />
> Type "help", "copyright", "credits" or "license" for more information.<br />
> import cv2<br />
> print(cv2.__version__)<br />
> 3.4.1-dev<br />

## Install TensorFlow for Nvidia Tegra TX2
1. `sudo apt-get install python-pip`<br />
1.1 `sudo pip install --upgrade pip`<br />
1.2 Check pip version `pip -V`<br />
> pip 19.3.1 from /usr/local/lib/python2.7/dist-packages/pip (python 2.7)<br />
2. `sudo apt-get install -y python3-pip python3-dev`<br />
2.1 Check pip version `pip3 -V`<br />
> pip 8.1.1 from /usr/lib/python3/dist-packages (python 3.5)<br />

3. Download tensorFlow for Nvidia tegra tx2 <br /> 
`cd Downloads`<br />
`wget https://github.com/jetsonhacks/installTensorFlowJetsonTX/blob/master/TX2/tensorflow-1.3.0-cp35-cp35m-linux_aarch64.whl`<br />
4. Upgrade setuptools <br />
`sudo apt-get update`<br />
`sudo apt-get install python-setuptools`<br />
`pip3 install --upgrade setuptools`<br />
`sudo apt-get install libpcap-dev libpq-dev`<br />
`sudo apt-get install python3-dev libmysqlclient-dev `<br /> 
`sudo pip3 install -U "numpy < 1.17"`  <br /> 
5. Upgrade numpy **Important check numpy version**
`pip3 show numpy`<br />
my numpy version is 1.16.4 <br />
5. Install Tensor flow for Python 3.5 <br />
`pip3 install --extra-index-url=https://developer.download.nvidia.com/compute/redist/jp33 tensorflow-gpu`<br />
> Successfully installed absl-py-0.8.1 astor-0.8.0 gast-0.3.2 grpcio-1.25.0 markdown-3.1.1 numpy-1.17.4 protobuf-3.11.1 setuptools-39.1.0 six-1.13.0 tensorboard-1.9.0 tensorflow-gpu-1.9.0+nv18.8 termcolor-1.1.0 werkzeug-0.16.0 wheel-0.33.6
6. Run Short TensorFlow programm<br />
`python3`<br />
`import tensorflow as tf`<br />
`hello = tf.constant ('Hello, TF')`<br />
`sess  = tf.Session()`<br />
`print (sess.run(hello))`<br />
`print(tf.__version__)`<br />

> 1.9.0
## Install FFMPEG
`sudo add-apt-repository ppa:mc3man/trusty-media`<br />
`sudo apt-get update`<br />
`sudo apt-get install ffmpeg`<br />
`ffmpeg -version`<br />
> ffmpeg version 2.8.15-0ubuntu0.16.04.1 Copyright (c) 2000-2018 the FFmpeg developer