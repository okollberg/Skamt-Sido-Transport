# Ubuntu2 – VM-inställningar och snapshot

## Ubuntu2 – Freadons virtuella maskin

### VM-inställningar

| Inställning | Värde |
|---|---|
| Virtualiseringsprogram | VirtualBox |
| Maskinens namn | Ubuntu2 |
| Installerad Ubuntu-version | Ubuntu 26.04.1 LTS (Resolute Raccoon) |
| RAM | 4096 MB |
| Processorkärnor | 2 |
| Virtuell disk | 40 GB |
| Nätverksläge | NAT Network |
| Nätverksnamn | NatNetwork |

### Genomfört arbete

Jag förberedde Ubuntu2 i VirtualBox med 4096 MB RAM, två processorkärnor och en virtuell disk på 40 GB. Maskinen anslöts till NAT-nätverket NatNetwork.

Jag tog en snapshot den 13 oktober 2026 för att kunna återgå till det sparade tillståndet inför fortsatt arbete.

Den 14 oktober kontrollerade jag Ubuntu versionen, diskens partitioner, IP adresser, gateway och DNS inställningar med terminalkommandon. Ping till gateway lyckades med 0 % paketförlust och namnuppslagning för ubuntu.com fungerade. Jag upptäckte även att både en fast IPv4 adress och DHCP var aktiverade och dokumenterade detta för fortsatt kontroll.

### Snapshot

- Snapshotens namn: Ubuntu2 manuall installation klar och uppdaterad
- Datum och tid: 2026-10-13 kl. 22:12
- Sparat tillstånd: Enligt snapshotens namn var Ubuntu installerat och uppdaterat. Snapshoten togs som en återgångspunkt inför fortsatt arbete.
- Återställningstest: Ännu inte dokumenterat.

### Kontroller

Tester genomförda 2026-10-14:

- `ping -c 4 192.168.50.1`: Fyra paket skickades och fyra
  svar mottogs. 0 % paketförlust. Kontakt med gateway fungerade.
- `getent hosts ubuntu.com`: Returnerade IPv6-adresser.
  Namnuppslagning fungerade.

### Återstående arbete

- Kontrollera om Ubuntu ska använda enbart fast IP-adress eller DHCP.
- Verifiera var den andra IP-adressen och de extra DNS-servrarna kommer från.
- Ersätta den föråldrade inställningen gateway4 med en standardrutt och testa efter ändringen.
- Genomföra och dokumentera ett återställningstest av snapshoten.
- Lägga till skärmbilder som visar inställningar och testresultat.

### Disk och partitioner

Kontrollerat med: `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS`

| Partition | Storlek enligt lsblk | Filsystem | Monteringspunkt |
|---|---|---|---|
| sda1 | 1G | vfat | /boot/efi |
| sda2 | 954M | ext4 | /boot |
| sda3 | 9.3G | ext4 | /var |
| sda4 | 1.9G | ext4 | /tmp |
| sda5 | 26.8G | ext4 | / |

EFI-partitionen används vid uppstart. /boot innehåller uppstartsfiler,
/var används bland annat för loggar och /tmp för tillfälliga filer.
/ är systemets rotfilsystem.
### Nätverksinställningar

Kontrollerat med `ip -br addr` och `ip route`.

- Nätverkskort: enp0s3
- Status: UP
- IPv4-adresser: 192.168.50.3/24 och 192.168.50.100/24
- Gateway: 192.168.50.1
- Två IPv4-adresser upptäcktes: 192.168.50.3 och 192.168.50.100.
- Netplan har både den fasta adressen 192.168.50.3/24 och DHCP aktiverat.
- Den andra adressen, 192.168.50.100, kommer sannolikt från DHCP.
- DNS-servrar enligt nmcli: 1.1.1.1, 8.8.8.8, 9.9.9.9 och 149.112.112.112

### Uppföljning – nätverk och webbserver

Vid fortsatt felsökning rapporterade NetworkManager att den fasta
IP-adressen 192.168.50.3 redan användes. Jag ändrade därför
nätverksprofilen till automatisk IPv4-konfiguration med DHCP.

Ubuntu2 fick adressen 192.168.50.100. Internetanslutningen testades
med `ping -c 4 1.1.1.1`, vilket gav fyra svar och 0 % paketförlust.
DNS kontrollerades med `getent hosts ubuntu.com` och fungerade.

### Webbserver med Apache

Syftet är att kunna visa företagets interna webbsida från Ubuntu2.

Jag installerade Apache med `sudo apt install apache2`.
Tjänsten kontrollerades med `systemctl status apache2 --no-pager`
och visade `active (running)`.

Jag skapade företagets webbsida i `/var/www/html/transport.html`
med textredigeraren nano.

Sidan öppnades och fungerade i Firefox inne i Ubuntu2 på båda adresserna:

