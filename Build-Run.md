# Welcome to the samsung-tf-lite-board wiki!

![IoT Main Image](https://github.com/SRUK-IoT-Meetup/assets/blob/master/images/iot-main.png)

This WiKi is to help document and explain setup and testing of [TensorFlow Lite](https://www.tensorflow.org/lite) on the Samsung Board. It holds info on how to setup, use, test, control and build software components related to the Samsung Board and TensorFlow Lite.

The wiki describes the basic steps to: 
* Connecting to the Samsung Board
* [Setup WiFi](https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/wiki/Setup-WiFi) on the Samsung Board
* Setup of SSH on the Samsung Board
* [Copying files](https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/wiki/Copying-Files-To-The-Board) to the Samsung Board via [SDB](https://developer.tizen.org/development/tizen-studio/web-tools/running-and-testing-your-app/sdb)
* Cross compile TensorFlow Lite and other binaries for for the Samsung Board
* Recording and playing audio files on the Samsung Board



## Connecting To The Samsung Board Board

The Board is connected to a Linux Ubuntu 16.04 Host via a serial2usb cable.

From the Host, we `screen` to the Device:

```
$ screen /dev/ttyUSB0 115200
```

(`screen` is sub-optimal. We're waiting to fix
https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/issues/6
or
https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/issues/3
to get a proper connection to the Device.)

## Cross Compile TensorFlow Lite for the Board 

The Samsung Board is an ARM quad-core board using ARM 7
architecture. We'll cross compile TF Lite to it. 

Pick a directory where you'll work: `~/work/board`, for instance. We'll set up the following directory
structure in there:
```
~/work/board/samsung-tf-lite    # this repo
~/work/board/tensorflow-1.12.0  # TFLite source
~/work/board/x-compile          # cross-compiler and sysroot
```	    

You can also install the binaries like the cross compiler in `/opt`, if you have access.
Tho' the rest of this wiki will assume the above directory structure.

```
$ mkdir ~/work/board
$ mkdir ~/work/board/x-compile
$ export XCOMPILE=~/work/board/x-compile
```

### Step 1 - Download and install cross compiler tool chain

Look at `/proc/cpuinfo` and `/proc/version` to find out which
toolchain to download. In our case, `/proc/version` says that Linux
was built with `Tizen/Linaro GCC 6.2.1 2016.12`, so that's the version we use. 

The toolchain has already been copied and frozen in our
[repo](https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/tree/master/software-images/linaro). You
can use that, or you can get it from the source:

```
$ pushd $XCOMPILE
$ wget https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabi/gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi.tar.xz
$ tar xvf gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi.tar.xz
```

### Step 2 - Download and install sysroot

[SI: "The Makefile currently expects it but we could just use the above toolchain"???] 

```
$ wget https://releases.linaro.org/components/toolchain/binaries/6.2-2016.11/arm-linux-gnueabi/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi.tar.xz
$ tar xvf sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi.tar.xz
```

Delete the tarballs if you don't need them anymore, and come back to your work directory:
```
$ rm *.tar.xz
$ popd
```

### Step 3 - Download TensorFlow 

We download `v1.12.0`.
[NH: v1.12.0 builds but I saw a segfault during testing the repo head.] 

```
$ wget https://github.com/tensorflow/tensorflow/archive/v1.12.0.tar.gz
$ tar xf v1.12.0.tar.gz
$ ./tensorflow-1.12.0/tensorflow/contrib/lite/tools/make/download_dependencies.sh
```

There are quite a few dependencies but mostly just maths libraries I think.

### Step 4 - Get zlib 

Get an ARM v7 version of `zlib` and put it in the sysroot.

There's a version frozen in the repo:

```
$ pushd ~/work/samsung-tf-lite/software-images/tizen
$ unrpm zlib-1.2.11-5.2.armv7l.rpm
$ cp lib/libz.so.1* $XCOMPILE/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi/lib/
$ pushd $XCOMPILE/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi/lib/
$ ln -s libz.so.1 libz.so
$ popd
$ popd
```

Or you can build your own: 
```
$ pushd $XCOMPILE
$ wget https://www.zlib.net/zlib-1.2.11.tar.gz
$ tar xvf zlib-1.2.11.tar.gz
$ rm zlib-1.2.11.tar.gz 
$ pushd zlib-1.2.11/
$ CC=$XCOMPILE/gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi/bin/arm-linux-gnueabi-gcc ./configure --prefix=$XCOMPILE/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi/ 
$ make
$ make install
$ popd
```
And `make uninstall` to undo this install. 


### Step 5 - Apply the patch for Tizen build

We need to patch the TFLite Makefile to pick up the cross compiler and flags instead. 

```
$ pushd tensorflow-1.12.0/tensorflow/contrib/lite/tools/make
$ cp ~/work/board/samsung-tf-lite/software-images/tizen/Makefile.patch .
$ patch -b -p1 Makefile Makefile.patch
```



### Step 6 - Build

Build the binaries for your downloaded application and dependencies

```
$ 
$ PATH=$PATH:$XCOMPILE/gcc-linaro-6.2.1-2016.11-x86_64_arm-linux-gnueabi/bin/ \
TARGET_TOOLCHAIN_SYSROOT=$XCOMPILE/sysroot-glibc-linaro-2.23-2016.11-arm-linux-gnueabi/ \
BUILD_TIZEN=1 \
make -j -f tensorflow/contrib/lite/tools/make/Makefile
```

This should leave `benchmark_model` in `tensorflow-1.12.0/tensorflow/contrib/lite/tools/make/gen/linux_x86_64/bin/`. [SI: should be `gen\armv7`?]


### Step 7 - Install

At the time of writing this does not work properly on the Samsung board since no `scp` or `sdb` dosen't seem to work on the Device. However this is the steps, once it does work.

```
$ scp tensorflow/contrib/lite/tools/make/gen/linux_x86_64/bin/benchmark_model root@ben_tv:/root/
```

OR (if ssh not available)

``` 
$ sdb push tensorflow/contrib/lite/tools/make/gen/linux_x86_64/bin/benchmark_model /root/
```

Our current work-around is to use `xmodem` to copy over the
binary. (`screen` makes it convenient, but moving a stuff over serial
is sub optimal.

```
rz
sz ... benchmark_model
```
)



### Step 8 - Test

mv the binary over to /home/{developer,owner}

```
$ mv benchmark_model /home/owner
$ cd /home/owner
$ ./benchmark_model --graph=mobilenet_v1_1.0_224.tflite --num_threads=4 
```

It doesn't run in /tmp. Even if I `chsmack -a "_"` it. 

[We should be able to use `sdb shell` when we fix https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/issues/6)