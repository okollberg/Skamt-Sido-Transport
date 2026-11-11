# Backup, återställning och härdning

Skämt & Sido Transport AB – driftdokumentation.

## 1. Översikt

Vi säkerhetskopierar Windows-servern (Active Directory) och Ubuntu-servern så att företaget kan komma tillbaka om en server går sönder. Backupen ligger alltid på två ställen.

| Parameter | Värde |
|---|---|
| Ansvarig | IT-ansvarig |
| Servrar | srv-dc01 (Windows Server 2025, 192.168.50.10) och Ubuntu-filserver (192.168.50.3) |
| Windows-backup | Windows Server Backup, System State (Active Directory, SYSVOL, registret), varje natt kl. 02:00 till volym `E:` |
| Kopia till Ubuntu | Jobbet `SkamtSidoBackup`, varje natt kl. 03:00, till Samba-delningen `[Backup]` |
| Ubuntu-backup | `tar`-arkiv av Samba-inställningar, `/srv/samba` och `/var/www/html`, varje natt kl. 02:00, sparas 7 dagar |

## 2. Backup av Windows Server

Windows Server Backup kan inte skriva direkt till en Samba-delning (felet *"not a remote shared folder"*). Därför tas backupen först på en lokal volym `E:`, och ett separat jobb kopierar den till Ubuntu.

```powershell
wbadmin start systemstatebackup -backupTarget:E: -quiet
```

Schemat skapades i Windows Server Backup (Backup Schedule): System state, varje dag kl. 02:00, mål `E:`.

![Schema i Windows Server Backup](images/backup-schema-wbs.png)

**Kopiering till Ubuntu.** Skriptet `C:\Scripts\backup.cmd` innehåller:

```
robocopy E:\WindowsImageBackup \\192.168.50.3\Backup\WindowsImageBackup /MIR /R:2 /W:5
```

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

```bash
sudo mkdir -p /backup && sudo chmod 700 /backup
sudo crontab -e
```

```
0 2 * * * tar -czf /backup/backup-$(date +\%F).tar.gz /etc/samba/smb.conf /var/lib/samba/private/passdb.tdb /srv/samba /var/www/html
30 2 * * * find /backup -name "backup-*.tar.gz" -mtime +7 -delete
```

![Backup skapad](images/backup-skapad.png)

## 4. Verifiering

| Kontroll | Resultat |
|---|---|
| `wbadmin get versions -backupTarget:E:` | Backup finns, kan återställa System State |
| `robocopy` till Ubuntu | 20 filer, 12,489 GB, 0 failed |
| `schtasks /query /tn SkamtSidoBackup /v /fo list` | Last Result 0 |
| Raderad webbsida återställd från Ubuntu-backupen | Fungerade |

![Backupkopia på Ubuntu](images/backup-ubuntu-kopia.png)

![Samba-anslutning från srv-dc01](images/backup-samba-anslutning.png)

**Återställningstest av Active Directory** (till en testmapp, utan att röra den riktiga servern):

```powershell
md C:\RestoreTest
wbadmin start recovery -version:11/11/2026-05:33 -backupTarget:E: -itemType:App -items:AD -recoveryTarget:C:\RestoreTest -quiet
dir "C:\RestoreTest\Active Directory\ntds"
```

Resultat: *The component ntds was successfully recovered.* Mappen innehåller `ntds.dit`.

![Active Directory återställd](images/backup-ad-aterstalld.png)

![Webbsidan återställd](images/backup-aterstallning.png)

## 5. Återställning vid katastrof

**srv-dc01 går sönder:** installera ny Windows Server med Windows Server Backup, hämta backupen från Ubuntu (`\\192.168.50.3\Backup\WindowsImageBackup`) med `robocopy`, starta i *Directory Services Restore Mode* och kör `wbadmin start systemstaterecovery -version:<version> -backupTarget:<enhet>:`.

**Ubuntu går sönder:** `sudo apt install -y samba acl apache2`, skapa användare och grupper igen, `sudo tar -xzf backup-DATUM.tar.gz -C /` och `sudo systemctl restart smbd apache2`.

## 6. Härdning av Ubuntu (CIS Benchmark)

| Åtgärd | Varför |
|---|---|
| Stängde av `avahi-daemon` och `cups` | Tjänster som en server inte behöver (portarna 5353 och 631) |
| Tog bort gammal brandväggsregel för 192.168.0.172 | Hörde till det tidigare nätverket |
| Stängde port 443 | Apache lyssnar bara på 80 |
| `smb ports = 445` i `smb.conf` | Stänger den gamla porten 139 |
| SSH: `PermitRootLogin No`, `MaxAuthTries 3`, `X11Forwarding no` | Ingen root-inloggning, färre försök, ingen onödig funktion |

**Öppna portar före:** 22, 80, 139, 445, 5353 och 631. **Efter:** 22 (SSH), 80 (webb) och 445 (Samba, bara från 192.168.50.10).

Verifiering: `sudo ss -tulpn`, `sudo ufw status numbered` och `sudo sshd -T | grep -E "permitrootlogin|maxauthtries|x11forwarding"`. Backupjobbet kördes igen efter härdningen och fungerade.

## Status

Version 1.0, 2026-11-11, aktiv driftrutin.

Återstår: första schemalagda körningen i Windows Server Backup (nästa körning 2026-11-12 02:00 servertid) och cron-jobbet på Ubuntu ska verifieras. Full återställning av System State (DSRM) har inte testats, bara återställning av AD-databasen till en testmapp.