# Webbserver (Apache) – Skämt & Sido Transport AB

**Syfte:** Installera en webbserver på Linuxservern och visa en startsida från en annan dator i nätverket.

| | |
|---|---|
| Server | Ubuntu 26.04.1 LTS (VirtualBox), `192.168.0.173` |
| Nätverk | Bryggat nätkort (Wi-Fi), adress via DHCP |
| Klient | Windows, Edge och SSH |

## Steg 1: Installera Apache

```bash
sudo apt update
sudo apt install -y apache2
systemctl is-active apache2
```

Resultat: `active`, alltså att Apache körs.

![Apache installerad och aktiv](images/steg1-apache-aktiv.png)

## Steg 2: Skapa startsidan

```bash
sudo tee /var/www/html/index.html > /dev/null <<'EOF'
<!DOCTYPE html>
<html lang="sv">
<head><meta charset="UTF-8"><title>Skämt &amp; Sido Transport AB</title></head>
<body>
  <h1>Skämt &amp; Sido Transport AB</h1>
  <p>Välkommen! Den här webbservern körs på vår Linux-server (Apache).</p>
</body>
</html>
EOF
curl http://localhost
```

Resultat: `curl` visar vår HTML-kod, inte Apaches standardsida.

![Startsidan skapad och testad med curl](images/steg2-startsida-curl.png)

## Steg 3: Testa från Windows

I Edge på Windows: `http://192.168.0.173`

Resultat: sidan visas, så webbservern fungerar i nätverket.

![Startsidan visas i Edge på Windows](images/steg3-webbsida-edge.png)

## Felsökning

| Problem | Orsak | Åtgärd |
|---|---|---|
| Windows nådde inte servern | Servern låg på ett NAT-nätverk (`192.168.50.0/24`) som Windows inte kommer åt | Nätverkskortet ändrades till **Bryggat nätkort**. Servern fick `192.168.0.173` på samma nät som Windows. |
| `ssh` hängde sig | Kommandot kördes i Windows PowerShell ISE, som inte klarar lösenordsinloggning | Kördes i en vanlig terminal (VS Code). Vägen testades med `Test-NetConnection 192.168.0.173 -Port 22`. |
| Å, ä och ö visades fel | Sidan saknade teckenkodning | `<meta charset="UTF-8">` lades till. |