- http://127.0.0.1/transport.html
- http://192.168.50.100/transport.html

Testerna bekräftar att Apache levererar sidan lokalt i Ubuntu2.
Åtkomst från en annan maskin har ännu inte testats.

IP-adressen tilldelas för närvarande via DHCP och kan ändras.
En fast serveradress behöver planeras och kontrolleras så att
den inte krockar med andra enheter eller DHCP-tilldelningar.

### Testbild – webbserver i Ubuntu2

![Företagets webbsida visas via 192.168.50.100 i Ubuntu2](images/ubuntu2-webbserver-test.jpg)

### Bevis – IP-adresskonflikt

NetworkManagers logg från 22 oktober visar att 192.168.50.3
redan användes av en annan enhet. Därför kunde Ubuntu2 inte
aktivera adressen. Efter ändring till DHCP fick Ubuntu2
192.168.50.100 och nätverksanslutningen fungerade igen.

![NetworkManagers logg visar IP-adresskonflikten](images/ubuntu2-ip-konflikt.jpg)

### Kontroll av Apache-tjänsten

Kommandot `systemctl status apache2 --no-pager` visade
`active (running)`, vilket bekräftar att Apache kördes.

![Apache-tjänsten körs i Ubuntu2](images/ubuntu2-apache-status.jpg)

### Webbtest från Ubuntu-klient

Ubuntu-klienten kunde först inte nå Ubuntu2.
Klientens Adapter 1 använde Bridged Adapter, medan Ubuntu2
använde NAT Network med namnet NatNetwork.

Jag ändrade klientens Adapter 1 till samma NAT Network.
Därefter gav pingtestet mot 192.168.50.100 fyra svar
och 0 % paketförlust.

I klientens Firefox öppnade jag:
http://192.168.50.100/transport.html

Företagets webbsida visades. Detta bekräftar att webbservern
kunde nås från en annan virtuell maskin.

![Företagets webbsida visas från Ubuntu-klienten](images/ubuntu-klient-webbtest.jpg)

## Samba – fildelning och avdelningsbehörigheter

### Installation och struktur

Jag installerade Samba på Ubuntu2, som har IP-adressen
192.168.50.100. Servern används även som webbserver.

```bash
sudo apt update
sudo apt install samba
```

Jag skapade följande mappar och motsvarande Linux-grupper:

| Mapp | Grupp |
|---|---|
| /srv/samba/ledning | ledning |
| /srv/samba/ekonomi | ekonomi |
| /srv/samba/it | it |
| /srv/samba/logistik | logistik |

Mapparna ägs av root och respektive avdelningsgrupp.
Jag använde behörigheten 2770: ägaren och gruppen har full
åtkomst till mappen, medan övriga saknar åtkomst.
Setgid gör att nya filer och undermappar ärver mappens grupp.

### Användare och Samba-inställningar

Jag skapade två testanvändare:

- test_ekonomi tillhör gruppen ekonomi.
- test_logistik tillhör gruppen logistik.

Användarna skapades utan hemmapp och med inloggningsskalet
/usr/sbin/nologin. Jag registrerade dem även i Samba med
smbpasswd. Lösenorden dokumenteras inte i Git.

Jag lade till fyra delningar i /etc/samba/smb.conf.
Varje delning begränsas till motsvarande avdelningsgrupp.
Exempel för ekonomi:

```ini
[ekonomi]
   path = /srv/samba/ekonomi
   valid users = @ekonomi
   read only = no
   guest ok = no
   create mask = 0660
   directory mask = 2770
```

Jag kontrollerade inställningsfilen med testparm -s.
Resultatet var Loaded services file OK.

### Felsökning

Testparm varnade först för att serverns NetBIOS-namn var för
långt. Jag lade till netbios name = SIDOSRV01 under [global].
Vid nästa kontroll var namnvarningen borta.

Vid omstart visades en varning om att systemd behövde läsa
in tjänstedefinitionen igen. Jag körde:

```bash
sudo systemctl daemon-reload
sudo systemctl restart smbd
systemctl is-active smbd
```

Tjänsten visade active.

Ett anslutningsförsök med smbclient gav
NT_STATUS_CONNECTION_DISCONNECTED. Jag kontrollerade tjänsten
och journalctl-loggen. Orsaken kunde inte fastställas från
utdata, men ett senare försök med samma kommando lyckades.

### Verifiering från Ubuntu-klienten

Jag anslöt med appen Filer via SMB och testade följande:

| Användare | Test | Resultat |
|---|---|---|
| test_ekonomi | Skapa mappen klienttest i ekonomi | Lyckades |
| test_logistik | Skapa logistik-klienttest i logistik | Lyckades |

![Skrivtest i ekonomi](images/ubuntu-klient-samba-skrivtest.jpg)

![Skrivtest i logistik](images/ubuntu-klient-logistik-skrivtest.jpg)

