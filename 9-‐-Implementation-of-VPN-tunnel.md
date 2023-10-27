# Task 1: Network Setup

![image](https://github.com/udayk01/network_f/assets/52235763/4aa13ee2-c941-4a2f-b4c1-f9bbf8cb5f25)

In, the above we can see that CLIENT is successfully able to ping SERVER and vice-versa. 

![image](https://github.com/udayk01/network_f/assets/52235763/3a6603af-7df6-4959-94ef-172b73cb9e88)

In, the above we can see that HOST_V is successfully able to ping SERVER and vice-versa. 

![image](https://github.com/udayk01/network_f/assets/52235763/69c7313f-6c78-4376-8209-e850e2e28580)

Here, CLIENT cant ping HOST_V and HOST_V can't ping CLIENT.

# Task 2: Create and Configure TUN Interface.

## 2a-

```
#!/usr/bin/python3
import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack(’16sH’, b’tun%d’, IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)
# Get the interface name
ifname = ifname_bytes.decode(’UTF-8’)[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
while True:
time.sleep(10)
```
![image](https://github.com/udayk01/network_f/assets/52235763/a016dba9-9772-4c57-a8ec-014187a0d89a)

![image](https://github.com/udayk01/network_f/assets/52235763/29177777-7e81-475d-9a64-226d23714e08)

## 2b-

![image](https://github.com/udayk01/network_f/assets/52235763/3cd051e3-aa70-4245-8192-3c010255248e)

After running the two commands,run the "ip address" command again we can notice that ip address are assigned.

![image](https://github.com/udayk01/network_f/assets/52235763/b685aca9-4159-4c8b-a0bc-47865d59790f)



