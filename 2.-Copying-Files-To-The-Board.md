# Copying Files To The Board

The board comes installed with [SDB](https://developer.tizen.org/development/tizen-studio/web-tools/running-and-testing-your-app/sdb) which is a tool to allow remote shell operations, *pushing* and *pulling* of files and debug. It works very much in the same was as [ADB](https://developer.android.com/studio/command-line/adb).

SDB allows you to do this via a USB connection, or a WiFi connection. Since the board only has connectivity via a USB to RS232 connection i.e. it has no direct USB controller to USB host connection, the best way to get files on and off the system is via the WiFi connection.

This guide will help you check SDB is working on both systems and commands to connect. 


## Check SDB Is Running On The Embedded System
It is assumed that you have your serial connection working on your machine, if not instructions are on the [main WiKi](https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/wiki). Once you have a serial connection up with [screen](https://www.gnu.org/software/screen/manual/screen.html), [cutecom](http://cutecom.sourceforge.net/) or some other serial terminal emulator login with:

```bash
   />login: root
   />password: ********
```
Tizen uses RPM to package software packages. To check that the SDB package is installed use:

```bash
   /> root@localhost:/home/owner# rpm -qa | grep sdb
   /> sdbd-3.0.48-2.132.armv7l
```
Tizen uses systemd to control all running services. To check that SDB is running on your system do:

```bash
   /> systemctl status sdbd.service
   ● sdbd.service - sdbd
     Loaded: loaded (/usr/lib/systemd/system/sdbd.service; bad; vendor preset: enabled)
     Active: active (running) since Thu 2019-08-15 19:22:43 KST; 2h 59min ago
     Process: 384 ExecStart=/usr/sbin/sdbd (code=exited, status=0/SUCCESS)
   Main PID: 404 (sdbd)
     Memory: 812.0K
     CGroup: /system.slice/sdbd.service
             └─404 /usr/sbin/sdbd

Warning: Journal has been rotated since unit was started. Log output is incomplete or unavailable. 

```
The above output shows that SDB service is Loaded and Active on your embedded system. You can start and stop the service using:

```bash
   /> systemctl stop sdbd.service
   /> systemctl start sdbd.service
```

 
## Running SDB On Your Local Machine
To run SDB on your local machine you first need to install it. Two ways are described:
1. Install [Tizen studio](https://developer.tizen.org/development/tizen-studio/download/installing-tizen-studio). SDB will be installed inside the *tools* directory.
2. Use a pre-compiled binary used for development. You need to untar the [SDB binary](https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/blob/master/software-images/tizen/sdb.tar.gz) here on your local machine to be able to use it.

Assuming that it's installed on your host machine you need to run your local SDB server, then connect to it with an SDB client. The server handles interactions between your local machine and your embedded system. To run the server on your machine do:

```bash
   /> ./sdb start-server
```

To check the state of the server you can run:

```bash
   /> ./sdb get-state
```

The **get-state** command will also start the server if it's not already running.
You can also search for the process on your local machine with:

```bash
   /> ps aux | grep sdb
   root       245  0.0  0.0      0     0 ?        S    09:36   0:00 [jbd2/sdb1-8]
   nherriot 16709  0.0  0.0  96372  4548 ?        Ssl  14:40   0:00 sdb fork-server server
   nherriot 16825  0.0  0.0  16084   940 pts/0    S+   14:44   0:00 grep --color=auto sdb
```
This shows the running sdb process showing it as a fork-server.


## Connecting To Your Embedded Machine
You are now ready to connect to the device using the **connect** command. Output on this device shows what our local setup has. It may be different for you. The connect command can take an IP address and port, or the device connected on your USB bus. In this instance, we are using WiFi.
To connect your embedded device see the [WiFi Setup](https://github.com/SamsungResearchUK-IoT-Meetup/samsung-tf-lite/wiki/Setup-WiFi) part of the wiki.

Connect the device like:

```bash
   $ ./sdb connect 192.168.110.142:26101
   connecting to 192.168.110.142:26101 ...
   connected to 192.168.110.142:26101
   $ ./sdb devices
   List of devices attached 
   192.168.110.142:26101	device    	Floor Air Conditioner
```

## Sending And Receiving Files From Your Embedded System
You can use the *push* and *pull* commands to send and receive files from the embedded system. Assuming that you have a directory called **/home/owner/scratch** on your embedded system. And you want to send hello_world.txt to your embedded system do:

```bash
   $ ./sdb push hello_world.txt /home/owner/scratch/hello_world.txt
   WARNING: Your data is to be sent over an unencrypted connection and could be read by others.
   pushed                hello_world.txt	100%	     68 B	    0KB/s
   1 file(s) pushed. 0 file(s) skipped.
   hello_world.txt                  0KB/s (68 bytes in 0.232s)
```
To fetch a file you can do:

```bash
   $ ./sdb pull /home/owner/scratch/remote.txt remote.txt
   pulled                     remote.txt	100%	     68 B	    0KB/s
   1 file(s) pulled. 0 file(s) skipped.
   /home/owner/scratch/remote.txt   0KB/s (68 bytes in 0.309s)
```


## Starting A Shell Over SDB
Starting a shell is simple. Using the **shell** command you can do:

```bash
   $ ./sdb shell
   sh-3.2$  
   sh-3.2$ pwd
   /opt/usr/home/owner
```
