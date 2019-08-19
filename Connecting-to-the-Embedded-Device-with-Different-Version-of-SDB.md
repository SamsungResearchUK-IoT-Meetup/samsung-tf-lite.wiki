# Connecting to the Embedded Device with Different Version of SDB

[SDB](https://developer.tizen.org/development/tizen-studio/web-tools/running-and-testing-your-app/sdb) is a tool to allow remote shell operations, *pushing* and *pulling* of files and debug to your embedded device. It works very much in the same was as [ADB](https://developer.android.com/studio/command-line/adb).

SDB allows you to do this via a USB connection, or a WiFi connection. Since the board only has connectivity via a USB to RS232 connection i.e. it has no direct USB controller to USB host connection, the best way to get files on and off the system is via the WiFi connection.

This guide shows the steps of moving between different versions of SDB. This problem will happen if you use a pre-compiled SDB application (stored in our repo) and use the newest version which comes packaged with [Tizen Development Studio](https://developer.tizen.org/development/tizen-studio/download).

If this error is seen:
```bash
nherriot@Zenbook-UX32A ~/applications/tizen-studio/tools $ ./sdb devices
* The version of SDB client (4.1.8) and server (2.3.0) are different.
  This may cause version compatibility problems.
  It is recommended to use SDB server 4.1.8. *
```
then you have run a client which is not at the same version as the server. SDB is setup like this:

    Local Machine                  (WiFi or USB)             Embedded Device
--------------------------                            ---------------------------
SDB Client ---> SDB Server   |  ------------------------------------------------>    |        SDB Daemon


The steps to fix this are to replace the SDB Server with a version that is the same as the SDB Client. To do this simply kill the server and start it using the same SDB executable used to issue your connection command.
e.g.

```bash
   $/>  ./sdb kill-server
   $/>  ./sdb start-server
   $/>  ./sdb connect 192.168.1.21:26101
   connecting to 192.168.1.21:26101 ...
   connected to 192.168.1.21:26101
   $/> ./sdb devices
   List of devices attached 
   192.168.1.21:26101  	device    	Floor Air Conditioner
```
