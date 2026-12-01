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