# Setup WiFi
The embedded system has a simple CLI interface to setting up your WiFi. This takes three steps.
1. Initialise,
2. Activate; and
3. Connect.

This has to be done from your serial connection. Once you are connected via your serial console (screen, cutecom or another) use the **wifi_manager_test** utility. Running this will allow you to control your WiFi.

```bash
   $ wifi_manager_test

 Network Connection API Test App

Options..
[Public APIs]
1   - Wi-Fi init and set callbacks
2   - Wi-Fi deinit(unset callbacks automatically)
3   - Activate Wi-Fi device
4   - Deactivate Wi-Fi device
5   - Is Wi-Fi activated?
6   - Get connection state
7   - Get MAC address
8   - Get Wi-Fi interface name
9   - Scan request
a   - Get Connected AP
b   - Get AP list
c   - Connect
d   - Disconnect
e   - Connect by wps pbc
f   - Forget an AP
g   - Set & connect EAP
h   - Set IP method type
i   - Set Proxy method type
j   - Get Ap info
k   - Connect Specific AP
l   - Load configuration
m   - Save configuration
n   - Remove configuration
o   - TDLS Discover
p   - TDLS Connect
q   - TDLS Connected peer
r   - TDLS Disconnect
s   - Connect Hidden AP
t   - Connect WPS PBC without SSID
u   - Connect WPS PIN without SSID
v   - Cancel WPS Request
w   - Get wifi scanning state
x   - Enable TDLS Channel Switch Request
y   - Disable TDLS Channel Switch Request
z   - Get Wi-Fi Module State
A   - BSSID Scan (Wi-Fi Position System Scan)
B   - Multi Scan (Multi Frequency & Multi SSID)
C   - Add VSIE
D   - Get VSIE
E   - Remove VSIE
F   - Set IP conflict detection mode
G   - Get IP conflict detection mode
H   - Get IP conflict state
[Extension API]
I   - Set Enable or Disable Auto Scan
J   - Set Mode of Auto Scan
K   - Get Enable or Disable Auto Scan
L   - Get Mode of Auto Scan
M   - Flush BSS
N   - Set enable or disable auto connect
O   - Get enable or disable auto connect
P   - Netlink Scan Normal/Specific-AP
Q   - [HRM] Get connected AP current RSSI dBm
R   - [HRM] Get Wi-Fi AP disconnection count
S   - [HRM] Get Wi-Fi USB disconnection count
T   - Get Tx power
U   - Set Tx power
0   - Exit 
ENTER  - Show options menu.......
Operation succeeded!
```

To initialise select option 1, then option 2 to activate the card. An example of what that looks like is:

```bash
ENTER  - Show options menu.......
Operation succeeded!
1
Event received from stdin
Wifi init succeeded
Operation succeeded!
3
Event received from stdin
Fail to activate Wi-Fi device [ALREADY_EXISTS]
Operation failed!
```

Next select the **c** option. This allows you to connect to a specific SSIDN ("AP name") and configure the password. This looks something like:

```bash
   Event received from stdin
   Input a part of AP name to connect : srbackup
   Passphrase required : FALSE
   Success to connection request [srbackup]
   Connection step finished
   Operation succeeded!
   [1] RSSI level changed callback, level = 4
   [2] RSSI level changed callback, level = 4
   Wi-Fi Connection Failed! error : ALREADY_EXISTS
```

You can check your WiFi IP address using the usual ifconfig command like:

```bash
   $ ifconfig
   lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 52  bytes 4260 (4.1 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 52  bytes 4260 (4.1 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

   wlan0: flags=-28605<UP,BROADCAST,RUNNING,MULTICAST,DYNAMIC>  mtu 1500
        inet 192.168.110.142  netmask 255.255.255.0  broadcast 192.168.110.255
        inet6 fe80::7e64:56ff:fe53:5c5a  prefixlen 64  scopeid 0x20<link>
        ether 7c:64:56:53:5c:5a  txqueuelen 3000  (Ethernet)
        RX packets 26035  bytes 4827929 (4.6 MiB)
        RX errors 0  dropped 6  overruns 0  frame 0
        TX packets 5144  bytes 392695 (383.4 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```


