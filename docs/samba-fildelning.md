# Fildelning och behörigheter (Samba) – Skämt & Sido Transport AB

**Syfte:** Dela mappar på Linuxservern så att varje användare bara kommer åt det som behövs för jobbet (Least Privilege, kursmål 8).

| | |
|---|---|
| Server | Ubuntu 26.04.1 LTS (VirtualBox), `192.168.50.3` (LabbNet) |
| Tjänst | Samba (SMB), delning av `/srv/samba` |
| Princip | Användare i grupper, grupper får rättigheter. Aldrig enskilda personer. |

## 1. Behörighetsmodell

| Mapp | Får skriva | Får bara läsa | Ingen åtkomst |
|---|---|---|---|
| Ledning | ledning | – | alla andra |
| Ekonomi | ekonomi | ledning | alla andra |
| IT | it | ledning | alla andra |
| Lager | lager | ledning | alla andra |
| Transport | transport | ledning | alla andra |
| Gemensam | anstallda | – | – |

**Grupper och medlemmar**

| Grupp | Medlemmar |
|---|---|
| ekonomi | ekonomichef, ekonomiassistent |
| ledning | ekonomichef, vd, itchef, lagerchef, transportchef |
| lager | lagerchef |
| it | itchef, itsupport |

Cheferna är med i `ledning`. De kan därför läsa andra avdelningars mappar men bara skriva i sin egen.

## 2. Grupper, användare och mappar

```bash
sudo groupadd ekonomi
sudo groupadd ledning
sudo groupadd it
sudo groupadd lager
sudo groupadd transport
sudo groupadd anstallda

sudo useradd -m -s /bin/bash -G ekonomi,ledning,anstallda ekonomichef
sudo useradd -m -s /bin/bash -G lager,ledning,anstallda lagerchef

sudo mkdir -p /srv/samba/{Ledning,Ekonomi,IT,Lager,Transport,Gemensam}
sudo chown root:ekonomi /srv/samba/Ekonomi
sudo chmod 2770 /srv/samba/*
sudo setfacl -m g:ledning:rx /srv/samba/Ekonomi
sudo setfacl -d -m g:ledning:rx /srv/samba/Ekonomi
```

`2770` ger ägare och grupp full åtkomst, andra ingen åtkomst, och nya filer ärver mappens grupp. Övriga användare och mappar skapas på samma sätt.

## 3. Samba-inställningar

Filen `/etc/samba/smb.conf`. Mappen Ekonomi som exempel (alla mappar följer samma mönster):

```ini
[global]
   workgroup = WORKGROUP
   netbios name = SKAMTSIDO
   security = user
   map to guest = never
   server min protocol = SMB2
   smb ports = 445

[Ekonomi]
   path = /srv/samba/Ekonomi
   valid users = @ekonomi @ledning
   read list = @ledning
   write list = @ekonomi
   create mask = 0660
   directory mask = 2770
   force group = ekonomi
```

- `valid users`: vilka grupper som får ansluta.
- `read list` / `write list`: vem som får läsa respektive skriva.
- `map to guest = never`: ingen anonym åtkomst.
- `smb ports = 445`: bara port 445 används (port 139 är stängd, se `backup-disaster-recovery.md`).

Varje användare får ett Samba-lösenord med `sudo smbpasswd -a <användare>`. Kontrollera sedan inställningarna och starta om:

```bash
testparm -s
sudo systemctl restart smbd
```

Delningarna listas med `smbclient -L localhost -N`: Ledning, Ekonomi, IT, Lager, Transport, Gemensam och Backup (backupmappen beskrivs i `backup-disaster-recovery.md`).

## 4. Tester (2026-11-18)

| Test | Förväntat | Resultat |
|---|---|---|
| `ekonomichef` listar Ekonomi | Lyckas | Lyckades, mappen syns |
| `lagerchef` skapar mapp i Ekonomi | Nekas (läsrätt via ledning) | `NT_STATUS_ACCESS_DENIED` |
| `lagerchef` skapar mapp i Lager | Lyckas | Lyckades |
| `ekonomiassistent` öppnar Lager | Nekas helt | `tree connect failed: NT_STATUS_ACCESS_DENIED` |
| `itchef` skapar mapp i IT | Lyckas | Lyckades |
| `ekonomichef` skapar mapp i Gemensam | Lyckas | Lyckades |

```bash
smbclient //localhost/Ekonomi -U ekonomichef -c "ls"
smbclient //localhost/Ekonomi -U lagerchef -c "mkdir test-lager"
smbclient //localhost/Lager -U ekonomiassistent -c "ls"
```

![Ekonomichef kommer in](images/samba-ekonomichef-ok.png)

![Lagerchef nekas](images/samba-lagerchef-nekad.png)

![Flera mappar testade](images/samba-flera-mappar.png)

**Testade mappar:** Ekonomi, Lager, IT och Gemensam. Transport har samma regler men är inte testad separat, och Ledning är inte testad.

## 5. Felsökning

| Problem | Orsak | Åtgärd |
|---|---|---|
| Samba varnade för för långt namn | Serverns hostname (`isman-VirtualBox`) är 16 tecken, max är 15 | `netbios name = SKAMTSIDO` i `[global]` |
| `NT_STATUS_LOGON_FAILURE` | Stavfel i användarnamnet (`ekonomuchef`) | Rätt namn skrevs (`ekonomichef`) |
| `NT_STATUS_OBJECT_NAME_COLLISION` | Mappen fanns redan | Ingen åtgärd, testet hade redan lyckats |
| Klienterna nådde inte servern | Nätverket ändrades från 192.168.0.0/24 till LabbNet (192.168.50.0/24) | Använde `192.168.50.3` |

`ACCESS_DENIED` betyder att inloggningen fungerade men mappen eller åtgärden är inte tillåten. `LOGON_FAILURE` betyder att själva inloggningen misslyckades.

## 6. Begränsningar

- Sambas användare är lokala på Ubuntu och hanteras skilt från katalogtjänsten.