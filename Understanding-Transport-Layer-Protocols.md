# 1-
## a:  What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?

IP: 192.168.1.102

TCP Port No.: 1161

![image](https://github.com/udayk01/network_f/assets/52235763/20461b5f-dc44-4ef1-98c1-dfdb459588a2)

## b:  What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?

IP: 128.119.245.12

TCP Port No.: 80

![image](https://github.com/udayk01/network_f/assets/52235763/2d57dff3-a7fe-428e-909e-2cf32eda6a22)

## c:  What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?

Sequence Number: 0  Sequence number (Raw): 232129012

SYN FLAG SET is used to identify the segment as a SYN segment, ie the SYN flag is set to 1 and it indicates that this segment is a SYN segment.

![image](https://github.com/udayk01/network_f/assets/52235763/8fd9e531-737d-4fe4-b7cf-cd35c944aa80)

## d:  What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment?

Sequence Number: 0   Sequence number (Raw): 883061785

Acknowledgment Number: 1  Acknowledgement Number (Raw): 232129013

The value of the Acknowledgement field in the SYNACK segment is determined by gaia.cs.umass.edu by adding 1 to the initial sequence number of SYN segment from the client computer

The SYN flag and Acknowledgement flag in the segment are set to 1 and they indicate that this segment is a SYNACK segment.

![image](https://github.com/udayk01/network_f/assets/52235763/a9267af2-1191-4999-a761-2ba02d7bd2a0)

## e:  What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.

Sequence Number: 1  Sequence Number (Raw): 232129013

![image](https://github.com/udayk01/network_f/assets/52235763/2445cad7-d7a0-4ae9-ad04-3fec6e862ecd)

## f:  Plot the RTT graph using Wireshark.

![image](https://github.com/udayk01/network_f/assets/52235763/b177be1c-79b7-45fd-a980-a58275f7be3d)

## g:  What is the length of each of the first six TCP segments (HTTP POST)?

![image](https://github.com/udayk01/network_f/assets/52235763/0536c385-1ed2-4318-8d45-442d15c108b9)

## h:  Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?

For checking the retransmission status we check the iRTT Feild since they there is no change in the iRTT feild of any packet so we can say that there no packet retransmission.

![image](https://github.com/udayk01/network_f/assets/52235763/12c88251-2311-4475-b837-149a59d44667)

## i:  What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

![image](https://github.com/udayk01/network_f/assets/52235763/944ee19f-dad3-43b5-b91e-eb44bf2caae8)
![image](https://github.com/udayk01/network_f/assets/52235763/2f245fa8-2c3d-48a4-88dd-1e375d4fbe3b)


We can calculate throughput by using the following equation = totalbytestransferred/time










 



