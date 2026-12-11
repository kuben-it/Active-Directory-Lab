# Active Directory-lab

Her lærer du å bygge et lite bedriftsnettverk i Hyper-V: en **server** som styrer alt, og en **PC** som de ansatte bruker. Til slutt kan du logge inn på PC-en med ulike brukerkontoer, og serveren styrer hva brukerne får gjøre.

## Hva du bygger
```
                   Virtuell switch (Private)
               ┌───────────────┴────────────────┐
┌──────────────┴─────────────┐   ┌──────────────┴─────────────┐
│ DC1 (server-VM)            │   │ CL1 (klient-VM)            │
│ Windows Server             │   │ Windows 10 Pro             │
│ Kjører AD, DNS, og DHCP.   |---| Bruker tjenestene fra DC1. |
| Styrer mindbedrift.local.  │   │ Medlem av minbedrift.local │
│ Statisk IP 192.168.10.1    │   │ Får IP fra DC1:            │
│                            │   │ 192.168.10.100–200         │
└────────────────────────────┘   └────────────────────────────┘
```

Før du begynner trenger du ISO-filer for Windows Server og Windows 10. Spør en lærer hvis du ikke har dem.

## Slik gjør du det

Ta delene i rekkefølge (de ligger også under /docs):

1. [Hyper-V og virtuell switch](docs/1.%20Hyper-V%20og%20virtuell%20switch.md): sette opp Hyper-V og virtuell svitsj
2. [Domenekontroller](docs/2.%20Domenekontroller%20(Windows%20Server).md): sett opp DC1 (serveren)
3. [DHCP](docs/3.%20DHCP.md): la DC1 dele ut IP-adresser
4. [Brukeradministrasjon](docs/4.%20Brukeradministrasjon.md): Active Directory-funksjoner: brukere, OU-er og din første GPO
5. [Klienter](docs/5.%20Klienter.md): sett opp klient-maskinen (CL1) og meld den inn i domenet
6. [Testing](docs/6.%20Testing.md): sjekk at alt virker

## Du er ferdig når

- [ ] CL1 har fått IP-adresse fra DC1
- [ ] CL1 er med i domenet
- [ ] Du kan logge inn på CL1 med en domenebruker
- [ ] En GPO virker (f.eks. Kontrollpanel er blokkert)
- [ ] Du har skrevet din egen tekniske dokumentasjon med innlogginger, IPer, og annen viktig informasjon.

## Begreper du lærer
* AD, AD DS, DC
* DNS, DHCP
* Group Policy, Group Policy Object, Organizational Unit
* Brukeradministrasjon
* Tilgangsstyring

## Tips
* Se [feilsøking](docs/troubleshooting.md) hvis du står fast. Spør medelever, KI, og lærer.
* 💡 Lag et **checkpoint** i Hyper-V før du gjør noe du er usikker på.
* Dette er ekstremt relevant for fagbrev i IT-drift, særlig hvis du vil jobbe mer teknisk.
