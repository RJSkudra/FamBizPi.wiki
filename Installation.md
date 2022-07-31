_**Raspberry Pi Imager settings:**_  
* Set hostname: **_servpi_**
* Enable SSH: **_"Use password authentication"_** (used to connect and execute commands on the Pi from a different device)
* Set username and password (used for SSH login)
* Configure wireless LAN (only if you don't have a wired ethernet connection for the Pi)
* Set locale settings (useful for logging)
  
  
When the OS image has been written to the Pi boot device, remember to add a file in the boot partition with the name "ssh" (e.g. ssh.txt)!  
  
  
After the installation open Putty or Windows Powershell or any other software that can make SSH connections.
To connect to the Pi with Windows Powershell use the following command:  
`ssh pi@servpi`  
Write "Yes" and type the password that was configured in the first steps of the imaging tool.

When connected type in the Pi SSH console the following to update everything:  
`sudo apt update`  
`sudo apt upgrade`  
  