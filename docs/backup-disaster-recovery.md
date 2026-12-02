# Backup och återställning

Skämt & Sido Transport AB – driftdokumentation.

## 1. Översikt

Vi säkerhetskopierar Windows-servern (Active Directory) och Ubuntu-servern så att företaget kan komma tillbaka om en server går sönder. Backupen ligger alltid på två ställen.

| Parameter | Värde |
|---|---|
| Ansvarig | IT-ansvarig / systemadministratör |
| Dokumentation | Detta dokument i Git-repot (`docs/`) |
| Servrar | srv-dc01 (Windows Server 2025, 192.168.50.10) och Ubuntu-filserver (192.168.50.3) |
| Windows-backup | Windows Server Backup, System State (Active Directory, SYSVOL, registret), varje natt kl. 02:00 till volym `E:` |
| Kopia till Ubuntu | Jobbet `SkamtSidoBackup`, varje natt kl. 03:00, till Samba-delningen `[Backup]` |
| Ubuntu-backup | `tar`-arkiv av Samba-inställningar, `/srv/samba` och `/var/www/html`. Tas för tillfället för hand. Planen är varje natt kl. 02:00 med cron, sparas 7 dagar |

**Kontrollrutin**

| När | Kontroll | Förväntat resultat |
|---|---|---|
| Dagligen | `schtasks /query /tn SkamtSidoBackup /v /fo list` | Last Result under 8 (3 = filer kopierades och gamla togs bort) |
| Dagligen | `wbadmin get versions -backupTarget:E:` | Ny version med System State |
| Månadsvis | `sudo ls -lh /srv/winbackup/WindowsImageBackup/srv-dc01` på Ubuntu | Kopian finns och storleken stämmer med E: |
| Kvartalsvis | Återställningstest av Active Directory (se avsnitt 4) | `ntds.dit` återställs |

## 2. Backup av Windows Server

Windows Server Backup kan inte skriva direkt till en Samba-delning (felet *"not a remote shared folder"*). Därför tas backupen först på en lokal volym `E:`, och ett separat jobb kopierar den till Ubuntu.

```powershell
wbadmin start systemstatebackup -backupTarget:E: -quiet
```

Schemat skapades i Windows Server Backup (Backup Schedule): System state, varje dag kl. 02:00, mål `E:`. `Get-WBPolicy` visar det: `SystemState : True` och `BMR : False`, alltså System State utan fullständig avbild av servern (bare metal recovery).

![Schemat visat med Get-WBPolicy: 02:00, mål E:, System State på](images/backup-schema-wbs.png)

**Kopiering till Ubuntu.** Skriptet `C:\Scripts\backup.cmd` innehåller:

```
robocopy E:\WindowsImageBackup \\192.168.50.3\Backup\WindowsImageBackup /MIR /R:2 /W:5
```

`/MIR` speglar mappen: Ubuntu får en exakt kopia av `E:`, och filer som inte längre finns på `E:` tas bort på Ubuntu.

Inloggningen sparas med `cmdkey` (lösenordet står inte i skriptet) och jobbet schemaläggs:

```powershell
cmdkey /add:192.168.50.3 /user:winbackup /pass
schtasks /create /tn SkamtSidoBackup /tr C:\Scripts\backup.cmd /sc daily /st 03:00 /ru Administrator /rp *
```

**Samba-delning på Ubuntu.** En egen delning och en egen användare (`winbackup`, utan inloggningsskal), så backupen inte delar behörigheter med företagets andra mappar. Brandväggen släpper in port 445 bara från srv-dc01.

```
[Backup]
   path = /srv/winbackup
   valid users = winbackup
   read only = No
```

## 3. Backup av Ubuntu

Backupen testades för hand första gången 2026-11-03 (bilden nedan) och på nytt 2026-12-02 med kommandot nedan. Det nya arkivet `backup-2026-12-02.tar.gz` innehåller `smb.conf`, `passdb.tdb`, alla mappar under `/srv/samba` och webbsidan. Schemaläggningen med cron är **inte inlagd än** (`sudo crontab -l` visar *no crontab for root*), så raderna längst ner är planen och inte aktiv drift.

```bash
sudo mkdir -p /backup && sudo chmod 700 /backup
sudo crontab -e
```

```
0 2 * * * tar -czf /backup/backup-$(date +\%F).tar.gz /etc/samba/smb.conf /var/lib/samba/private/passdb.tdb /srv/samba /var/www/html
30 2 * * * find /backup -name "backup-*.tar.gz" -mtime +7 -delete
```

![Första testet av Ubuntu-backupen, 2026-11-03](images/backup-skapad.png)

## 4. Verifiering

