Start the Ubuntu VM and log in.

Perform a proper shutdown using the command 'sudo shutdown now'.
![alt text](image-49.png)

in virtualbox:
![alt text](image-47.png)

run command systemctl poweroff -i

Take a screenshot of the VM shutting down.
![alt text](image-50.png)

in virtualbox:
![alt text](image-48.png)

Once the VM is powered off, power it back on and log in again.

![alt text](image-51.png)

in virtualbox:


![alt text](image-52.png)


Use the power off option from the VMware ESXi interface to power off the VM without shutting it down properly.

![alt text](image-53.png)

Document the differences observed between the two methods.

Shutting down a virtual machine tells the guest operating system to close apps, flush disk writes, and stop cleanly, whereas powering off immediately cuts power to the VM like pulling the plug on a physical PC.


Aspect	                    Shut Down (Guest Shutdown)	                              
How it works                Sends an OS/ACPI shutdown signal (often via guest tools/integration services).needs
Data & file safety	        Safest; gives apps and services time to save and sync.	
Speed	                    Takes a moment while the OS exits.	
When to use	                Routine stops, updates, maintenance.	

Aspect                      Power Off (Force / Stop)
How it works	            Immediately stops the VM process without notifying the guest OS.
Data & file safety	        Risk of unsaved work loss, file-system issues, or disk checks on next boot.
Speed                       Instant.
When to use                 Frozen/unresponsive VMs, simulating a power loss, or quick snapshot resets.