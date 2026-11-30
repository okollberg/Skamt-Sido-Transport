# Server hardening

Servrarna härdas enligt grundläggande CIS Controls IG1 för att skapa en bra säkerhet i systemet utan att kräva ytterligare resurser i form av övervakning.

## Linux server härdning

CIS Ubuntu Linux 24.04 Benchmark Level 1

För att få ett referensvärde på utförd härdning körs `lynis audit system` före och efter.

Lynis hardening index innan härdning: 60 av 100

Lynis hardening index efter härdning: 68 av 100

### 8.1 Uppdateringar

Automatiska säkerhetsuppdateringar installeras och aktiveras med följande kommando,

```
sudo apt install -y unattended-upgrades apt-listchanges
sudo dpkg-reconfigure -plow unattended-upgrades
sudo apt autoremove --purge
```

`apt-listchanges` är ett tillägg som läser ändringsloggarna i uppdaterade paket och kan meddela om det har skett viktiga förändringar.

`-plow` parametern gör att unattenden-upgrades hanterar alla tillgängliga uppdateringar, inte bara de mest kritiska.

`autoremove`tar bort onödiga paket.

### 8.2 Brandvägg

Brandväggen `ufw` är konfigurerad och aktiverad med principen Default Deny (tillåt enbart nödvändig trafik som SSH/Samba).

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.50.0/24 to any port 445 proto tcp
sudo ufw allow from 192.168.50.0/24 to any port 2222 proto tcp
sudo ufw allow 443
sudo ufw allow 80
sudo ufw logging medium
sudo ufw enable
sudo ufw status verbose
```
Samba trafik på port 445 och SSH på port 2222 tillåts endast på det interna nätverket.
Port 443 och 80 öppnas för trafik till webservern.

`logging medium`Slår på loggning på mellannivå, vilket sparar information om blockerade paket och vissa tillåtna anslutningar i systemloggarna.

### 8.3 SSH 

SSH anslutning härdas i filen `/etc/ssh/sshd_config.d/99-hardening.conf`

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
PermitEmptyPasswords no
AllowGroups sshusers
MaxAuthTries 3
LoginGraceTime 30
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowTcpForwarding no
LogLevel VERBOSE
```
Raderna `PermitRootLogin no` till `AllowGroups sshusers` ställer in att endast ssh användare som är i gruppen sshusers kan logga in och inga andra. 

Raderna `MaxAuthTries 3` till `ClientAliveCountMax 2` sätter gränser på ssh anslutningen och kontrollerar att användaren är aktiv. 

`X11Forwarding no` stänger av möjligheten att skicka grafiska fönsterprogram, vilket minskar attackytan.

`AllowTcpForwarding no` förhindrar att användare använder servern som en proxy för att tunnla annan nätverkstrafik (port forwarding).

`LogLevel VERBOSE` gör loggarna mer detaljerade.

För att ställa om ssh porten till 2222 (som hänvisas i ufw konfigurationen) skapar vi en override-konfiguration för `ssh.socket`:  

