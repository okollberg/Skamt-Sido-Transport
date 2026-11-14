# Serverinstallation och systemkonfiguration

## Syfte och ansvar

Denna dokumentation beskriver min installation och grundkonfiguration
av Windows Server för Skämt & Sido Transport AB.

Syftet är att skapa en domänkontrollant med Active Directory Domain
Services (AD DS) och DNS som grund för central hantering av
användarkonton, datorer och behörigheter.

## Virtuell server

| Inställning | Värde |
|---|---|
| Virtualiseringsplattform | VirtualBox |
| VM-namn | windowsserver2025 |
| Operativsystem | Windows Server 2025 Standard Evaluation |
| Installationsalternativ | Desktop Experience |
| RAM | 4096 MB |
| Processorer | 2 virtuella processorer |
| Virtuell disk | 50 GB |
| Nätverksläge | NAT Network |
| Nätverksnamn | NatNetwork |

## Grundkonfiguration

| Inställning | Värde |
|---|---|
| Servernamn | SRV-DC01 |
| IPv4-adress | 192.168.50.200 |
| Nätmask | 255.255.255.0 |
| Standardgateway | 192.168.50.1 |
| Föredragen DNS-server | 192.168.50.200 |
| Domännamn | skamtsido.local |
| NetBIOS-namn | SKAMTSIDO |
| Tidszon | Europeisk normaltid för Stockholm |

Servern tilldelades en fast IP-adress för att klienter och andra
servrar ska kunna hitta domän- och DNS-tjänsterna på samma adress.

Adressen 192.168.50.200 valdes eftersom Ubuntu2 redan använder
192.168.50.100. Detta undviker att dessa två servrar får samma IP-adress.

## Installation av AD DS och DNS

Efter installationen av Windows Server ändrades servernamnet till
SRV-DC01. Servern startades sedan om och fick en fast IPv4-adress.

I Server Manager öppnades Manage → Add Roles and Features.
Följande roller installerades tillsammans med administrationsverktygen:

- Active Directory Domain Services (AD DS).
- DNS Server.

AD DS används för central hantering av domänens användare,
datorer och grupper. DNS används bland annat för att datorerna
ska kunna hitta domänkontrollanten och domänens tjänster.

## Konfiguration som domänkontrollant

Efter rollinstallationen valdes
Promote this server to a domain controller.

En ny skog skapades med följande inställningar:

| Inställning | Värde |
|---|---|
| Deployment operation | Add a new forest |
| Root domain name | skamtsido.local |
| NetBIOS-namn | SKAMTSIDO |
| Forest functional level | Windows Server 2025 |
| Domain functional level | Windows Server 2025 |
| DNS Server | Aktiverad |
| Global Catalog | Aktiverad |
| Read-only domain controller | Nej |
| DNS delegation | Ingen |

Ett DSRM-lösenord angavs för återställningsläget.
Lösenordet dokumenteras inte i GitHub.

Standardsökvägarna behölls för AD-databasen, loggarna och SYSVOL.

Guiden visade en varning om att DNS-delegering inte kunde skapas.
Ingen delegering skapades eftersom detta är en fristående labbdomän
utan en överordnad DNS-zon som vi administrerar.

Konfigurationen slutfördes och servern startade om automatiskt.
Därefter gick det att logga in som SKAMTSIDO\Administrator.

## Verifiering av nätverkskonfiguration

På Windows Server kontrollerades nätverksinställningarna med:

```cmd
ipconfig /all
```

Servern hade IPv4-adressen 192.168.50.200 och nätmasken
255.255.255.0. Standardgateway var 192.168.50.1 och
DNS-server var 192.168.50.200.

Kontakten från Windows Server till Ubuntu2 testades med:

```cmd
ping 192.168.50.100
```

Testet gav fyra svar från Ubuntu2 och 0 procent paketförlust.
Det bekräftade IP-kontakt mellan servrarna, men verifierade
inte i sig att AD DS eller DNS fungerade.

## Verifiering i Active Directory

Active Directory Users and Computers kunde öppnas.
Under domänen skamtsido.local → Domain Controllers visades
SRV-DC01 med DC-typen GC (Global Catalog).

![Domänen och domänkontrollanten i ADUC](images/windows-server-ad-doman.jpg)

## Verifiering i DNS Manager

DNS Manager kunde öppnas. Under Forward Lookup Zones fanns
zonerna skamtsido.local och _msdcs.skamtsido.local.

A-posten för srv-dc01 pekade på serverns IP-adress
192.168.50.200. Domänzonen innehöll även SOA- och NS-poster
samt mapparna _sites, _tcp och _udp.

![DNS-zoner och serverns A-post](images/windows-server-dns-zoner.jpg)

## OU-struktur, grupper och testanvändare

