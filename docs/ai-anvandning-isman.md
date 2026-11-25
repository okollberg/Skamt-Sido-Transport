# Dokumentation av AI-användning – Isman

**Projekt:** Skämt & Sido Transport AB (Boiler Room)
**Ansvarsområde:** Backup och disaster recovery samt Samba-fildelning

## 1. Användningsfall / Syfte
Generativ AI användes som tekniskt stöd vid planering, felsökning och dokumentation av backup och återställning samt Samba-fildelning i en labbmiljö med Windows Server 2025 och Ubuntu.

AI användes för att:
- Planera backup av Windows Server (System State) med schemalagd körning och kopiering till Ubuntu via Samba.
- Utforma behörighetsmodellen i Samba (grupper, `valid users`, `read list`, `write list`, `chmod 2770`).
- Analysera felmeddelanden och felsöka tester från Windows och Ubuntu.
- Strukturera och granska driftdokumentationen.
- Stödja arbetet i Git (grenar, commits och pull requests).

## 2. Verktyg & Modell
Claude (Anthropic), modell Claude Sonnet 5.5. Inga andra AI-verktyg användes.

## 3. Prompt / Metod
AI användes för att granska och felsöka lösningar i projektet, inte som ersättning för egen verifiering. Jag förlitade mig inte på AI:ns svar utan felsökte och kontrollerade resultatet själv i miljön.

Metoden bestod av:
- **Underlag vid felsökning:** Felmeddelanden och kommandoutskrifter från terminalen (till exempel `NT_STATUS_ACCESS_DENIED`, `net use` fel 1219 och `git add`-fel) klistrades in för orsaksanalys.
- **Följdfrågor:** Frågorna ställdes tills orsaken till felet var förstådd och åtgärden kunde förklaras.
- **Egen felsökning:** Förslag från AI:n prövades i miljön, och när resultatet avvek analyserade jag utskrifterna själv och justerade lösningen.
- **Stegvis verifiering:** Varje förslag testades i den egna miljön innan nästa steg genomfördes.
- **Kontext:** Miljön angavs: Windows Server 2025 (`srv-dc01`), Ubuntu, nätet 192.168.50.0/24 samt aktuella användare och grupper.

**Exempel på prompter (språkligt rättade):**
1. ”Vore intressant att testa med en ny tom server och återställa den från en System State-backup (disaster recovery). Kan vi testa hela servern?”
2. ”Hur testar jag om Samba-fildelningen finns kvar?”
3. ”Börja om hela Samba-testet på Windows, jag vill ha bilder som bevis.”

Samtliga prompter sparades inte. De flesta uppgifter krävde flera iterationer: kommandot kördes, resultatet analyserades och lösningen justerades tillsammans med AI:n tills den fungerade.

## 4. Data som matats in
Underlaget bestod av:
- Konfiguration (delar av `smb.conf`) och kommandoutskrifter.
- Skärmdumpar från terminalen.
- Uppgiftstexten och egen dokumentation.

Inga lösenord matades in i chatten, utan skrevs direkt i terminalen. Ingen känslig information eller personuppgifter användes. Informationen avsåg en fiktiv företagsmiljö och labbkonfigurationer.

## 5. Resultat & Värde
AI bidrog framför allt med:
- Snabbare felsökning genom konkreta och prövbara förslag.
- Tydligare och mer strukturerad dokumentation.
- Bättre förståelse av konfigurationen i projektet, till exempel varför `2770` används i Samba-mapparna.

Tidsbesparingen uppskattas till ungefär 8 timmar: cirka 4 timmar för backup och återställning, cirka 2 timmar för Samba samt cirka 2 timmar för dokumentation och Git. Uppskattningen bygger på bedömd tidsåtgång utan stöd jämfört med faktisk tid, och är inte en mätning.

## 6. Begränsningar & Lärdomar
Ett tydligt exempel på AI:ns begränsningar: AI:n angav att användaren `lagerchef` inte var medlem i någon grupp. Det var felaktigt. Kontroll med `getent group` visade att användaren är medlem i gruppen `ledning` och har läsrättighet. Dokumentationen korrigerades efter kontrollen.

Ytterligare exempel:
- AI:n tolkade backupversionerna felaktigt (UTC-identifierare mot servertid). Detta kontrollerades mot `wbadmin get versions`.
- Ett kommando utan angiven sökväg (`du -sh`) gav 198 MB i stället för 13 GB.
- Långa PowerShell-kommandon var svåra att skriva manuellt, och korta kommandon fungerade bättre.

**Källkritisk granskning:** Jag litade inte blint på AI:ns svar. Varje förslag kontrollerades i den egna miljön med kommandon som `smbclient`, `getent group`, `wbadmin get versions` och `dir` på de återställda filerna, och jag felsökte själv när resultatet avvek. Endast det som verifierats dokumenterades som testat. Det som inte testats anges som ”inte testat” (till exempel full återställning med DSRM).

**Lärdom:** Varje påstående från AI:n ska verifieras direkt i miljön innan det förs in i dokumentationen.