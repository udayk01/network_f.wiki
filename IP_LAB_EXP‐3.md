# 1
  1- Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?
     
The browser and the server seems to be running in HTTP 1.1 as per my observation.
![image](https://github.com/udayk01/network_f/assets/52235763/caa79b08-5d59-450b-9322-d99be69a1ba1)

  2- What languages (if any) do your browser indicate that it can accept to the server? 

Languages used:-  en-US
![image](https://github.com/udayk01/network_f/assets/52235763/546adbc9-ad98-4a94-be8a-ff2641889778)

  3- What is the IP address of your computer? Of the gaia.cs.umass.edu server? 

MY IP- 192.168.190.138 
Destination IP (gaia.cs.umass.edu)- 128.119.245.12
![image](https://github.com/udayk01/network_f/assets/52235763/5700deca-cfc6-41df-a678-05d63e1c070a)

  4- What is the status code returned from the server to your browser? 

Status Code- 200
![image](https://github.com/udayk01/network_f/assets/52235763/8d4cb713-1b3f-441d-8478-cab9d2963747)

  5- When was the HTML file that you are retrieving last modified at the server?

Last Modified- Sat, 05 Aug 2023 05:59:02 GMT
![image](https://github.com/udayk01/network_f/assets/52235763/c0ff7964-f97b-4971-8528-12ed6c83bea6)

  6- How many bytes of content are being returned to your browser?

Data Bytes- 128 Bytes
![image](https://github.com/udayk01/network_f/assets/52235763/e90cfc12-2236-4077-a664-bfdf9731898b)

  7- By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.

No, as the content displayed in both the line based header and webpage are similar, we can say that all contents are displayed and none of them are encrypted. 
![image](https://github.com/udayk01/network_f/assets/52235763/fa82c169-e77e-4b8c-b669-8ba6f82d83df)


# 2
  8- Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE” line in the HTTP GET? 

NO,
![image](https://github.com/udayk01/network_f/assets/52235763/34bea476-469d-4281-9fcc-747d54de8682)

  9- Inspect the contents of the server response. Did the server explicitly return the contents of the file? How can you tell? 

Yes, the server returned all the contents, since the content is visible in the Line-Based text data. 
![image](https://github.com/udayk01/network_f/assets/52235763/3181db83-f707-40ef-94e4-e9be8c5c2d2f)







