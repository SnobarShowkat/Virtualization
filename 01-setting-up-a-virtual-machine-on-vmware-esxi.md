Steps to Create a Virtual Machine (VM) in VMware ESXi


VMware ESXi allows you to create and run multiple virtual machines (VMs) on a physical server. You can install Windows, Ubuntu Linux, or other operating systems.
Step 1: Log in to VMware ESXi

</Markdown>
![alt text](image.png)

1. Open Google Chrome on your computer.
2. Enter your ESXi server IP address:
https://ESXi-IP-Address/ui(192.168.1.115)
3. Enter your username (usually root).
4. Enter your password.
5. Click Log in.

Step 2: Create a New Virtual Machine

</Markdown>
![alt text](image-1.png)




1. Select Virtual Machines from the left menu.
2. Click Create / Register VM.
3. Select Create a new virtual machine.
4. Click Next.

Step 3: Configure VM Name and Operating System

</Markdown>
![alt text](image-2.png)






Enter the following details:
Setting	Example

VM Name	Ubuntu-Server

Compatibility	Default

Guest OS Family	Linux

Guest OS Version	Ubuntu Linux (64-bit)

Click Next.



Step 4: Select Storage

</Markdown>
![alt text](image-3.png)


1. Select the available datastore.
2. Check available storage space.
3. Click Next.

A datastore is the storage location where your VM files will be saved.

Step 5: Configure Virtual Hardware
</Markdown>
![alt text](image-4.png)

Configure the hardware:
Component	Recommended Ubuntu VM
CPU	2 vCPUs
RAM	4 GB
Hard Disk	40 GB
Network Adapter	VM Network
CD/DVD Drive	Ubuntu ISO

You can increase these resources depending on your server capacity.


Step 6: Upload Ubuntu ISO File
</Markdown>
![alt text](image-5.png)


Step 7: Attach ISO to VM
1. Open your VM settings.
2. Find CD/DVD Drive 1.
3. Select Datastore ISO File.
4. Browse and select your Ubuntu ISO.
5. Enable Connect at power on.
6. Click Save.

Step 8: Start the Virtual Machine

1. Select your newly created VM.
2. Click Power On.
3. Click Console.
4. Select Open browser console.
5. Ubuntu installation screen will appear.

Step 9: Install Ubuntu
Follow the Ubuntu installer:
1. Select language.
2. Configure keyboard.
3. Configure network.
4. Select storage.
5. Create username and password.
6. Complete installation.
7. Restart the VM.

Step 10: Enable SSH

After Ubuntu installation, open the Ubuntu terminal and execute:


sudo apt update

sudo apt install openssh-server -y



Enable SSH:

sudo systemctl enable ssh

sudo systemctl start ssh


Check SSH status:

sudo systemctl status ssh


Find the VM's IP address:

ip addr


From your Windows computer, connect using PowerShell:

ssh snobar_1@192.168.1.58


Replace the username and IP address with your VM's actual details.