`sudo systemctl edit ssh.socket`   
följande läggs till i filen (den tomma raden är till för att nollställa standard porten 22):  
```
[Socket]
ListenStream=
ListenStream=2222
```
Starta om ssh.socket för att det ska bli aktivt:
```
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

Om sshusers gruppen inte är skapad tidigare så läggs den till med följande kommando;  
(ersätt "sysadminkonto" med korrekt användare) 

```
sudo groupadd sshusers && sudo usermod -aG sshusers sysadminkonto
sudo sshd -t && sudo systemctl reload ssh
```
**OBS:** Lägg din publika nyckel i ~/.ssh/authorized_keys **innan** lösenordsinloggning stängs av.


### 8.4 Inaktivera onödiga tjänster

```
sudo ss -tulpn                                  
systemctl list-unit-files --state=enabled       
sudo systemctl disable --now avahi-daemon cups cups-browsed bluetooth ModemManager snapd 2>/dev/null
```
`sudo ss -tulpn` listar lyssnande portar
`systemctl list-unit-files` listar aktiverade tjänster
`sudo systemctl disable` stänger av tjänster

* `avahi-daemon` Används för mDNS/Zeroconf nätverksupptäckt. Det kan stängas av om klienterna ansluter via IP-adress, DNS eller vanlig Samba-upptäckt.
* `cups och cups-browsed` Behövs bara om man delar ut skrivare via nätverket.
* `bluetooth och ModemManager` Anslutning av bluetooth enheter och mobila bredband, det senare kan vara användbart om man har 5G anslutning som redundans alternativ, men inte i vårt fall.
* `snapd` är en programhanterare som vi inte använder (kontrollera först med `snap list`)
  

Ytterligare tjänster som kan stängas av för att optimera installationen:  

```
sudo systemctl disable --now gdm accounts-daemon colord rtkit-daemon switcheroo-control power-profiles-daemon wpa_supplicant
``` 

* `gdm & accounts-daemon` Det grafiska skrivbordet, servern körs utan skärm och skrivbordsmiljö för maximal prestanda och säkerhet.
* `colord & rtkit-daemon` Färghantering för bildskärmar och ljudprioritering.
* `switcheroo-control` Växling mellan dubbla grafikkort (finns bara på bärbara datorer).
* `power-profiles-daemon` Energisparlägen för bärbara datorer (på en server vill du inte att CPU:n stryps i onödan).
* `wpa_supplicant` Wi-Fi, en fysisk server ansluts alltid med nätverkskabel och trådlöst bör vara avstängt av säkerhetsskäl.




### 8.5 Installation av säkerhetstjänster

```
sudo apt install -y fail2ban auditd audispd-plugins apparmor-utils
sudo systemctl enable --now fail2ban auditd apparmor
```
* `fail2ban` Övervakar loggfiler i realtid och blockerar IP-adresser i brandväggen om någon försöker gissa lösenord (brute-force).
* `auditd` Linux inbyggda övervaknings- och revisionssystem. Det loggar i detalj vem som läser, ändrar eller kör specifika filer och kommandon.
* `apparmor`Ett säkerhetssystem som låser in program i "sandlådor". Även om en angripare lyckas hacka Nginx eller Samba hindrar AppArmor programmet från att komma åt andra delar av servern.

Auditd och Apparmor är möjligen överkurs då de skapar loggar som förutsätter ett lite mer aktivt säkerhetsarbete.

Konfiguration av fail2ban, lägg in följande i filen `/etc/fail2ban/jail.local`

```
[sshd]
enabled = true   
maxretry = 4
bantime = 1h
findtime = 10m
```
* `enabled = true` Aktiverar skyddet för SSH.
* `maxretry = 4` Tillåter max 4 misslyckade inloggningsförsök.
* `findtime = 10m` Räknar misslyckade försök under ett tidsfönster på 10 minuter.
* `bantime = 1h` Om någon misslyckas 4 gånger inom 10 minuter blockeras deras IP-adress i 1 timme.

Konfiguration av auditd, lägg in följande i filen `/etc/audit/rules.d/hardening.rules`

```
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k sudo
-w /etc/sudoers.d/ -p wa -k sudo
-w /etc/ssh/sshd_config -p wa -k sshd
-w /etc/samba/smb.conf -p wa -k samba
```

Aktivera med kommandot `sudo augenrules --load` 

* `-w` (watch) Vilken fil eller mapp som övervakas (t.ex. användarkonton, lösenordshashar, sudo-rättigheter, SSH-inställningar och din Samba-konfiguration).
* `-p wa` (permissions; write, attribute) Larmar och loggar så fort någon ändrar innehållet (w) eller ändrar rättigheter/ägare (a) på filen.
* `-k` (key) Sätter en sökbar etikett i loggen. Du kan sedan enkelt söka efter intrångsförsök eller ändringar med kommandot `sudo ausearch -k samba`


### 8.6 Ytterligare härdning av nätverk och kärnan

Lägg in följande i filen `/etc/sysctl.d/99-hardening.conf`

```
net.ipv4.ip_forward = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.all.log_martians = 1
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.tcp_syncookies = 1
kernel.randomize_va_space = 2
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
fs.suid_dumpable = 0
```
Aktivera med kommandot `sudo sysctl --system`

`net.ipv4.` är nätverksskydd, `kernel.`är kernelskydd och `fs.`är filsystemsskydd.  

* `ip_forward = 0` Stänger av vidarebefordran av trafik. Gör att din server inte kan utnyttjas som en router.
* `accept_redirects = 0 & send_redirects = 0` Hindrar angripare från att manipulera serverns routingtabell med falska ICMP-paket (Man-in-the-Middle-attacker).
* `accept_source_route = 0` Blockerar paket där avsändaren själv försöker bestämma exakt vilken väg paketet ska ta genom nätverket.
* `rp_filter = 1` Aktiverar Reverse Path Filtering, vilket stoppar IP-spoofing.
* `log_martians = 1` Loggar misstänkta paket med omöjliga/förfalskade avsändaradresser.
* `icmp_echo_ignore_broadcasts = 1` Ignorerar broadcast-pingar för att skydda mot så kallade Smurf-attacker.
* `tcp_syncookies = 1` Skyddar servern mot SYN-flood-attacker (krascha nätverket genom att öppna tusentals halvfärdiga anslutningar).

* `randomize_va_space = 2` Aktiverar full ASLR (Address Space Layout Randomization). Gör att program placeras på slumpmässiga platser i RAM-minnet, vilket gör det svårt för skadlig kod att utnyttja minnesbuggar.
* `kptr_restrict = 2` Döljer minnesadresser i Linux-kärnan så att inte ens root-användare eller loggar råkar läcka var känsliga kärnfunktioner ligger i minnet.
* `dmesg_restrict = 1` Hindrar vanliga användare från att läsa kärnans start- och hårdvaruloggar (dmesg), som annars kan avslöja sårbarheter.
* `protected_hardlinks = 1 & protected_symlinks = 1` Hindrar användare från att skapa genvägar till filer de inte äger, vilket täpper till vanliga säkerhetshål i delade mappar som /tmp.
* `suid_dumpable = 0` Förhindrar att program med höga rättigheter dumpar sitt RAM-minne till hårddisken om de kraschar (annars kan lösenord eller nycklar läcka ut i kraschfilen).




