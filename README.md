# Active Directory-lab
Her finner du instruksjoner og eksempel-dokumentasjon for et Windows-basert nettverk av virtuelle maskiner ved hjelp av Active Directory Domain Services (AD DS). **Instruksjonene finner du i mappen "docs".**

## Arkitektur:
### Maskin 1. Domain Controller (DC1)
* OS: Windows Server
* Tjenester/roller: Active Directory, DNS, DHCP
* IP: 192.168.10.1

### Maskin 2. Klient (CL1)
* OS: Windows 10
* Tjenester/roller: DHCP-klienter, domene-medlemmer
* IP range: 192.168.10.100-200

### Virtuelt nettverk
* Private virtuell switch

## Læringsmål
Begreper du kan bruke og forklare når du har satt opp ditt eget system:
* AD, AD DS, DC
* DNS, DHCP
* Group Policy, Group Policy Object, Organizational Unit
* Brukeradministrasjon
* Tilgangsstyring