Jag installerade också smbclient på klienten och kontrollerade
åtkomsten med samma användare mot två olika delningar:

```bash
smbclient //192.168.50.100/logistik -U test_logistik -c 'ls'
smbclient //192.168.50.100/ekonomi -U test_logistik -c 'ls'
```

Logistikmappen kunde listas och logistik-klienttest visades.
För ekonomimappen blev resultatet:

```text
tree connect failed: NT_STATUS_ACCESS_DENIED
```

![Nekad åtkomst till ekonomi](images/ubuntu-klient-samba-nekad-atkomst.jpg)

Det bekräftar att test_logistik kan nå sin egen avdelningsmapp
men nekas åtkomst till ekonomi.

### Kompletterande tester för ledning och IT

Jag skapade test_ledning i gruppen ledning och test_it i gruppen it.
Båda skapades utan hemmapp och med skalet /usr/sbin/nologin.
Jag registrerade dem i Samba med:

```bash
sudo smbpasswd -a test_ledning
sudo smbpasswd -a test_it
```

Från Ubuntu-klienten verifierade jag följande:

| Användare | Delning | Test | Resultat |
|---|---|---|---|
| test_ledning | ledning | Lista innehåll och skapa ledning-klienttest | Lyckades |
| test_it | it | Lista innehåll och skapa it-klienttest | Lyckades |
| test_it | ledning | Lista innehåll | NT_STATUS_ACCESS_DENIED |
| test_ledning | it | Lista innehåll | NT_STATUS_ACCESS_DENIED |

Skrivtesterna genomfördes med:

```bash
smbclient //192.168.50.100/ledning -U test_ledning -c 'mkdir ledning-klienttest; ls'
smbclient //192.168.50.100/it -U test_it -c 'mkdir it-klienttest; ls'
```

Testerna bekräftar att båda användarna kan skapa mappar i sin egen
delning och nekas åtkomst till den andra avdelningens delning.

### Bildbevis för ledning och IT

![Skrivtest för ledning](images/ubuntu-klient-ledning-skrivtest.jpg)

![Skrivtest för IT](images/ubuntu-klient-it-skrivtest.jpg)

![Nekad åtkomst mellan ledning och IT](images/ubuntu-klient-ledning-it-nekad-atkomst.jpg)

## Serverhärdning – brandvägg med UFW

Jag kontrollerade serverns lyssnande portar med sudo ss -tulnp.
Apache använde TCP 80 och Samba TCP 139 och 445.
Serverns IP-adress var 192.168.50.100/24.

UFW var först inaktiv. Jag konfigurerade brandväggen för att
neka inkommande trafik som standard och tillåta utgående trafik.
HTTP och direkt SMB tilläts från labbnätet 192.168.50.0/24:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.50.0/24 to any port 80 proto tcp
sudo ufw allow from 192.168.50.0/24 to any port 445 proto tcp
sudo ufw show added
sudo ufw enable
sudo ufw status verbose
```

Kontrollen visade Status: active. Brandväggen aktiverades
även för automatisk start vid systemstart.

![Aktiv brandvägg och regler](images/ubuntu2-ufw-status.jpg)

### Verifiering efter aktivering

Från Ubuntu-klienten testade jag SMB:

```bash
smbclient //192.168.50.100/it -U test_it -c 'ls'
```

Anslutningen lyckades och mappen it-klienttest visades.

![SMB efter aktivering av UFW](images/ubuntu-klient-smb-efter-ufw.jpg)

Jag laddade också om http://192.168.50.100 i klientens
webbläsare. Apache2:s standardsida visades.

![HTTP efter aktivering av UFW](images/ubuntu-klient-http-efter-ufw.jpg)

Testerna visar att HTTP och SMB fungerar från labbnätet
med brandväggen aktiv. Blockerad trafik har ännu inte
verifierats med ett separat anslutningstest.

## Serverhärdning – stänga av utskriftstjänster

Servern används för webb och fildelning och behöver inga utskriftstjänster. Därför stängde jag av CUPS och dess automatiska start för att minska antalet onödiga tjänster.

### Genomförande

```bash
sudo systemctl disable --now cups-browsed.service cups.service cups.socket cups.path
```

### Kontroll

```bash
systemctl is-active cups.service cups-browsed.service cups.socket cups.path
systemctl is-enabled cups.service cups-browsed.service cups.socket cups.path
systemctl is-active apache2 smbd
sudo ss -ltnp 'sport = :631'
```

Resultat:
- Alla fyra CUPS-enheter visade `inactive` och `disabled`.
- Apache och Samba visade `active`.
- Ingen tjänst lyssnade på TCP-port 631.

![CUPS stoppat och automatisk start avstängd](images/ubuntu2-cups-avstangt.jpg)

![Ingen lyssnande tjänst på TCP-port 631](images/ubuntu2-port631-stangd.jpg)