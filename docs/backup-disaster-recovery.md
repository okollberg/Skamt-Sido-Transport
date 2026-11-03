# Backup och katastrofåterställning

**Syfte:** Spara det som är svårt att göra om på servern, och visa att det går att återställa.

**Vad sparas:** Samba-inställningar (`/etc/samba/smb.conf`), Sambas lösenord (`/var/lib/samba/private/passdb.tdb`), filerna i `/srv/samba` och webbsidan `/var/www/html`.

## Steg 1: Skapa backup

```bash
sudo tar -czf /backup/backup-$(date +%F).tar.gz /etc/samba/smb.conf /var/lib/samba/private/passdb.tdb /srv/samba /var/www/html
ls -lh /backup
```

Resultat: filen `backup-2026-11-03.tar.gz` skapades med datum i namnet.

![Backup skapad](images/backup-skapad.png)

## Steg 2: Testa återställning

Webbsidan raderades med flit och hämtades tillbaka från backupen.

```bash
sudo rm /var/www/html/index.html
sudo tar -xzf /backup/backup-2026-11-03.tar.gz -C / var/www/html/index.html
```

Resultat: webbsidan "Skämt & Sido Transport AB" fanns igen.

![Webbsidan återställd](images/backup-aterstallning.png)

## Om servern går sönder

1. Installera ny server och programmen: `sudo apt install -y samba acl apache2`
2. Skapa grupper och användare som i `samba-fildelning.md`.
3. Packa ut backupen: `sudo tar -xzf backup-DATUM.tar.gz -C /`
4. Starta om tjänsterna: `sudo systemctl restart smbd apache2`