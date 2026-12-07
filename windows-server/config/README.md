# Windows Server/Host Configuration (Domain Controller, DNS, etc.)

## Initial Server Configuration
The initial configuration of a Windows Server virtual machine and 2 Windows 11 host virtual machines were created and networked through Proxmox.

![alt text](<Server Manager.png>)

The following roles and features were installed and configured on the Windows Server VM:

- AD DS
- DNS Server
- DHCP Server
- File Server
- Print Services

Windows Server was configured with a static IP as a domain controller through AD DS. Once configured as the domain controller, the Windows Server VM was also configured as a DNS server with DNS forwarding set to the network gateway.

## Initial Host Configuration
Windows 11 VMs were initially left as a standard configuration with the exception of joining them to the domain and signing in as a domain user.

## FTP Server
FTP server configured on Windows Server through the IIS service.

![alt text](<FTP Server.png>)