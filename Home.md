# Welcome to the samsung-tf-lite-board wiki!

![IoT Main Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

This WiKi is to help document and explain setup and testing of [TensorFlow](https://www.tensorflow.org/lite) Lite on the Samsung Board. It holds info on how to setup, use, test, control and build software components related to the Samsung board and TensorFlow Lite.

## Basic Steps That Are Explained
* Connecting to the Samsung Board
* Setup f WiFi on the Samsung Board
* Binaries used for cross compiling
* How to cross compile
* Setup of SSH on the Samsung Board
* Copying files to the Samsung Board
* Cross compiling TensorFlow Lite for the Samsung Board
* Playing audio files on the Samsung Board



## Connecting To The Samsung Board Board



## Binaries Used For Cross Compiling
The Samsung Board is an ARM Quad core board using ARM 7 architecture. 
To setup an environment to cross compile applications follow steps.

### Step 1 - Download Cross Compiler Tool Chain
Use the [Linaro](https://www.linaro.org/) web portal with compiled binaries to get the cross compiler tool chain. The binary used is from [here](https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabi/) and the downloaded file has been copied and frozen in our [repo](https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/tree/master/software-images/linaro).
File name:
```
$ mkdir /opt/toolchains/
$ wget https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabi/gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi.tar.xz
```
[SI: I would change `/opt' as normally I wouldn't have access to it without `sudo`.]

### Step 2 - Install the linaro cross compiler
Unpack the downloaded file:

```
$ pushd /opt/toolchains
$ tar -xvf gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi.tar.xz
```

(Optional) Install linaro sysroot – The Makefile currently expects it but we could just use the above toolchain https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabi/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi.tar.xz
[SI: what does that mean? We either need the sysroot or not?] 

```
wget https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabi/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi.tar.xz
tar -xvf sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi.tar.xz
```

### Step 3 - Download tensorflow
This stable version of tensor flow seems to work. Get this version and place in your working directory:

```
$ pushd ~/work 
$ wget https://github.com/tensorflow/tensorflow/archive/v1.12.0.tar.gz
```

v1.12.0 builds but I saw a segfault during testing
`git clone https://github.com/tensorflow/tensorflow.git`

### Step 4 - Download TFLite dependencies
The dependencies are needed to compile the package on your work machine.
Run this shell script from your tensorflow lite directory

```
$ ./tensorflow-1.12.0/tensorflow/contrib/lite/tools/make/download_dependencies.sh
```

### Step 5 - Copy the attached zlib into the sysroot

```
$ mkdir /tmp/cross_compile_libs/
$ pushd /tmp/cross_compile_libs/
$ unrpm zlib-1.2.11-5.2.armv7l.rpm
$ cp /tmp/cross_compile_libs/lib/libz.so.1* /opt/toolchains/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi/lib/
$ popd
$ pushd /opt/toolchains/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi/lib/
$ ln -s libz.so.1 libz.so
$ popd
```

### Step 6 - Apply the patch for Tizen build
This sets the correct toolchain paths and sets compilation flags
```
$ git am 0001_enable_tizen_build.patch
```
[SI: no `git` needed here, just `patch` will do.]

### Step 7 - Build
Build the binaries for your downloaded application and dependancies

```
# PATH=$PATH:/opt/toolchains/gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi/bin/ BUILD_TIZEN=1 make -j -f tensorflow/lite/tools/make/Makefile
```

### Step 8 - Install
At the time of writing this does not work properly on the Samsung board since no SCP, SDB or ADB works on the Samsung board. However this is the steps, once it does work.

```
# scp tensorflow/contrib/lite/tools/make/gen/linux_x86_64/bin/benchmark_model root@ben_tv:/root/
```

OR (if ssh not available)

``` 
# sdb push tensorflow/contrib/lite/tools/make/gen/linux_x86_64/bin/benchmark_model /root/
```

### Step 9 - Test

```
# ssh <target>
```

OR
```
# sdb shell
```

Then, 
```
# ./benchmark_model --graph=mobilenet_v1_1.0_224.tflite --num_threads=4
```


