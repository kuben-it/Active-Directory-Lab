Her er oppsettet mitt. Du burde lage noe lignende for din egen AD-lab.

Server-VM:
* Name: DC1
* brukernavn: Administrator
* passord: ***
* IP: 192.168.10.1
* Subnet: 255.255.255.0
* Gateway: 192.168.10.1 (seg selv)
* DNS: 127.0.0.1
* DSRM password: ***
* domenenavn: minbedrift.local

DHCP:
- Start IP: 192.168.10.100
- End IP: 192.168.10.200
- Length: 24
- Subnet mask: 255.255.255.0

Klient-VM:
* Name: CL1
* brukernavn: CL1
* passord: 
* OS: Windows 11 Pro

Domenebruker 1:
* logon: tontro@minbedrift.local
* gruppe: Brukere
* passord: ***
