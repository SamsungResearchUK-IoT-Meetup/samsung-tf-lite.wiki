# Welcome to the r18-tf-lite wiki!

![IoT Main Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

This WiKi is to help document and explain setup and testing of [TensorFlow](https://www.tensorflow.org/lite) Lite on the Samsung R18 Board. It holds info on how to setup, use, test, control and build software components related to the R18 board and TensorFlow Lite.

## Basic Steps That Are Explained
* Connecting to the R18
* Setup f WiFi on the R18
* Binaries used for cross compiling
* How to cross compile
* Setup of SSH on the R18
* Copying files to the R18
* Cross compiling TensorFlow Lite for the R18
* Playing audio files on the R18



## Connecting To The R18 Board



## Binaries Used For Cross Compiling
The R18 is an ARM Quad core board using ARM 7 architecture. 
To setup an environment to cross compile applications we used the [Linaro](https://www.linaro.org/) web portal with compiled binaries. The binary used is from [here](https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabi/) and the downloaded file has been copied and frozen in our [repo](https://github.com/SamsungResearchUK-IoT-Meetup/r18-tf-lite/tree/master/software-images/linaro).
File name:
`bash
gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi.tar.xz
`