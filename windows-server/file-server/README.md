## File Share Configuration

File shares were configured through Windows Server by creating a shared folder and applying permissions through Global Security Groups:

![alt text](Shares.png)
![alt text](GSGs.png)
![alt text](Permissions-1.png)

After shares and GSGs were created, GPOs were configured with the following logon script for each folder:

> net use Z: /delete\
> net use Z: "\\\path\to\share"