Under skamtsido.local skapades OU:n SkamtSidoTransport med
underliggande OU:er för Ekonomi, Logistik, IT och Ledning.

Varje avdelning fick en global säkerhetsgrupp:
GG_Ekonomi, GG_Logistik, GG_IT och GG_Ledning.
Testanvändare skapades och lades till i respektive grupp.

## Windows-klient och domänanslutning

Den tidigare klienten WindowsLab hade Windows 11 Home och kunde
inte anslutas till AD-domänen. Därför skapades en ny virtuell
maskin, SkamtSido-Klient-Pro, med Windows 11 Pro.

Klienten fick datornamnet KLIENT01, 4096 MB RAM, två processorkärnor
och en dynamiskt allokerad virtuell disk med maximal storlek 80 GB.

Nätverkskortet anslöts till NAT Network med namnet NatNetwork.
Klienten fick IP-adress 192.168.50.103 via DHCP.
DNS ställdes manuellt till domänservern 192.168.50.200.

DNS-test visade att skamtsido.local pekade på 192.168.50.200.
En SRV-fråga hittade srv-dc01.skamtsido.local på LDAP-port 389.
En inledande timeout syntes i nslookup, men frågorna gav sedan svar.

## Felsökning av serverkopior

Vid inloggning upptäcktes att serverkopian skamtsidotransport
saknade avdelningarnas OU:er och testanvändare. Det tidigare
arbetet fanns på windowsserver2025.

Klienten hade anslutits till serverkopian utan testanvändarna.
KLIENT01 flyttades därför till WORKGROUP, startades om och
anslöts därefter till skamtsido.local på windowsserver2025.

Den aktiva servern för fortsatt arbete är windowsserver2025.
Kopian skamtsidotransport hålls avstängd eftersom serverkopiorna
har samma IP-adress och serveridentitet.

## Verifiering av domäninloggning

TestEko kunde logga in på KLIENT01 och byta lösenord vid första
inloggningen.

Följande kommandon användes på klienten:

    whoami
    hostname
    whoami /groups

Resultatet visade skamtsido\testeko, datornamnet KLIENT01 och
gruppmedlemskapet SKAMTSIDO\GG_Ekonomi.
KLIENT01 visades även under Computers i Active Directory.

![TestEkos gruppmedlemskap på klienten](images/windows-klient-testeko-grupper.jpg)

![KLIENT01 som datorkonto i Active Directory](images/windows-server-klient01-ad.jpg)

Verifieringen bekräftar domäninloggning och gruppmedlemskap.
Åtkomst till avdelningsmappar via AD-grupper har ännu inte testats.

## Linux – installation och systemkonfiguration
Ubuntu2 kördes som en virtuell maskin i VirtualBox och anslöts till
`NatNetwork`. Servern använde IP-adressen `192.168.50.100`.

Apache användes som webbserver för testsidan `transport.html`.
Samba konfigurerades för fildelning via SMB. Avdelningarnas
delade mappar låg under `/srv`.
Se [dokumentationen för Ubuntu2](ubuntu-freadon.md) för VM-inställningar, partitionering, Apache-installation och nätverksfelsökning.

### Verifiering av webbservern

Jag öppnade `http://192.168.50.100/transport.html` i webbläsaren.
Testsidan för Skämt & Sido Transport AB visades. Det bekräftade att
webbservern på Ubuntu2 levererade sidan via HTTP.

![Webbservertest på Ubuntu2](images/ubuntu2-webbserver-test.jpg)

## Backup och återställning

På `SRV-DC01` schemalade jag Windows Server Backup att säkerhetskopiera
`C:\BackupTest` varje dag kl. 23.30 till Samba-delningen
`\\192.168.50.100\backups` på Ubuntu2.

![Backupschemat har skapats](images/windows-server-backupschema-skapat.jpg)

### Rutin för kontroll och återställning

1. Kontrollera under **Local Backup** att **Last Backup** visar
   **Successful**. Kontrollera vid behov i loggen att den aktuella
   filen ingår i kopian.
2. Välj **Recover…**, välj rätt backupdatum och välj **Files and folders**.
3. Markera filen och återställ den till en separat mapp, exempelvis
   `C:\RestoreTest`, så att originalfilen finns kvar.
4. Öppna den återställda filen och kontrollera innehållet.

![Återställningsguiden visar Completed](images/windows-server-aterstallning-lyckades.jpg)

![Den återställda filen öpnnad i Anteckningar](images/windows-server-aterstalld-transport-fil.jpg)

### Resultat från labbtestet

Backupen den 13 november 2026 lyckades. Jag återställde testfilen
`transport.txt` till `C:\RestoreTest` och kontrollerade att den
innehöll texten ”Testfil för återställning”.

![Lyckad backup och logg som visar att transport.txt kopierades](images/windows-server-backup-logg.jpg)