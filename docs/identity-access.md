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

Under `Skamtosido` finns följande OU:

| OU | Syfte |
|---|---|
| `_Groups` | Central placering av avdelningarnas säkerhetsgrupper |
| `Users` | Samlad OU för företagets användarkonton |
| `Workstations` | Placering av företagets klientdatorer |

Under OU `Users` finns följande avdelningsspecifika OU:

| OU | Syfte |
|---|---|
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
| Claes Claesson | Ekonomi | `Users\Ekonomi` |
| Anders Andersson | IT | `Users\IT` |
| Erik Eriksson | Lager | `Users\Lager` |
| Bertil Bertilsson | Ledning | `Users\Ledning` |
| David Davidsson | Transport | `Users\Transport` |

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

## 5. Konfiguration och implementation

### 5.1 Skapa OU-struktur

OU-strukturen skapades i Active Directory Users and Computers.

1. Högerklicka på domänen `skamtosido.local`.
2. Välj New > Organizational Unit.
3. Skapa OU `Skamtosido`.
4. Skapa följande underliggande OU:
   - `_Groups`
   - `Users`
   - `Workstations`
5. Under OU `Users` skapas följande avdelningsspecifika OU:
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

Användarkontona skapades i respektive avdelnings OU under `Users`.

1. Högerklicka på aktuell avdelnings OU.
2. Välj New > User.
3. Ange användarens namn och inloggningsuppgifter.
4. Ange ett lösenord och konfigurera önskade kontoinställningar.

### 5.4 Tilldela gruppmedlemskap

Användarna tilldelades sina respektive avdelningsgrupper.

1. Öppna användarkontots Properties.
2. Gå till fliken Member Of.
3. Klicka på Add.
4. Lägg till aktuell GG-grupp.

## 6. Group Policy (GPO)

### 6.1 Drive Mapping  

Skapade och delade mappar för de olika avdelningarna.

1. Skapade avdelningsmappar på ad servern.
2. Högerklickade på respektive mapp och öppnade Properties → Sharing → Advanced Sharing.
3. Aktiverade Share this folder och angav avdelningens namn som Share name.
4. Under Permissions tilldelades respektive avdelningsgrupp Change och Read samt Administrators Full Control.
5. Under Security konfigurerades NTFS-behörigheter. Avdelningsgruppen fick Modify och Administrators samt SYSTEM behöll Full Control.
6. Stängde av arv av behörigheter.

![Fildelning](/docs/images/Fildelningmapp.png)  
![Fildelning2](/docs/images/Fildelningsmapp2.png)  

8. Öppnade Group Policy Management och skapade en ny GPO under Group Policy Objects för respektive avdelning tex "GPO_Ledning_Drivemapping"
9. Högerklickade på avdelningens OU under Users och valde Link an Existing GPO.
10. Öppnade GPO:n och gick till User Configuration → Preferences → Windows Settings → Drive Maps.
11. Högerklickade och valde New → Mapped Drive.
12. Angav Action `Update`, nätverkssökvägen till avdelningens delade mapp tex \\srv-dc01\Ledning samt önskad enhetsbokstav.
13. Aktiverade Reconnect.
14. Under Common aktiverades Item-Level Targeting och respektive avdelnings säkerhetsgrupp valdes.
15. Upprepade konfigurationen för respektive avdelning med rätt share, enhetsbokstav och säkerhetsgrupp.  

![gpooversikt](/docs/images/GPOoversikt.png)

### 6.2 Password Policy  

Vi valde att lägga en generell Password Policy som gäller för hela domänen samt en FGPP med lite högre säkerhetskrav för IT-avdelningen och dess administratörer.

#### Domain Password Policy

1. Öppnade Group Policy Management och redigerade Default Domain Policy.
2. Gick till Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy.
3. Konfigurerade lösenordsinställningar, bland annat minimum password length, password complexity och maximum password age.

Den generella policyn konfigurerades med följande inställningar:

| Inställning | Värde |
|---|---|
| Minimum password length | 14 tecken |
| Password complexity | Enabled |
| Enforce password history | 24 lösenord |
| Minimum password age | 1 dag |
| Maximum password age | 0 dagar (obegränsad) |
| Reversible encryption | Disabled |
| Account lockout threshold | 10 försök |
| Account lockout duration | 15 minuter |
| Reset account lockout counter | 15 minuter |

#### Fine-Grained Password Policy (IT)

5. Öppnade Active Directory Administrative Center och gick till System → Password Settings Container.
6. Skapade en ny Password Settings Policy.
7. Konfigurerade lösenordsinställningarna och angav maximum password age till 60 dagar.
8. Under Directly Applies lades säkerhetsgruppen `GG_IT`.  

Den FGPP konfigurerades med följande inställningar:

| Inställning | Värde |
|---|---|
| Precedence | 1 |
| Minimum password length | 20 tecken |
| Enforce password history | 24 lösenord |
| Password complexity | Enabled |
| Reversible encryption | Disabled |
| Minimum password age | 1 dag |
| Maximum password age | 90 dagar |
| Account lockout threshold | 5 försök |
| Reset failed logon attempts | 15 minuter |
| Account lockout duration | 15 minuter |
| Directly Applies To | GG_IT |  

