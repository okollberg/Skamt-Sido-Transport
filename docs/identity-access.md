# Active Directory - Identity & Access

## 1. Översikt

Här beskriver vi hur vi har satt upp användare, grupper och OU-struktur i Active Directory för Skämt & Sido Transport AB.

Syftet är att samla företagets användare och grupper på ett strukturerat sätt och göra det enklare att hantera behörigheter. Grupperna kommer även att användas för att styra åtkomst till företagets fildelning.

## 2. Domänstruktur

Active Directory-domänen har skapats med följande domännamn:

| Parameter | Värde |
|---|---|
| Domännamn | `skamtosido.local` |
| Katalogtjänst | Active Directory Domain Services (AD DS) |
| OU-struktur | Avdelningsbaserad |
| Grupphantering | Globala säkerhetsgrupper (GG) |

### 2.1 Organisatoriska enheter (OU)

För att strukturera användarkonton och säkerhetsgrupper har en organisatorisk struktur skapats i Active Directory.

Under`skamtosido` finns följande OU:

| OU | Syfte |
|---|---|
| `_Groups` | Central placering av avdelningarnas säkerhetsgrupper |
| `Ekonomi` | Användarkonton tillhörande ekonomiavdelningen |
| `IT` | Användarkonton tillhörande IT-avdelningen |
| `Lager` | Användarkonton tillhörande lageravdelningen |
| `Ledning` | Användarkonton tillhörande företagsledningen |
| `Transport` | Användarkonton tillhörande transportavdelningen |

![OU-struktur](/docs/images/ad-ou-structure.png)  

![GG-groups](/docs/images/ad-gg_groups.png) 

OU-strukturen är upplagd för en tydlig organisering och förenkling av framtida administration av användare och grupper.

## 3. Användarkonton

Följande användarkonton har skapats och placerats i respektive avdelnings OU.

| Användare | Avdelning | OU |
|---|---|---|
| Claes Claesson | Ekonomi | `Ekonomi` |
| Anders Andersson | IT | `IT` |
| Erik Eriksson | Lager | `Lager` |
| Bertil Bertilsson | Ledning | `Ledning` |
| David Davidsson | Transport | `Transport` |

Användarkontona hanteras centralt genom Active Directory. Placeringen i respektive OU följer användarens organisatoriska avdelning.

## 4. Säkerhetsgrupper

För att möjliggöra central och gruppbaserad hantering av användare har globala säkerhetsgrupper (Global Groups) skapats för företagets avdelningar.

Samtliga grupper är placerade i OU `_Groups`.

| Gruppnamn | Avdelning | Medlem |
|---|---|---|
| `GG_Ekonomi` | Ekonomi | Claes Claesson |
| `GG_IT` | IT | Anders Andersson |
| `GG_Lager` | Lager | Erik Eriksson |
| `GG_Ledning` | Ledning | Bertil Bertilsson |
| `GG_Transport` | Transport | David Davidsson |


Användarna har tilldelats medlemskap i respektive avdelningsspecifik säkerhetsgrupp utifrån sin organisatoriska tillhörighet.

Genom att samla användarna i grupper blir det enklare att hantera behörigheter och göra ändringar när någon börjar, slutar eller byter avdelning.

## 5. Konfigueration och implementation  

### 5.1 Skapa OU-struktur  

OU-strukturen skapades i Active Directory Users and Computers.

1. Högerklicka på domänen `skamtosido.local`.
2. Välj New > Organizational Unit.
3. Skapa OU `skamtosido`.
4. Skapa följande underliggande OU:
   - `_Groups`
   - `Ekonomi`
   - `IT`
   - `Lager`
   - `Ledning`
   - `Transport`  

### 5.2 Skapa säkerhetsgrupper

Säkerhetsgrupperna skapades under OU `_Groups`.

1. Högerklicka på `_Groups`.
2. Välj New > Group.
3. Ange gruppnamn, exempelvis `GG_Ekonomi`.
4. Välj Group scope: Global.
5. Välj Group type: Security.
6. Upprepa för övriga avdelningar.  

### 5.3 Skapa användarkonton

Användarkontona skapades i respektive avdelnings OU.

1. Högerklicka på aktuell OU.
2. Välj New > User.
3. Ange användarens namn och inloggningsuppgifter.
4. Ange ett lösenord och konfigurera önskade kontoinställningar  

### 5.4 Tilldela gruppmedlemskap

Användarna tilldelades sina respektive avdelningsgrupper.

1. Öppna användarkontots Properties.
2. Gå till fliken Member Of.
3. Klicka på Add.
4. Lägg till aktuell GG-grupp.


## 6. Behörighetsmodell

Den implementerade gruppstrukturen är utformad för att stödja principen om minsta privilegium (*Least Privilege*).

Genom att organisera användare i avdelningsspecifika grupper kan framtida resursbehörigheter tilldelas grupper istället för enskilda användarkonton.

Detta ger en mer centraliserad och administrativt hanterbar behörighetsmodell.

### 6.1 Status för resursbehörigheter

Vid dokumentationstillfället har användarkonton, OU-struktur och säkerhetsgrupper etablerats i Active Directory.

Koppling mellan säkerhetsgrupper och fildelningsresurser har ännu inte implementerats. Tilldelning och verifiering av resursbehörigheter kommer att dokumenteras i samband med implementationen av företagets fildelningslösning.

## 7. Verifiering

Följande har verifierats i Active Directory Users and Computers:

- Domänen `skamtosido.local` är skapad.
- OU-strukturen är skapad enligt företagets avdelningsindelning.
- Avdelningsspecifika globala säkerhetsgrupper är skapade.
- Användarkonton är skapade och placerade i respektive avdelnings OU.
- Användarna är medlemmar i sina respektive avdelningsgrupper.

Återstår

-Koppla fildelning och fildelningsbehörigheter  
-Komplettera gruppstruktur
