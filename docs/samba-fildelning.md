# Fildelning och behörigheter (Samba) – Skämt & Sido Transport AB

**Syfte:** Dela mappar på Linuxservern så att varje användare bara kommer åt det som behövs för jobbet (Least Privilege).

| | |
|---|---|
| Server | Ubuntu 26.04.1 LTS (VirtualBox), `192.168.0.173` |
| Tjänst | Samba (SMB), delning av `/srv/samba` |
| Princip | Användare i grupper, grupper får rättigheter. Aldrig enskilda personer. |

## Behörighetsmodell

| Mapp | Får skriva | Får bara läsa | Ingen åtkomst |
|---|---|---|---|
| Ledning | ledning | – | alla andra |
| Ekonomi | ekonomi | ledning | alla andra |
| IT | it | ledning | alla andra |
| Lager | lager | ledning | alla andra |
| Transport | transport | ledning | alla andra |
| Gemensam | anstallda | – | – |

## Steg 1: Grupper, användare och mappar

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

## Steg 2: Samba-inställningar

Filen `/etc/samba/smb.conf` (mappen Ekonomi som exempel, övriga följer samma mönster):

```ini
[global]
   workgroup = WORKGROUP
   netbios name = SKAMTSIDO
   security = user
   map to guest = never
   server min protocol = SMB2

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

Varje användare får ett Samba-lösenord med `sudo smbpasswd -a <användare>`. Kontrollera sedan inställningarna och starta om tjänsten:

```bash
testparm -s
sudo systemctl restart smbd
```

## Steg 3: Tester

| Test | Förväntat | Resultat |
|---|---|---|
| `ekonomichef` skapar mapp i Ekonomi | Lyckas | Lyckades, mappen syns i listan |
| `lagerchef` skapar mapp i Ekonomi | Nekas | `NT_STATUS_ACCESS_DENIED` |
| Windows: `ekonomichef` öppnar `\\192.168.0.173\Ekonomi` | Lyckas | Lyckades, mappen syns i Utforskaren |

```bash
smbclient //localhost/Ekonomi -U lagerchef -c "mkdir test-lager"
smbclient //localhost/Ekonomi -U ekonomichef -c "ls"
```

![Lagerchef nekas, ekonomichef lyckas](images/samba-ekonomichef-ok.png)

![Samba-mappen öppnad från Windows](images/samba-windows-ekonomi.png)

## Felsökning

| Problem | Orsak | Åtgärd |
|---|---|---|
| Samba varnade för för långt namn | Serverns hostname (`isman-VirtualBox`) är 16 tecken, max är 15 | `netbios name = SKAMTSIDO` i `[global]` |
| `NT_STATUS_LOGON_FAILURE` | Stavfel i användarnamnet (`ekonomuchef`) | Rätt namn skrevs (`ekonomichef`) |

`ACCESS_DENIED` betyder att inloggningen fungerade men mappen är inte tillåten. `LOGON_FAILURE` betyder att själva inloggningen misslyckades.