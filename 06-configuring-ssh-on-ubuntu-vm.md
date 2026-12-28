Step-by-step instructions

1.Create a new Ubuntu VM on VMware ESXi if not already created.

![alt text](image-34.png)

2.Log into the Ubuntu VM using the console.

![alt text](image-35.png)

3.Run 'sudo apt update' to update the package list.

![alt text](image-36.png)

4.Install the SSH server by executing 'sudo apt install openssh-server'.

![alt text](image-37.png)

5.Check the status of the SSH service with 'sudo systemctl status ssh'.

![alt text](image-38.png)

6.Ensure the firewall allows SSH connections by running 'sudo ufw allow ssh'.

Take a screenshot of the SSH status and firewall rules.


![alt text](image-39.png)

