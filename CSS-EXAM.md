# 20CYS282 System Security Lab 

K P Uday Krishna

[CB.SC.P2CYS23012]

## Login as a root user
### 1- Then create one user TIFACyournameone. 
 
2- Create a root-owned file Fib.txt at locations 

a.  /var/www/vusers/TIFACyournameone  

b. /var/www/vusers 

![1](https://github.com/udayk01/network_f/assets/52235763/2c270e17-2828-49ad-b886-497a92ef3f51)

![2](https://github.com/udayk01/network_f/assets/52235763/ded1ff68-d294-4bcc-a316-d773a15b1185)

### Write a setuid program (Fib.c) that will try to print the Fibonacci series for any given input number into a root-owned file Fib.txt. But printing is allowed only inside /var/www/vusers/TIFACyournameone/Fib.txt not in /var/www/vusers/Fib.txt. 

![Screenshot_2023-10-13_15_50_45](https://github.com/udayk01/network_f/assets/52235763/ed4604d0-645b-4786-ad4f-c5b1a4836a05)

![Screenshot_2023-10-13_15_50_49](https://github.com/udayk01/network_f/assets/52235763/b85575ce-7d10-4550-bb46-684bb0410401)

### Run the executable Fib and provide a Proof of Concept (POC) for Step 3

![Screenshot_2023-10-13_15_56_16](https://github.com/udayk01/network_f/assets/52235763/22c6a193-7793-4919-aaa6-311c8138595c)

### 5) Then create one sftp user TIFACyournametwo.

6) Create an environment that restricts the SFTP user TIFACyournametwo to the directory /var/www/vusers/TIFACyournametwo. 
 
7) Also, provide a POC to show that SFTP user TIFACyournametwo cannot access the location /var/www/vusers. 

8) Display the local and remote working directory. 

![5](https://github.com/udayk01/network_f/assets/52235763/b3d98fbb-136a-4862-9515-78343d89d907)

![6](https://github.com/udayk01/network_f/assets/52235763/68212dc0-3c1f-418d-a766-913304828f8f)

![7](https://github.com/udayk01/network_f/assets/52235763/a04d7f9a-6085-4b1a-bc67-f867eb5fd0d4)

![sshstart](https://github.com/udayk01/network_f/assets/52235763/406646b9-2cbe-4a5f-9cff-f022951f0af1)




