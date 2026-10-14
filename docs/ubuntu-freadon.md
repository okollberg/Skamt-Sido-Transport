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