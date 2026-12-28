![alt text](image-40.png)
initially ip adrress of ubuntu vm is  10.0.2.15, to chnage its ip to same network ,Access the network settings of the VM in VMware ESXi and set the network adapter to 'bridged' mode.

![alt text](image-41.png)

Log into the VM and check the assigned IP address using 'ip a'.

![alt text](image-42.png)

Ping the VM's IP address from the host machine to test connectivity.

![alt text](image-43.png)

If there is a connectivity issue, check the firewall status with 'sudo ufw status'.

![alt text](image-44.png)

run following commands:

sudo apt update

sudo apt install openssh-server

sudo ufw enable
type yes

now status is active as shown:

![alt text](image-45.png)


If necessary, disconnect any VPN and re-test the ping.


Document any issues encountered and how they were resolved:

![alt text](image-46.png)

Initially i had to enable virtualization in bios ,for that follow the given below steps:
Step 1:
Open system settings
Select System -->Recovery
Find advanced startup
Click restart now
Select Troubleshoot --> Advances options --> UEFI Firmware Settings
Click Restart
Step2:Enable Virtualization
Go to configuration tab
Find intel Virtualization Technology
Change it from disabled to enabled.
Press Fn+F10 to save your changes and restart.