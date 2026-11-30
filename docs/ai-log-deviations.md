## 1. Användningsfall / Syfte

AI användes som tekniskt stöd vid konfigurering och felsökning av Active Directory och Group Policy Objects i vår Windows Server-miljö.

Ett konkret användningsområde var konfigurering av automatiska nätverksenhetsmappningar för olika avdelningar i företaget Skämt & Sido Transport AB.

AI användes bland annat för att:
- Ta fram förslag på GPO-konfigurationer.
- Konfigurera Security Filtering.
- Begränsa nätverksenhetsmappningar till rätt säkerhetsgrupper.
- Felsöka varför GPO:er inte tillämpades korrekt.

## 2. Verktyg & Modell

- ChatGPT (GPT-6).

## 3. Prompt / Metod

Har inte kvar den exakta prompten men vi använde ChatGPT för att få instruktioner om hur GPO:er skulle konfigureras för automatisk mappning av nätverksenheter.

Vi gav AI:n information om vår OU-struktur, säkerhetsgrupper och nätverksresurser.

Under felsökningen fick vi bland annat rekommendationen att:

1. Ta bort `Authenticated Users` från Security Filtering.
2. Lägga till den relevanta säkerhetsgruppen, exempelvis `GG_IT`.

Rekommendationen testades i labbmiljön men ledde till att GPO:n inte fungerade som förväntat. Vi fortsatte därför felsökningen genom flera iterationer och ändrade konfigurationen.

## 4. Data som matats in

Underlaget bestod av:
- Information om Active Directory-strukturen.
- OU-struktur och säkerhetsgrupper.
- GPO-inställningar.
- Nätverkssökvägar till delade mappar.
- Fel och observationer från felsökningen.

Ingen känslig personinformation behövde användas. Informationen avsåg en fiktiv företagsmiljö och labbkonfigurationer.

## 5. Resultat & Värde

AI bidrog med vägledning och förslag på hur GPO:er kunde konfigureras och felsökas.

Efter att den ursprungliga rekommendationen inte fungerade hittade vi en lösning där `Authenticated Users` behölls i Security Filtering och Item-Level Targeting användes för att styra vilka användare som skulle få respektive nätverksenhet.

Detta gjorde att GPO:n fungerade som avsett i vår labbmiljö.

AI bidrog framför allt med:
- Snabbare felsökning genom konkreta förslag.
- Förståelse för GPO-konfiguration och säkerhetsfiltrering.
- En utgångspunkt för vidare undersökning och problemlösning.

## 6. Begränsningar & Lärdomar

Ett tydligt exempel på AI:ns begränsningar uppstod vid konfigureringen av Security Filtering för GPO-baserad enhetsmappning.

ChatGPT rekommenderade initialt att ta bort `Authenticated Users` och ersätta gruppen med den specifika säkerhetsgruppen, exempelvis `GG_IT`. Rekommendationen var ofullständig eftersom den inte tog hänsyn till hur Windows hämtar användarbaserade grupprinciper efter Microsofts säkerhetsuppdatering **MS16-072 (2016)**.

Uppdateringen innebar att datorns säkerhetskontext används vid hämtning av användarbaserade GPO:er. Datorobjektet behöver därför också ha läsbehörighet till GPO:n.

När `Authenticated Users` togs bort utan att ersättande läsbehörighet gavs till datorobjekten kunde GPO:n inte hämtas som förväntat.

Vi löste problemet genom att behålla `Authenticated Users` och använda Item-Level Targeting för att begränsa vilka användare som fick respektive nätverksenhet.

---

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
  
  ---  


# Mall för Dokumentation av AI-användning

## 1. Användningsfall / Syfte
Vad användes AI till?

Exempel:
- Infrastruktur
- Automatisk kodgranskning
- Kravspecifikationer
- Generering av testdata

## 2. Verktyg & Modell
Vilka AI-verktyg och modeller användes?

Exempel:
- ChatGPT (GPT-6)
- GitHub Copilot
- Claude
- Midjourney

## 3. Prompt / Metod
Vilka promptstrukturer eller systemprompter fungerade bäst?

Dokumentera:
- Hur prompten formulerades.
- Vilken kontext som gavs till AI:n.
- Om rollbeskrivningar användes.
- Om flera iterationer krävdes för att få önskat resultat.

## 4. Data som matats in
Vilken typ av information användes som underlag?

Exempel:
- Publik data.
- Anonymiserad kod.
- Syntetisk data.
- Konfigurationsfiler.

Ange om känslig information eller personuppgifter har använts.

## 5. Resultat & Värde
Vilket resultat gav AI-användningen?

Dokumentera:
- Hur mycket tid som sparades.
- Om kvaliteten förbättrades.
- Om arbetet blev mer effektivt.
- Vilket konkret värde AI bidrog med.

## 6. Begränsningar & Lärdomar
Vilka problem eller begränsningar upptäcktes?

Dokumentera:
- Var AI:n gav felaktiga svar.
- Vilka delar som krävde manuell korrigering.
- Om källkritisk granskning behövdes.
- Vad som kunde göras bättre vid nästa användning.