| Kontroll | Resultat |
|---|---|
| `wbadmin get versions -backupTarget:E:` | En version som kan återställa System State: 2026-12-01 20:30 (servertid, startad manuellt). Äldre versioner försvann när disken E: blev full |
| `schtasks /run /tn SkamtSidoBackup` | Kopian lades på Ubuntu i mappen `Backup 2026-12-02 043059`, cirka 12,6 GB ny data. Den gamla kopian från 2026-11-11 ersattes |
| `schtasks /query /tn SkamtSidoBackup /v /fo list` | Last Result 3 (robocopy: filer kopierades och gamla togs bort. Under 8 betyder lyckat) |
| `sudo tar -czf /backup/backup-$(date +%F).tar.gz ...` på Ubuntu (för hand) | Arkivet `backup-2026-12-02.tar.gz` skapades (3,0 KB). `tar -tzf` visade att det innehåller `smb.conf`, `passdb.tdb`, `/srv/samba` och `/var/www/html` |
| Raderad webbsida återställd från Ubuntu-backupen | Fungerade (testad med arkivet från 2026-11-03) |

![Backupkopia på Ubuntu](images/backup-ubuntu-kopia.png)

![Samba-anslutning från srv-dc01](images/backup-samba-anslutning.png)

**Återställningstest av Active Directory** (till en testmapp, utan att röra den riktiga servern):

```powershell
md C:\RestoreTest
wbadmin start recovery -version:11/11/2026-05:33 -backupTarget:E: -itemType:App -items:AD -recoveryTarget:C:\RestoreTest -quiet
dir "C:\RestoreTest\Active Directory\ntds"
```

Resultat: *The component ntds was successfully recovered.* Mappen innehåller `ntds.dit`.

Testet gjordes på backupen som togs 2026-11-10 kl. 21:33 (servertid). Den har versionsnumret `11/11/2026-05:33`, eftersom versionsnumret är 8 timmar före servertiden. Den versionen finns inte kvar efter att `E:` rensades, men samma kommando fungerar på den nya versionen genom att byta `-version` till den som `wbadmin get versions` visar.

![Active Directory återställd](images/backup-ad-aterstalld.png)

![Webbsidan återställd](images/backup-aterstallning.png)

## 5. Återställning vid katastrof

**srv-dc01 går sönder:** installera ny Windows Server med Windows Server Backup, hämta backupen från Ubuntu (`\\192.168.50.3\Backup\WindowsImageBackup`) med `robocopy`, starta i *Directory Services Restore Mode* och kör `wbadmin start systemstaterecovery -version:<version> -backupTarget:<enhet>:`.

**Ubuntu går sönder:** `sudo apt install -y samba acl apache2`, skapa användare och grupper igen, `sudo tar -xzf backup-DATUM.tar.gz -C /` och `sudo systemctl restart smbd apache2`.

## 6. Felsökning

Vi gick igenom två fel under arbetet:

| Fel | Orsak | Lösning |
|---|---|---|
| Backupen misslyckades | Disken `E:` var full (bara cirka 0,8 GB ledigt) | Tog bort den äldsta backupen med `wbadmin delete systemstatebackup -backupTarget:E: -deleteOldest` |
| `wbadmin` sa *"No backup was found"* | Datorn stängdes av mitt i en backup och katalogen blev trasig | Tog bort `E:\WindowsImageBackup` och körde en ny backup |

**Tidszon:** `wbadmin` visar versions-ID 8 timmar före servertiden (till exempel backup 20:30 har version `12/02/2026-04:30`), eftersom servern har en annan tidszon inställd. Klockslagen i detta dokument är servertid.

## Status

Version 1.2, 2026-12-02, aktiv driftrutin.

En ny System State-backup togs manuellt 2026-12-01 kl. 20:30 (servertid, klar cirka 21:40) och kopierades till Ubuntu kl. 22:16. Därmed finns Active Directory på tre ställen: originalet på `C:`, kopian på `E:` och kopian på Ubuntu. Ingen kopia ligger utanför labbmiljön (ingen offsite). Disken `E:` är bara cirka 16 GB och en backup är cirka 12,5 GB, så bara en version får plats åt gången. Vill man spara flera versioner behövs en större disk.

Natten till 2026-12-02 kördes ingen schemalagd backup, eftersom datorn gick i viloläge och VM:erna stod stilla. Ströminställningarna är ändrade så att datorn inte sover när laddaren sitter i, och serverklockan är rättad. Återstår: att se schemat köra en hel natt med servern påslagen, att schemalägga Ubuntu-backupen med cron (den är bara testad för hand) och att göra återställningstestet på den nya versionen. Full återställning av System State (DSRM) har inte testats, bara återställning av AD-databasen till en testmapp.