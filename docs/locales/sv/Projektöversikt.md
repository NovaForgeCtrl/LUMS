# LUMS

**Linux-uppdateringshantering utan brus.**

## Komma igång

LUMS hanterar Linux-uppdateringar centralt. En server visar klienter, installerad
programvara och tillgängliga uppdateringar. En agent på varje hanterad Linux-dator
utför godkända paketåtgärder med datorns pakethanterare. LUMS ersätter inte
APT på Debian/Ubuntu eller pacman på Arch Linux.

**Använder du bara en befintlig LUMS-installation?** Öppna webbadressen som
administratören har gett dig och logga in med ditt eget konto. Om en funktion
saknas kan det bero på att ditt konto inte har behörighet att använda den.
Fråga din administratör om hjälp; dela inte ditt konto eller använd en
klienttoken som webbkonto lösenord.

**Installerar eller driftar du LUMS?** Börja med
[installationsguiden](../../../install.md), läs sedan
[administrationsguiden](../../../administration.md). Om något går fel, använd
[felsökningsguiden](../../../troubleshooting.md). Dessa detaljerade tekniska guider
underhålls på engelska; översatta guider listas i
[`docs/README.md`](../../../docs/README.md). Omkodningen kan variera, så använd
den engelska källan när en lokaliserad procedur är ofullständig eller skiljer sig.
En testförfattning eller en framgångsrikt byggd Docker-avbildning är **inte** en
produktionsinstallation. En produktionsdistribution behöver också HTTPS, en
skyddad applikationshemlighet, beständig data, verifierade säkerhetskopior och
en härdad container. Kopiera inte produktionskommandon förrän du har
kontrollerat deras platshållare och lagringssökvägar mot din egen installation.

### Webbgränssnittets språk

Webbgränssnittet erbjuder tyska, engelska (US och UK), franska, spanska,
förenklad kinesiska, japanska, polska, svenska, norska (Bokmål) och finska.
Välj ett språk från det övre högra hörnet på inloggningssidan. Om du inte
väljer ett försöker LUMS använda webbläsarens språk; efter inloggning får ett
språk som sparats på ditt konto företräde. Viss teknisk eller dynamisk text
kan förbli på sitt ursprungsspråk när en översättning inte är tillgänglig.
Markdown-guider är skilda från webbgränssnittet och översätts inte automatiskt.

---

LUMS är en Linux-uppdateringshanteringsserver utformad för att tillhandahålla
kontrollerad, revisionsbar och säker program- och uppdateringshantering för
Linux-klienter.

I stället för att förlita sig på okontrollerad klientsidig uppdateringsaktivitet
tillhandahåller LUMS ett centralt hanteringslager för programvaruinventering,
uppdateringsdetektering, paketoperationer, uppdateringsjobb, körningsövervakning
och resultatrapportering.

LUMS är utformat för miljöer där uppdateringar ska vara **synliga, kontrollerade,
spårbara och återhemtabara**.

---

LUMS (**Linux Update Management Server**) består av en central server och lätta
Linux-klienter.

Servern tillhandahåller administrationsgränssnittet, API, autentisering,
auktorisering, jobbhantering, granskningsloggning och beständigt tillstånd.

Klientsidans agent utför lokala pakethanteringsoperationer och rapporterar
resultaten tillbaka till servern.

Den grundläggande arkitekturen är:

```text
                    ┌──────────────────────┐
                    │      Web Browser      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │     LUMS Server      │
                    │                      │
                    │ Web UI / API         │
                    │ Authentication       │
                    │ RBAC                 │
                    │ Job Management       │
                    │ Audit Logging        │
                    │ SQLite               │
                    └──────────┬───────────┘
                               │
                         HTTPS / API
                               │
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
      ┌─────────────────┐             ┌─────────────────┐
      │   Linux Client  │             │   Linux Client  │
      │                 │             │                 │
      │ LUMS Agent      │             │ LUMS Agent      │
      │ Package Manager │             │ Package Manager │
      │ Watcher         │             │ Watcher         │
      └─────────────────┘             └─────────────────┘
```

---

## Varför LUMS?

Linux-system tillhandahåller redan utmärkta pakethanteringsverktyg.

LUMS försöker inte ersätta dem.

I stället tillhandahåller LUMS ett hanteringslager omkring dessa verktyg så att
administratörer centralt kan svara på frågor som:

* Vilka klienter finns?
* Vilken programvara är installerad?
* Vilka uppdateringar är tillgängliga?
* Vilka paket bör installeras eller avinstalleras?
* Vilka uppdateringsjobb körs?
* Vad hände under en uppdatering?
* Rapporterade klienten resultatet framgångsrikt?
* Krävdes en omstart?
* Kan ett avbrutit jobb återhämta sig säkert?
* Vem initierade en administrativ åtgärd?

Målet är inte att dölja den underliggande Linux-pakethanteraren.

Målet är att göra dess drift **hanterad och revisionsbar**.

---

## Huvudsakliga funktioner

### Klienthantering

LUMS underhåller registrerade Linux-klienter och deras autentiseringstillstånd.

Varje klient får en individuell autentiseringstoken.

Klienttokens lagras inte som klartextuppgifter. Servern lagrar en SHA-256-digest
och validerar inkommande klientautentisering mot den digestet.

Administratörer kan:

* registrera klienter
* inaktivera klienter
* rotera klienttokens
* inspektera klientstatus
* övervaka klientrapportering
* visa klienttelemetri (CPU, minne, nätverk när telemetri är aktiverat)

---

### Programvaruinventering

Klienter rapporterar sin installerade programvara till LUMS-servern.

Servern lagrar inventeringen och exponerar den genom hanteringsgränssnittet.

Vyn för installerad programvara är avsiktligt åtskild från pakethanteringssökning.

Detta gör att administratörer och skrivskyddade användare kan inspektera installerad
programvara utan att automatiskt exponera pakethanteringsoperationer.

---

### Flottttelemetri och hälsopanel

Det valfria telemetrisystemet övervakar CPU-användning, minnesanvändning och
nätverkstrafik över flottan.

Panelen `/health` tillhandahåller:

* Realtidsklientstatus (online, okänd, offline)
* CPU- och minnesanvändningsdiagram (linje, yta eller ringmätare för aktuellt värde)
* Nätverkstraffikövervakning (mottagna/sända byte per sekund)
* Historiska vyer för 1 timme, 24 timmar och 7 dagar
* Klientfiltrering (efter status, inaktuell telemetri, hög belastning)
* Sökbar klientlista med sorterbara kolumner
* Automatisk datauppdatering var femte sekund
* Status för senaste säkerhetskopia

Telemetridata behålls i 7 dagar. Telemetriinsändning sker ungefär var femte sekund
när agentens systemd-timer är aktiverad och klienten kan nå servern.

---

### Temasystem

LUMS innehåller ett valfritt temasystem som tillhandahåller sex visuella teman:

* **standard** - standardgränssnittet för LUMS
* **LUMSStadium** - alternativt företagstema
* **golf** - lugn estetik
* **nerd** - utvecklarfokuserat tema
* **geek** - tekniskt tema
* **admin** - administratörsspecifikt tema

Teman är enbart visuell presentation och ändrar inte autentisering, auktorisering,
uppdateringskörning eller säkerhetskontroller. Temainställningen lagras i webbläsarens
lokala lagring och sparas mellan sessioner.

---

### Uppdateringsinventering

Klienter bestämmer periodiskt om paketuppdateringar är tillgängliga.

Servern lagrar den rapporterade uppdateringsinformationen och gör den tillgänglig
för behöriga användare.

Uppdateringsinformation kan användas som grund för kontrollerade uppdateringsjobb.

---

### Pakethantering

LUMS tillhandahåller pakethanteringsoperationer genom klientagenten.

Paketoperationer som stöds inkluderar:

* `INSTALL_PACKAGE`
* `REMOVE_PACKAGE`
* `UPDATE_PACKAGE`
* `UPDATE_SYSTEM`

Pakethanteringsskiktet abstraherar den underliggande pakethanteraren.

Pakethanterare som för närvarande stöds är:

* **Debian / Ubuntu:** APT / dpkg
* **Arch Linux:** pacman

Paketsökning är också tillgänglig genom LUMS.

Sökförfrågningar skickas till målklienten, körs med den lokala pakethanteraren
och returneras till servern för visning.

---

### Uppdateringsjobb

Uppdateringsoperationer representeras som beständiga jobb.

Ett jobb kan innehålla en eller flera paketoperationer och underhåller ett
serverskidans körningstillstånd.

Den allmänna livscykeln är:

```text
VÄNTAR
   │
   ▼
KÖRS
   │
   ├──────────────► LYCKADES
   │
   └──────────────► MISSLYCKADES
```

Resultat på paketnivå spåras oberoende så att avbrutna jobb kan återhämtas
utan att behöva upprepa operationer som redan slutfördes framgångsrikt.

---

### Kontrollerad körning

LUMS kör inte godtyckliga skalkommandon som tillhandahålls av webbgränssnittet.

Servern skapar strukturerade jobb med validerade åtgärder och paketnamn.

Klientagenten mappar dessa åtgärder till motsvarande lokala pakethanteringsoperation.

Detta skapar en avsiktlig gräns mellan:

```text
Webbgränssnittet
   ↓
API
   ↓
Validerat jobb
   ↓
Agent
   ↓
Pakethanterare
```

---

### Vilande-medveten körning

LUMS kan skjuta upp uppdateringskörningen medan en klient anses vara aktiv.

Det aktuella tröskelvärdet för inaktivitet är **300 sekunder**.

Där det stöds använder agenten den lokala systemets session/viloinformation genom `loginctl`.

Om vilodetektion inte är tillgänglig låtsas LUMS inte att klienten är vilande.

Denna skillnad är viktig eftersom **okänt vilotillstånd är inte detsamma som bekräftat vilotillstånd**.

---

### Jobbåterhämtning

Uppdateringsjobb är utformade för att överleva avbrott.

Servern underhåller beständigt tillstånd för jobb och paketposter.

Vid återhämtning körs redan framgångsrika paketposter inte onödigt igen.

Detta ger en checkpointliknande körningsmodell för multipaketoperationer.

Målet är:

> **Återhämta jobbet, inte blindt starta om hela jobbet.**

---

### Omstartsdetektion

Vissa paketoperationer kan kräva en systemomstart.

LUMS behandlar därför omstartsdetektion som en del av uppdateringsresultatshantering
snarare än att anta att en framgångsrik pakethanterarexit alltid innebär att systemet
är fullt operativt.

Klienten rapporterar det detekterade omstartsbehovet tillbaka till servern.

---

### Klientautentisering

Klientkommunikation autentiseras med hjälp av token per klient.

Tokens är:

* individuellt tilldelad
* roterbar
* lagras serverskidans endast som SHA-256-digester
* validerad före godkännande av klientrapporter

Tokenrotation gör det möjligt för en administratör att ogiltigförklara ett tidigare
utfärdat klientautentiseringsuppgifter utan att behöva återskapa klienten.

---

### Larmhantering

LUMS har ett API för larmhantering och en grundläggande panel för lagrade larmposter.
Administratörer kan hantera regler, utlösa larm manuellt samt kvittera, lösa eller
manuellt eskalera ett aktivt larm. Villkor och tröskelvärden lagras som konfiguration,
men servern utvärderar dem inte automatiskt mot telemetri. E-post-, Slack-, PagerDuty-
och generiska webhookintegrationer är inte tillgängliga via API:t, och massradering är
avstängd för att bevara historiken. Se [implementationens gränser för larmhantering](Larmhantering.md).

---

### Revisionsbarhet

Administrativa och säkerhetskritiska åtgärder registreras genom LUMS
granskningsloggssystem.

Granskningsspåret är avsett att svara på:

```text
Vem?
Vad?
När?
Mot vilket objekt?
Med vilket resultat?
```

Detta inkluderar säkerhetskänsliga operationer såsom autentiseringsrelaterade åtgärder,
klienthantering, användarhantering och skapande av uppdateringsjobb.

---

## Designprincip

LUMS följer en enkel princip:

> **Gör Linux-uppdateringshantering synlig, kontrollerad, återhemtningsbar och
> revisionsbar — utan att dölja de Linux-verktyg som finns under ytan.**

## Arkitektur

LUMS separerar hantering, körning och beständighet in i klart definierade komponenter.

Servern är ansvarig för orkestrering och policy.

Klienten är ansvarig för lokal systeminteraktion.

Pakethanteraren är fortfarande ansvarig för att faktiskt installera, avinstallera
eller uppdatera programvara.

Denna separation är avsiktlig.

```text
Webbläsare
   │
   │ HTTPS
   ▼
┌──────────────────────────────────────────┐
│                LUMS-server                │
│                                          │
│  Webbgränssnitt                          │
│  Autentisering / Sessioner               │
│  RBAC                                    │
│  API                                     │
│  Klienthantering                         │
│  Paketsökning                            │
│  Uppdateringsjobbs hantering             │
│  Granskningsloggning                      │
│  SQLite-beständighet                     │
└───────────────────┬──────────────────────┘
                    │
                    │ HTTPS / Klient-API
                    ▼
┌──────────────────────────────────────────┐
│               LUMS-agent                  │
│                                          │
│  Autentisering                           │
│  Inventarieövervakning                   │
│  Uppdateringsdetektering                 │
│  Paketsökning                            │
│  Jobbkörning                             │
│  Resultatövervakning                     │
│  Omstartsdetektion                       │
│  Vilodetektion                           │
└───────────────────┬──────────────────────┘
                    │
                    ▼
          ┌────────────────────┐
          │ Pakethanterare     │
          │                    │
          │ APT / dpkg         │
          │ pacman             │
          └────────────────────┘
```

---

## Serverkomponenter

LUMS-servern tillhandahåller det centrala hanteringsskiktet.

### Webbapplikation

Webbapplikationen tillhandahåller administrationsgränssnittet för:

* klienthantering
* programvaruinventering
* uppdateringsinformation
* uppdateringsjobb
* pakethantering
* uppdateringshistorik
* användarhantering
* systemunderhål

Gränssnittet respekterar den aktuella användarens RBAC-roll.

Frontends synlighet är därför anpassad till användarens behörigheter, men auktorisering
tillämpas alltid även på serversidan.

---

### API

API:et ansluter webbgränssnittet och Linux-klienter till serversidesapplikationen logik.

Det hanterar operationer såsom:

* klientregistrering och -hantering
* klientrapporter
* paketsökningar
* paketsökningsresultat
* uppdateringsjobb
* jobbresultat
* användarhantering
* granskningshändelser

API-slutpunkter validerar sin inmatning innan de utför tillståndsändrande operationer.

---

### Autentisering och sessioner

Administrativa användare autentiserar sig genom LUMS-webbapplikationen.

Sessioner är serverkontrollerade och stöder explicit sessionsspärr.

Autentiseringssäkerhet inkluderar:

* lösenordshashing med Argon2
* sessionshantering
* sessionsåterkallelse
* hastighetsbegränsning för inloggning
* CSRF-skydd
* rollbaserad auktorisering

Klientautentisering är separat från administrativ autentisering.

---

### RBAC

LUMS kombinerar rollmallar med behörigheter per användare. Administratören,
Operatören och Tittaren tillhandahåller startuppsättningar för behörigheter som
kan anpassas för varje konto.

Auktorisering tillämpas på servern med hjälp av kontots lagrade behörigheter.

Frontendet döljer dessutom funktioner som användarens behörigheter inte tillåter.

Detta innebär att en dold knapp aldrig behandlas som en säkerhetsgräns.

---

### SQLite-beständighet

LUMS använder SQLite för beständigt programtillstånd.

Databasen lagrar information såsom:

* användare
* sessioner
* klienter
* klientautentiseringstillstånd
* programvaruinventering
* tillgängliga uppdateringar
* uppdateringsjobb
* resultat på paketnivå för jobb
* paketsökningsförfrågningar och -resultat
* granskningsinformation

Applikationen möjliggör uttryckligen SQLite-främmandenyckelsincitament för
databasanslutningar.

Den aktuella produktions-SQLite-baslinjen är:

```text
journal_mode = wal
busy_timeout = 5000
synchronous = 2
foreign_keys = ON
```

LUMS använder SQLite WAL-läge i den aktuella produktionskonfigurationen.

---

## Containerarkitektur

LUMS-servern distribueras som en härdad Docker-container.

Applikationsbehållaren behandlas avsiktligt som engångsbruk.

Beständigt programtillstånd lagras i den dedikerade Docker-volymen:

```text
lums-data
```

Produktionsbehållaren använder ett skrivskyddat rotfilsystem.

Skrivbara platser är avsiktligt begränsade till obligatoriska körmiljö- och
beständiga lagringssökvägar.

Produktionssäkerhetsbaskonfigurationen inkluderar:

```text
skrivskyddat rotfilsystem
alla Linux-kapaciteter borttagna
no-new-privileges
begränsad /tmp
begränsad /run
skrivskyddat hemlighetskop
dedikerad beständig datavolym
icke-root-applikationsanvändare
```

Applikationen exponeras internt genom:

```text
127.0.0.1:5050
```

Extern HTTPS-åtkomst tillhandahålls genom omvänd proxy.

---

## Beständiga och engångskomponenter

LUMS separerar beständigt tillstånd från utbytbara körningskomponenter.

```text
Beständigt
├── SQLite-databas
├── klienttillstånd
├── användaretillstånd
├── jobbtillstånd
└── gransk ingstillstånd

Engångsbruk
├── Docker-container
├── applikationsprocess
└── genererat körningstillstånd
```

Ersättning av applikationsbehållaren tar därför inte avsiktligt bort LUMS-databasen.

Denna separation är viktig för uppgraderingar och återhämtning.

---

## Klientarkitektur

Linux-klienten består av flera samarbetande komponenter.

### LUMS-agent

Agenten är ansvarig för interaktion mellan LUMS-servern och det lokala Linux-systemet.

Aktuell agentversion:

```text
1.7.0
```

Agenten hanterar:

* autentisering
* inventeringinsamling
* uppdateringsdetektering
* paketsökning
* paketoperationer
* uppdateringsjobbs körning
* resultatrapportering
* omstartsdetektion
* vilotillståndshantering

---

### Pakethanteringsskikt

Pakethanteringsskiktet tillhandahåller en kontrollerad abstraktion omkring
den ursprungliga Linux-pakethanteraren.

Agenten kräver inte att LUMS ersätter pakethanteraren.

I stället:

```text
LUMS-åtgärd
     │
     ▼
Pakethanterare abstraktion
     │
     ├── Debian / Ubuntu → APT / dpkg
     │
     └── Arch Linux      → pacman
```

Detta håller distributionsspecifik pakethantering inne i klienten.

---

### Körningsöversyn

Översikten övervakar uppdateringsjobbs körning på klienten.

Aktuell övervakningsversion:

```text
1.2.1
```

Översikten fungerar tillsammans med agenten och jobbtillståndet på servern.

Dess syfte är att säkerställa att jobb som förväntas köra inte förblir
oändligt obehandlade.

---

## Rapporteringssökväg

Normal klientrapportering följer denna riktning:

```text
Linux-klient
    │
    │ inventarium / uppdateringsinformation
    ▼
LUMS API
    │
    ▼
SQLite
    │
    ▼
Webbgränssnitt
```

Till exempel producerar en uppdateringskontroll som utförts av klienten information
som rapporteras till servern och lagras som klientens aktuella uppdateringstillstånd.

Webbläsaren frågar inte direkt klientens pakethanterare.

---

## Paketsökningssökväg

Paketsökning följer ett annat förfrågnings-/svarflöde:

```text
Webbläsare
   │
   │ sökbegäran
   ▼
LUMS-server
   │
   │ paketsökningsbegäran
   ▼
Linux-klient
   │
   │ APT / pacman-sökning
   ▼
Linux-klient
   │
   │ sökresultat
   ▼
LUMS-server
   │
   ▼
Webbläsare
```

Servern behöver därför inte underhålla ett komplett fjärr-paketarkivindex för
varje klient.

Sökningen utförs med hjälp av klientens egen pakethanteringsmiljö.

---

## Uppdateringskörningssökväg

Ett uppdateringsjobb följer den allmänna arkitekturen:

```text
Webbläsare
   │
   │ skapa jobb
   ▼
LUMS API
   │
   │ validera begäran
   ▼
SQLite
   │
   │ beständigt jobb
   ▼
Linux-klient
   │
   │ utför åtgärd
   ▼
APT / dpkg / pacman
   │
   │ resultat
   ▼
Linux-klient
   │
   │ validerat resultat
   ▼
LUMS API
   │
   ▼
SQLite
   │
   ▼
Webbläsare
```

Detta skapar den centrala LUMS-körningskedjan:

> **Webbläsare → API → SQLite → Agent → Pakethanterare → Resultat → SQLite → Gränssnitt**

---

## Atomär jobbkranking

Uppdateringsjobb är beständiga objekter på servern.

Innan körning måste agenten få ett jobb som är berättigat för körning.

Jobbkranking utförs atomärt så att samma väntande jobb inte oavsiktligt
kraveras av flera körningsvägar.

Detta är särskilt viktigt när timers, återförsök, återhämtning eller flera
klientsidans processer är inblandade.

---

## Jobbs körning

Servern skapar strukturerade jobb.

Klientagenten tolkar de stödda jobbåtgärderna och utför motsvarande lokal operation.

De stödda paketåtgärderna är:

```text
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

Paketnamn valideras innan ett paketjobb skapas.

Agenten behandlar inte paketnamn som godtyckliga skalfragment.

---

## Pakethanteringsabstraktion

Paketoperationer implementeras avsiktligt bakom en pakethanteringsabstraktion.

Detta håller den högre nivå LUMS-jobbmodellen oberoende från
distributionsspecifika kommandon.

Till exempel:

```text
INSTALL_PACKAGE
       │
       ├── Debian / Ubuntu → APT
       │
       └── Arch Linux      → pacman
```

Samma princip gäller för borttagning och paketuppdateringar.

---

## Debian / Ubuntu

På Debian-familjesystem använder LUMS den ursprungliga APT/dpkg-verktygsuppsättningen.

Typiska ansvar inkluderar:

* paketsökning
* paketmetadata-sökning
* paketinstallation
* paketborttagning
* paketuppdateringar
* systemuppdateringar
* uppdateringsdetektering

LUMS-agenten ersätter inte APT.

Det tillhandahåller kontrollerad orkestrering omkring den.

---

## Arch Linux

På Arch Linux-system använder LUMS den ursprungliga pacman-pakethanteraren.

Typiska ansvar inkluderar:

* paketsökning
* paketmetadata-sökning
* paketinstallation
* paketborttagning
* paketuppdateringar
* systemuppdateringar
* uppdateringsdetektering

Distributionsspecifika beteenden förblir inuti pakethanteringsskiktet.

---

## Paketsökning

Paketsökning är separat från inventeringen av installerad programvara.

Denna skillnad är viktig:

```text
Installerad programvara
        │
        └── Vad är redan installerat?

Pakethanteringssökning
        │
        └── Vilket paket kan klienten för närvarande hitta?
```

Sökresultaten kan innehålla paketinformation såsom:

* paketnamn
* version
* beskrivning
* arkivinformation där den finns

Sökresultat returneras till LUMS-servern och visas i pakethanteringsgränssnittet.

---

## Behörigheter för pakethantering

Pakethantering är en privilegierad operation.

Den aktuella behörighetsmodellen är:

```text
Administratör → tillåten
Operatör      → tillåten
Tittare       → inte tillåten
```

En Tittare kan fortfarande inspektera installerad programvara.

Pakethanteringsgränssnittet själv är dolt för Tittare, och motsvarande serversidesmutering
slutpunkter tillämpar auktorisering oberoende.

---

## Uppdateringsresultatshantering

LUMS behandlar resultatet av en uppdateringsoperation som strukturerat tillstånd
snarare än att bara visa råa kommandoutdata.

Relevant information kan inkludera:

* framgång eller misslyckande
* resultat på paketnivå
* körningstillstånd
* felinformation
* omstartsbehovet
* slutförande tidsstämplar

Detta gör att servern kan upprätthålla en meningsfull uppdateringshistorik.

---

## Omstartsdetektion

Efter paketoperationer kontrollerar klienten om operationen anger att en omstart krävs.

Resultatet rapporteras till servern som en del av jobbresultatet.

Ett omstartsbehovet förblir därför associerat med uppdateringsoperationen i stället
för att gå förlorat i en klientsidans terminalsession.

---

## Autentiseringsgräns för klient

Klientens API använder en separat autentiseringsmekanism från administrativa
webbsessioner.

```text
Administrativ användare
        │
        ▼
 Webbautentisering
        │
        ▼
    LUMS-server

Linux-klient
        │
        ▼
 Klienttoken
        │
        ▼
    LUMS-server
```

Denna separation förhindrar att administrativa webbläsarsessioner och
klientautentiseringsuppgifter blir utbytbara autentiseringsmekanismer.

---

## Revisionsspår

Säkerhetskritiska och administrativa åtgärder registreras av serverns
granskningssystem.

Granskningsspåret kompletterar normal applikationsloggning.

Loggning svarar på frågor om applikationsbeteende.

Granskningsloggning registrerar dessutom viktiga administrativa åtgärder och
deras sammanhang.

Denna skillnad är användbar när man undersöker ändringar av klienter, användare,
autentiseringstillstånd eller uppdateringsjobb.

---

## Driftsprincip

LUMS separerar avsiktligt:

```text
Hantering
     │
     ▼
Policy / Auktorisering
     │
     ▼
Jobb
     │
     ▼
Klientkörning
     │
     ▼
Ursprunglig pakethanterare
```

Varje skikt har ett definierat ansvar.

Servern hanterar.

Agenten kör.

Pakethanteraren utför den faktiska systemförändringen.

Resultatet går tillbaka genom samma kontrollerade kedja.

## Rollbaserad åtkomstkontroll

LUMS använder tre administrativa roller:

```text
Administratör
Operatör
Tittare
```

Auktorisering tillämpas på servern.

Frontendet anpassar dessutom det synliga gränssnittet till användarens
behörigheter, men frontend-synlighet anses aldrig vara en säkerhetsgräns.

### Administratör

Administratörer har åtkomst till:

* visa klienter
* visa installerad programvara
* visa tillgängliga uppdateringar
* skapa och köra uppdateringsjobb
* visa uppdateringshistorik
* använda pakethantering
* utföra systemunderhål
* skapa och inaktivera klienter
* rotera klienttokens
* skapa och hantera användare
* hantera roller och användaråtkomst

### Operatör

Operatörer har åtkomst till:

* visa klienter
* visa installerad programvara
* visa tillgängliga uppdateringar
* skapa och köra uppdateringsjobb
* visa uppdateringshistorik
* använda pakethantering
* utföra systemunderhål

Operatörer har inte åtkomst till:

* användarhantering
* rollådministration
* skapande av klienter eller inaktivering
* rotation av klienttoken

### Tittare

Tittare har skrivskyddad åtkomst till:

* klienter
* installerad programvara

Följande funktionalitet är inte tillgänglig för Tittare:

* hantering av tillgängliga uppdateringar
* uppdateringsjobb
* uppdateringshistorik
* pakethantering
* systemunderhål
* andra tillståndsändrande administrativa operationer

Servern tillämpar dessa restriktioner oberoende.

---

## Användarhantering

LUMS tillhandahåller användarhantering för konton med behörigheten `users.manage`.

Användare med denna behörighet kan skapa konton med hjälp av en rollmall och
sedan tilldela behörigheter individuellt eller uttryckligen använda den mallen.
Nya konton startar utan behörigheter; behörighetseditorn öppnas efter skapande.
Användarledare kan också spara privata administrativa anteckningar som inte är
synliga för kontoägaren.

Administratörer med `backups.manage` kan skapa validerade `.db`- eller `.db.gz`-
databassäkerhetskopior i en serverkonfigurerad katalog och välja en säker undermapp
inom den monterade platsen. Se [administrationsguiden](<Administration och säkerhetskopior.md>) och
den inbyggda Markdown-återställningsguiden för Docker-lagringsinställning och återställning.

Användarlösenord lagras med hjälp av Argon2-lösenordshashing snarare än klartextor reversibel kryptering.

Användarhanteringsoperationer är skyddade av:

* autentisering
* behörighetsbaserad auktorisering
* CSRF-skydd
* indatavalidering
* dubbletkontroller för användare
* granskningsloggning

Användarhanteringsgränssnittet exponeras inte utan `users.manage`.

---

## Sessionssäkerhet

Administrativ autentisering använder serversidig sessionshantering.

Sessionssäkerhet inkluderar:

* autentiserat sessionstillstånd
* sessionsspärr
* CSRF-skydd för tillståndsändrande förfrågningar
* hastighetsbegränsning för inloggning
* tillämpning av inaktiverade konton
* rollkontroller

Att återkalla en session ogiltigförklarar motsvarande autentiserat tillstånd
snarare än att bara dölja användaregränssnittet.

---

## Hastighetsbegränsning vid inloggning

Upprepade misslyckade inloggningsförsök är föremål för progressiv hastighetsbegränsning.

De aktuella tröskelvärdena är:

```text
5 försök   → 30 sekunder
6 försök   → 60 sekunder
7 försök   → 120 sekunder
8+ försök  → 300 sekunder
```

Det relevanta tillståndet sparas i SQLite.

Framgångsrik autentisering rensar det tillämpliga feltillståndet.

Detta förhindrar att en enkel omstart av applikationen används för att kringgå
inloggningsskyddet.

---

## Säkerhet för klienttoken

Varje registrerad klient har sin egen autentiseringstoken.

Servern lagrar token som en SHA-256-digest.

Den ursprungliga token krävs inte för normal serversidesvalidering.

Tokenrotation gör det möjligt för administratörer att invalidera befintliga autentiseringsuppgifter
och utfärda en ersättning.

Detta skapar en tydlig livscykel:

```text
Skapa
  │
  ▼
Använd
  │
  ▼
Rotera
  │
  ▼
Gammal token ogiltig
```

---

## API-säkerhet

LUMS validerar API-inmatning innan tillståndsändrande operationer utförs.

Säkerhetskontroller inkluderar:

* autentisering
* behörighetsauktorisering per användare
* CSRF-skydd där tillämpligt
* indatavalidering
* paketnamnsvalidering
* strukturerade jobbåtgärder
* parameteriserade databasfrågor
* kontrollerad felhantering

Applikationen använder inte användarspecifika paketnamn som obegränsade skalkommandon.

---

## SQL-injektionsskydd

Databasoperationer använder parameteriserade SQL-uttryck.

Användarkontrollerade värden sammanfogas inte direkt i SQL-frågor.

Detta gäller områden såsom:

* autentisering
* klienthantering
* användarhantering
* paketsökningar
* uppdateringsjobb
* granskningsdata
* resultatrapportering

Målet är att hålla datavärden separata från SQL-instruktioner.

---

## SQLite-säkerhetsbas

Den aktuella produktions-SQLite-konfigurationen är:

```text
journal_mode = wal
busy_timeout = 5000
synchronous = 2
foreign_keys = ON
```

Främmandenyckelsincitament är uttryckligen aktiverat av applikationen för databasanslutningar.

Den aktuella konfigurationen använder WAL-läge.

Databasen lagras i den beständiga Docker-volymen snarare än inuti det engångsbrukande
programcontainerns filsystem.

---

## Jobbs återhämtning och checkpunkter

LUMS behandlar uppdateringsjobb som beständiga tillståndsautomater.

Ett multipaketjobb kan innehålla flera individuella paketoperationer.

Varje paketelement kan nå sitt eget resultattillstånd.

Om körning avbryts kan återhämtning skilja mellan:

```text
redan framgångsrikt
        │
        └── upprepa inte onödigt

inte slutfört
        │
        └── berättigat för återhämtning
```

Detta minskar risken för att blint upprepa slutförda paketoperationer efter ett avbrott.

---

## Kontrollerad uppdateringskörning

LUMS begränsar avsiktligt de åtgärder som kan begäras genom API för uppdateringsjobb.

Stödda åtgärder är:

```text
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

Servern validerar åtgärden och relevant paketinformation innan jobbet skapas.

Agenten mappar sedan den strukturerade åtgärden till motsvarande
pakethanteringsoperation.

Detta undviker att göra uppdateringssystemet till en generisk fjärrkömningsmekanik.

---

## Paketoperationer

Paketoperationer utförs genom den ursprungliga pakethanteraren för klienten.

### Installation

Ett validerat paketnamn skickas till pakethanteringsabstraktionen för installation.

### Borttagning

Ett validerat paketnamn skickas till pakethanteringsabstraktionen för borttagning.

### Paketuppdatering

Ett specifikt paket kan uppdateras när klienten rapporterar det som en tillgänglig uppdatering.

### Systemuppdatering

Systemuppdateringsoperationen delegerar uppdateringsprocessen till den ursprungliga pakethanteraren.

Alla operationer returnerar strukturerade resultat till LUMS-servern.

---

## Säkerhet för pakethanterare

LUMS behandlar pakethanteraren som en privilegierad lokal komponent.

Agenten försöker därför inte att emuler pakethanterarens beteende själv.

I stället:

1. validerar den begärda operationen
2. väljer lämplig pakethanteringsimplementering
3. utför den kontrollerade operationen
4. fångar resultatet
5. rapporterar resultatet till servern

Distributionsspecifikt beteende förblir isolerat inuti pakethanteringsskiktet.

---

## Omstartshantering

Vissa paketoperationer kan kräva en omstart.

LUMS registrerar omstartkrav som en del av uppdaterjobbs resultat.

Detta gör det möjligt för administratörer att skilja mellan:

```text
Uppdatering genomförd
```

och:

```text
Uppdatering genomförd
Omstart krävs
```

Omstartkravet är därför en del av drifttillståndet snarare än att behandlas som ett
orelaterat meddelande.

---

## Granskningsloggning

LUMS upprätthåller en granskningslogg för applikationen för viktiga administrativa och
säkerhetskänsliga åtgärder.

Exempel inkluderar:

* autentiseringsrelaterade händelser
* klienthantering
* tokenoperationer
* användarhantering
* skapande av uppdateringsjobb
* säkerhetskänsliga tillståndsändringar

Granskningsloggning är separat från vanlig diagnostikloggning.

Diagnostikloggar hjälper till med felsökning av applikationen.

Granskningsposter ger en administrativ historik över relevanta åtgärder.

---

## Säkerhetshärdning

Den aktuella distributionen innehåller flera skikt av härdning.

### Containerhärdning

Produktionscontainern använder:

* körning av icke-root-applikation
* skrivskyddat rotfilsystem
* borttagna Linux-funktioner
* `no-new-privileges`
* begränsade temporära filsystem
* skrivskyddat hemlig montering
* dedikerad beständig datavolym

### Nätverkshärdning

Applikationscontainern är bunden till loopback på värden:

```text
127.0.0.1:5050
```

Applikationsporten exponeras därför inte direkt som en LAN-tjänst.

Extern åtkomst hanteras genom HTTPS-omvänd proxy.

Brandväggen exponerar inte den interna applikationsporten.

### Transportsäkerhet

Administrativ åtkomst tillhandahålls genom HTTPS.

Den omvända proxyn hanterar extern TLS-avslutning.

HTTP-förfrågningar omdirigeras till HTTPS.

### Hemligheter och konfiguration

Känsliga runtime-autentiseringsuppgifter förvaras utanför applikationskällkoden.

Produktionshemligheten monteras i containern som en skrivskyddad hemlig fil.

Databas- och Docker build context-regler förhindrar att vanliga säkerhets-, hemliga-,
databas- och certifikatartefakter oavsiktligt hamnar i build context-bilden.

### Beroende och byggsäkerhet

Produktionens Python-beroenden är fasta.

Produktionens Python-basbild är fast efter sammandrag.

Docker build-contexten är begränsad genom `.dockerignore`.

Dessa kontroller förbättrar reproducerbarheten för bygget och minskar risk för oavsiktlig
inkludering av känsliga filer.

---

## Status för säkerhetsgranskning

Säkerhetsgranskningen av LUMS har täckt följande områden:

* SQLite främmandenyckelsincitament
* SQLite runtime-konfiguration
* update timeout and process handling
* login rate limiting
* API input validation
* session revocation
* client-token rotation
* offline/IP handling
* job recovery and checkpointing
* APT robustness
* Arch reboot detection
* unit and API result validation
* simulation testing
* continuous integration
* application and audit logging
* versioning and release handling
* RBAC
* session and CSRF security
* credential security
* dependency and build security
* Docker/container hardening
* secrets and build-context protection
* HTTP/transport security
* filesystem/runtime permissions
* network exposure
* repository artifact hygiene

Den återstående dokumentationsgranskningen hanteras separat som en del av den slutliga
beredskapsprocessen för frigivning.

---

## Testning och CI

LUMS innehåller automatiserade tester som täcker kärnapplikationsbeteende och
säkerhetskontroller.

Kör den kompletta testsviten från databasroten:

```bash
./.venv-test/bin/pytest -q
```

Antalet tester ändras över tiden. Det nödvändiga resultatet är att den kompletta
sviten avslutas framgångsrikt utan fel. Testsviten inkluderar täckning
för områden såsom:

* autentisering
* RBAC
* klienthantering
* användarhantering
* paketsökning
* uppdateringsjobb
* validering av jobbs resultat
* säkerhetsbeteende
* API-beteende

Kontinuerlig integration kör den automatiserade testsviten innan ändringar
anses vara klara.

En framgångsrik testkörning krävs, men tester är bara en del av
frigivningsprocessen.

Frigivningsprocessen kräver också:

```text
Implementering
    ↓
Säkerhetsgranskning
    ↓
Dokumentationsgranskning
    ↓
Fullständig testsvit
    ↓
CI
    ↓
Version
    ↓
Git-etikett
    ↓
GitHub-utgåva
```

---

## Utvecklingsstatus

LUMS är för närvarande under aktiv utveckling.

Kärnhanteringsarkitekturen, klientkörningsmodellen, pakethantering, RBAC,
säkerhetshärdning och återhämtningsmekanismer är implementerade.

Projektet anses inte avsiktligt vara en slutförd version bara för att applikationen
är funktionell.

Beredskapen för frigivning kräver också att omgivande dokumentation och
operationella procedurer beskriver samma aktuella system.

Detta är anledningen till att dokumentationskonsistens behandlas som en del av
ingenjörsprocessen snarare än som en eftertanke.

## Stödda system

LUMS är utformad för att hantera Linux-system med stödd ursprunglig pakethanterare.

### Debian / Ubuntu

Supported package-management stack:

```text
APT
dpkg
```

The client uses the native Debian package-management tooling for:

* package inventory
* update detection
* package search
* package installation
* package removal
* package updates
* system updates

### Arch Linux

Stödd pakethanteringsstapel:

```text
pacman
```

Klienten använder det ursprungliga Arch-pakethanteringsverktyget för:

* paketinventering
* uppdateringsdetektering
* paketsökning
* paketinstallation
* paketborttagning
* paketuppdateringar
* systemuppdateringar

---

## Klientkrav

En hanterad Linux-klient kräver:

* en stödd Linux-distribution
* LUMS-agenten
* nätverksanslutning till LUMS-servern
* en registrerad klienttoken
* en fungerande ursprunglig pakethanterare
* systemd för timer/servicebaserade körningskomponenter

Klienten kräver inte att LUMS-servern direkt får åtkomst till dess paketdatabas.

Klienten utför lokala paketoperationer och rapporterar resultaten till servern.

---

## Teknikstack

### Server

* Python
* Flask
* Gunicorn
* SQLite
* HTML
* CSS
* JavaScript
* Nginx
* Docker

### Autentisering och säkerhet

* Argon2-lösenordshashing
* serversidessessioner
* CSRF-skydd
* rollmallar med behörigheter per användare
* SHA-256 klienttokendigest
* HTTPS
* granskningsloggning

### Klient

* Python
* systemd
* APT / dpkg
* pacman
* `loginctl` där information om inaktiv status är tillgänglig

---

## Projektstruktur

Databasen är organiserad i separata server-, klient-, gränssnitts- och testkomponenter.

En förenklad struktur är:

```text id="1rq7v7"
LUMS/
├── agent/
│   ├── agent.py
│   └── package_manager.py
│
├── server/
│   ├── app.py
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   └── ...
│
├── tests/
│   ├── test_rbac.py
│   ├── test_package_search.py
│   ├── test_job_result.py
│   └── ...
│
├── Dockerfile
├── docker-entrypoint.sh
├── .dockerignore
├── .gitignore
└── documentation
```

Den exakta databaselayouten kan utvecklas när LUMS utvecklas.

Den arkitektoniska separationen mellan server, agent, pakethanteringsabstraktion,
gränssnittsyta och tester är avsiktlig.

---

## Serverapplikation

Flask-applikationen tillhandahåller den centrala LUMS API och webbgränssnittet.

Dess ansvar omfattar:

* autentisering
* auktorisering
* sessionshantering
* klienthantering
* användarhantering
* programvaruinventering
* uppdateringsinventering
* paketsökning
* uppdateringsjobb
* hantering av jobbresultat
* granskningsloggning
* databasbeständighet

Applikationen serveras av Gunicorn inuti containern.

Nginx tillhandahåller den externa HTTPS-åtkomstpunkten.

---

## Agent

LUMS-agenten installeras direkt på hanterade Linux-klienter.

Aktuell agentversion:

```text id="w8p4wz"
1.7.0
```

Agenten är ansvarig för klientsidan av LUMS-körningskedjan.

Dess ansvar omfattar:

* rapportering av klienttillstånd
* insamling av installerad programvara
* detektering av tillgängliga uppdateringar
* paketsökning
* körning av paketoperationer
* rapportering av jobbs resultat
* detektering av omstartkrav
* hantering av inaktiv statusinformation
* deltagande i jobbåterställning

Agenten tillhandahåller inte ett obegränsat fjärrska.

---

## Pakethanteringslager

Pakethanteringsimplementationen isolerar distributionsspecifikt beteende från resten av agenten.

Konceptuellt:

```text id="zq8xq3"
Agent
  │
  ▼
Pakethanteringsgränssnitt
  │
  ├── Debian / Ubuntu
  │      └── APT / dpkg
  │
  └── Arch Linux
         └── pacman
```

Detta gör det möjligt för högre nivåns uppdateringsjobsystem att arbeta med strukturerade operationer
utan att behöva känna till varje distributionsspecifikt kommando.

---

## Bevakning

LUMS körningsbevakningen övervakar jobb som förväntas köra på klienten.

Aktuell övervakningsversion:

```text id="7k6w3s"
1.2.1
```

Bevakningen fungerar tillsammans med agenten och serverns jobbtillstånd.

Denna arkitektur tillåter LUMS att detektera körsituationer där ett jobb förblir
väntande eller annars kräver uppmärksamhet.

---

## systemd-integration

Klienten använder systemd för schemalagd och kontrollerad körning.

Relevanta komponenter inkluderar tjänst- och timerenheter för:

* klientrapportering
* uppdateringsdetektering
* jobbkörning/övervakning

Detta ger förutsägbar körning utan att kräva en kontinuerligt körande förgrundprocess
för varje periodisk operation.

Klientagenten kan också köras manuellt under installation och felsökning.

---

## Inaktivitetsmedveten körning

Inaktivitetsmedveten körning är utformad för att minska störningen för aktiva användare.

Den aktuella inaktiv tröskeln är:

```text id="g8v0lq"
300 sekunder
```

Klienten bestämmer inaktiv tillstånd med hjälp av tillgänglig lokal sessionsinformation.

Där stödd används `loginctl`.

Agenten skiljer mellan:

```text id="6v3m4k"
bekräftad inaktiv
aktiv
inaktiv tillstånd otillgängligt
```

Ett otillgängligt inaktiv tillstånd tolkas inte tyst som inaktiv.

Detta gör körningsbeslut explicit och diagnostiserbart.

---

## Uppdateringsjobb livscykel

Den kompletta livscykeln för ett uppdateringsjobb kan representeras som:

```text id="h4d9kv"
Skapa
  │
  ▼
Validera
  │
  ▼
Spara
  │
  ▼
Anspråk
  │
  ▼
Utför
  │
  ├──────────────► FRAMGÅNG
  │
  ├──────────────► MISSLYCKAD
  │
  └──────────────► ÅTERSTÄLLNING
                         │
                         ▼
                      Utför
```

Ett jobb sparas innan körning.

Detta innebär att servern behåller kunskap om den avsedda operationen även om
klienten eller applikationen avbryts.

---

## Jobbtyper

LUMS stöder för närvarande strukturerade uppdateringsåtgärder inklusive:

```text id="v7r1f8"
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

Dessa åtgärder är avsiktligt begränsade.

LUMS är ett uppdateringshanteringssystem, inte ett allmänt fjärrkömningsramverk.

---

## Jobbtillstånd på paketnivå

Jobb som innehåller flera paket kan spåra framsteg på paketnivå.

Till exempel:

```text id="v9w1sh"
Jobb #42

paket-a → FRAMGÅNG
paket-b → FRAMGÅNG
paket-c → MISSLYCKAD
paket-d → VÄNTANDE
```

Återställning kan därför fungera på de ofullständiga delarna av jobbet
snarare än att blint upprepa framgångsrika paketoperationer.

---

## Jobbåterställning

Återställning är utformad kring beständiga checkpunkter.

Servern upprätthåller jobbtillståndet.

Klienten rapporterar resultat på paketnivå.

Om körning avbryts kan servern avgöra vilket arbete som redan har slutförts
och vilket arbete som är berättigat för återställning.

Den avsedda återställningsprincipen är:

> **Fortsätt från känt tillstånd istället för att anta att ingenting hände.**

---

## Resultatvalidering

Klientjobbresultat valideras innan de accepteras i beständigt servertillstånd.

Detta skyddar jobbtillståndet från felaktig eller ofullständig resultatöverföring.

Validering tillämpas på relevanta fält såsom:

* jobb-identitet
* körningstillstånd
* paketresultatdata
* felinformation
* omstartsinfo

Resultatet-processlagret fungerar därför som en annan gräns mellan en
autentiserad klient och beständigt servertillstånd.

---

## Användarhantering

Användarhantering kräver behörigheten `users.manage`.

Auktoriserade användare kan skapa användare från en rollmall och anpassa
de individuella behörigheter som tilldelats varje konto.

De aktuella rollerna är:

```text id="2xqv79"
Administrator
Operatör
Visare
```

Användarhanteringsåtgärder är autentiserade, behörighetskontrollerade, validerade,
skyddade mot CSRF där tillämpligt, och registrerade i granskningsspåret.

---

## Klienthantering

Administratörer kan hantera registrerade klienter.

Klienthanteringsfunktioner inkluderar:

* registrering
* inaktivering
* tokenrotation
* inspektionav klientstatus

Klientautentisering är oberoende för varje registrerad klient.

Inaktivering av en klient förhindrar att den fortsätter normal autentiserad
kommunikation med servern.

---

## Uppdateringshistorik

LUMS upprätthåller beständigt uppdateringsjobbtillstånd så att slutförda och
misslyckade operationer förblir synliga efter körning.

Auktoriserade användare kan inspektera historiken för uppdateringsoperationer
enligt deras roll.

Historiken är avsedd att tillhandahålla driftkontext snarare än att bara visa
den senaste paketinventeringen.

---

## Revisionerbarhet

LUMS upprätthåller två relaterade men distinkta former av driftsinformation:

### Programloggar

Används främst för:

* diagnostik
* fel
* körningsbeteende
* felsökning

### Granskningsloggar

Används främst för:

* administrativa åtgärder
* säkerhetskänsliga händelser
* ändringar i viktigt tillstånd
* ansvar

Att hålla dessa begrepp separata gör felsökning och administrativ granskning enklare.

---

## Teststrategi

LUMS-testsviten täcker flera lager av applikationen.

### Autentisering

Tester täcker autentiseringsbeteende, sessionshantering och säkerhetskontroller.

### RBAC

Tester verifierar att:

* Administratörer kan utföra administrativa åtgärder
* Operatörer får sina tillåtna hanteringsfunktioner
* Visare förblir skrivskyddade

### Pakethantering

Tester täcker paketsökningsbeteende och pakethanteringsrelaterad API-hantering.

### Uppdateringsjobb

Tester täcker:

* skapande av jobb
* validering
* tillståndsövergångar
* resultathantering
* återställningsbeteende

### Säkerhet

Tester täcker säkerhetskänsligt applikationsbeteende och regressionfall.

### Full svit

Kör den kompletta testsviten från databasen:

```bash
./.venv-test/bin/pytest -q
```

Testantalet ändras när projektet utvecklas; förlita dig på kommandots resultat,
inte ett fast antal som skrivs ut i detta dokument.

---

## Kontinuerlig integration

Projektet använder kontinuerlig integration för att köra automatiserade kontroller
mot ändringar.

CI-pipelinen hjälper till att detektera regressioner innan ändringar anses vara
klara för release.

Utvecklingsarbetsflödet är därför:

```text id="v3n9k8"
Ändra
  ↓
Testa
  ↓
Säkerhetsgranskning
  ↓
Dokumentationsgranskning
  ↓
CI
  ↓
Frigivningsförberedelse
```

En framgångsrik CI-körning ersätter inte manuell säkerhet eller dokumentationsgranskning.

---

## Dokumentation

LUMS upprätthåller separat dokumentation för olika driftskoncern.

### `README.md`

Projektöversikt, arkitektur, funktioner, säkerhetsbas, utvecklingsstatus och projektriktning.

### `install.md`

Installations-, distributions-, klientinställning-, validerings-, uppgraderings- och
borttaginingsförfaranden.

### `administration.md`

Rutinmässig administration, underhåll, säkerhetskopiering, uppgradering, operationella
procedurer och nödsituation administration.

### `security.md`

Säkerhetsarkitektur, säkerhetskontroller, revisionsresultat, härdning och
frigivningsberedelsesakerhetsinformation.

### `telemetry.md`

Valfri CPU- och minnestelemetri, agentkonfiguration, datalagring, säkerhet och felsökning.

### `LUMS_Health_Dashboard.md`

Vad den autentiserade hälsodashboarden rapporterar, hur klientstatus klassificeras,
telemetrigränser, tolkning av säkerhetskopiering och operationella kontroller.

### `troubleshooting.md`

Diagnostiska procedurer för server-, klient-, job-, pakethanterlings-, autentiserings-,
databas-, container- och nätverksproblem.

### `LUMS_Optional_Theme_System.md`

Arkitektur- och underhållsvägledning för valfria LUMS-gränssnittsteman.

Dokumentationen är avsiktligt separerad efter ansvar så att operationsinstruktioner
inte blandar sig med säkerhetskonstruktion eller visuell anpassning.

---

## Dokumentationsprincip

Dokumentation behandlas som en del av systemet.

En funktion anses inte helt slutförd när koden fungerar men dokumentationen
fortfarande beskriver en äldre arkitektur.

Den avsedda relationen är:

```text id="0m1m5u"
Implementering
      │
      ├── Tester
      ├── Säkerhetsgranskning
      └── Dokumentation
               │
               ▼
          Frigivning klar
```

Detta är särskilt viktigt för säkerhetskänslig distribution och administrationsförfaranden.

## Aktuell status

LUMS är en aktivt utvecklad Linux-uppdateringshanteringsplattform.

Den nuvarande implementationen inkluderar:

* centraliserad klienthantering
* programvaruinventering
* uppdateringsdetektering
* paketsökning
* paketinstallation och borttagning
* paketspecifika uppdateringar
* systemuppdateringar
* beständiga uppdateringsjobb
* jobbtillstånd på paketnivå
* jobbåterställning
* omstartsdetektering
* inaktivitetsmedveten körning
* klienttokenautentisering
* tokenrotation
* administrativ autentisering
* rollbaserad åtkomstkontroll
* användarhantering
* granskningsloggning
* containerhärdning
* HTTPS-transport
* automatiserad testning
* kontinuerlig integration

Projektet är för närvarande i den slutliga dokumentations- och frigivningsberedelsesfasen.

---

## Säkerhetsstatus

De stora granskningsområdena för säkerhet har implementerats och granskats.

Den aktuella säkerhetsbasyline inkluderar:

```text
Autentisering
    ├── Argon2-lösenordshashing
    ├── sessionshantering
    ├── sessionsåterkallelse
    └── hastighetsbegränsning vid inloggning

Auktorisering
    ├── Administrator
    ├── Operatör
    └── Visare

Klientsäkerhet
    ├── per-klienttoken
    ├── SHA-256 tokendigest
    └── tokenrotation

API-säkerhet
    ├── indatavalidering
    ├── CSRF-skydd
    ├── RBAC-forcering
    └── parameteriserad SQL

Körningssäkerhet
    ├── icke-root-container
    ├── skrivskyddat rotfilsystem
    ├── borttagna funktioner
    ├── no-new-privileges
    ├── begränsade temporära filsystem
    └── skyddat hemlig montering

Nätverkssäkerhet
    ├── HTTPS
    ├── omvänd proxy
    ├── loopback applikationsbindning
    └── brandväggsbegränsningar
```

Säkerhet behandlas som ett pågående ingenjörsansvar snarare än en engångs-checklista.

---

## Utgivningsstatus

LUMS hävdar för närvarande inte en stabil produktionsutgivningsversion.

Det finns för närvarande:

* ingen slutlig semantisk version
* ingen stabil utgivningsetikett
* ingen GitHub-utgåva

Projektet följer avsiktligt denna utgivningssekvens:

```text id="f3c4y9"
Implementering
      ↓
Säkerhetsgranskning
      ↓
Dokumentationsgranskning
      ↓
Fullständig testsvit
      ↓
CI
      ↓
Versionstilldelning
      ↓
Git-etikett
      ↓
GitHub-utgåva
```

Den första officiella utgåvan bör endast skapas efter att den nuvarande implementationen,
säkerhetsgranskningen, dokumentationen och regressionstestningen anses vara slutförda.

## Roadmap

The roadmap is intentionally focused on stability and maintainability rather than adding features without completing the existing foundation.

### Current Phase

* complete documentation review
* remove remaining documentation inconsistencies
* close documentation audit work
* perform final full test run
* verify CI
* prepare release version
* create the first official Git tag
* publish the first GitHub Release

### Future Development
### Framtida utveckling

Potential future work may include:

* additional Linux distributions
Potentiellt framtida arbete kan omfatta:

* ytterligare Linux-distributioner
* ytterligare pakethanteringsbackend
* ytterligare förbättringar av gränssnittet
* ytterligare rapporteringsmöjligheter
* utökat driftautomation
* ytterligare säkerhetskontroller
* ytterligare testtäckning

Framtida funktioner bör bevara befintliga arkitektoniska gränser.

---

## Vad LUMS inte är

LUMS är avsiktligt inte utformad som:

* ett universellt fjärrska
* en ersättning för APT, dpkg eller pacman
* en full konfigurationshanteringplattform
* en slutpunktshanteringsserie för alla operativsystem
* en enbart molnbaserad tjänst
* ett okontrollerat körringsramverk

LUMS fokuserar på ett smalare problem:

> **Kontrollerad Linux-programvara och uppdateringshantering med beständigt tillstånd och revisionsbarhet.**

---

## Utvecklingsfilosofi

LUMS följer en enkel utvecklingscykel:

```text id="8a0mve"
Bygg
  ↓
Testa
  ↓
Säkra
  ↓
Dokumentera
```

En funktion anses inte vara slutförd bara för att den fungerar i utvecklarmiljön.

Den bör också vara:

* testad
* säkerhetsgranskat
* dokumenterad
* repeterbar
* förständlig
* återställbar där tillämpligt

---

## Ändringsfilosofi

Ändringar bör göras med avsikt.

En typisk ändring bör besvara:

1. Vilket problem löser detta?
2. Vilken komponent bör äga ändringen?
3. Påverkar ändringen säkerhet?
4. Påverkar det beständigt tillstånd?
5. Påverkar det klienter?
6. Kräver det dokumentationsändringar?
7. Vilka tester bevisar att befintlig funktionalitet fortfarande fungerar?

Detta minskar risken för att fixa en del av systemet medan en annan del bryts tyst.

---

## Utvecklingsarbetsflöde

Det föredragna utvecklingsarbetsflödet är:

```text id="r8u6o1"
Förstå
   ↓
Implementera
   ↓
Testa
   ↓
Inspektera
   ↓
Härd
   ↓
Dokumentera
   ↓
Regressionstesta
```

Säkerhetskänsliga ändringar får ytterligare verifiering innan de anses vara slutförda.

---

## Databas

Projektdatabasen är värd på GitHub:

**NovaForgeCtrl/LUMS**

Databasen innehåller applikationskällkoden, klientkomponenter, tester, containerkonfiguration
och projektdokumentation.

---

## Dokumentationssamling

Den aktuella dokumentationssamlingen består av:

```text id="0xw7cy"
README.md
install.md
administration.md
security.md
troubleshooting.md
telemetry.md
LUMS_Optional_Theme_System.md
```

Varje dokument har ett definierat syfte.

README ger projektöverblicken.

Installationsguiden förklarar distribution.

Administrationsguiden förklarar pågående drift.

Säkerhetsgguiden dokumenterar säkerhetarkitekturen och granskningsstatus.

Felsökningsguiden ger diagnostiska procedurer.

Valfritt temadokumentet täcker gränssnittstemaaritektur.

---

## Licens

LUMS är utgiven under MIT-licensen.

Licensen är avsedd att hålla projektet öppet och tillgängligt samtidigt som den tillåter
användning, modifiering och omfördelning enligt licensen.

Se databasens licensfil för den kompletta juridiska texten.

---

## Gemenskap och bidrag

LUMS är ett öppet källkodsprojekt och bidrag är välkomna.

Användbara bidrag kan inkludera:

* felrapporter
* säkerhetrapporter
* dokumentationsförbättringar
* tester
* stöd för pakethanterare
* förbättringar av gränssnittet
* förbättringar av backend
* distributionsförbättringar

Bidrag bör bevara projektets arkitektoniska och säkerhetsprinciper.

---

## Säkerhetrapporter

Säkerhetsproblem bör inte behandlas som vanliga funktionsbegäranden.

Vid rapportering av ett säkerhetsproblem, ge tillräcklig information för att återskapa
och förstå problemet utan att onödigt avslöja känslig information.

Säkerhetskänsliga ändringar bör granskas noga innan de sammanfogas.

---

## Projektidentitet

LUMS är byggt kring en enkel idé:

> **Linux-uppdateringshantering utan brus.**

Projektet försöker inte dölja komplexitet genom att låtsas att Linux-pakethantering är enkel.

I stället gör det relevant tillståndet synligt:

```text id="q2j5r0"
Vad är installerat?
        ↓
Vad kan uppdateras?
        ↓
Vad bör förändras?
        ↓
Vem begärde det?
        ↓
Vad hände egentligen?
        ↓
Vilket tillstånd återstår?
```

Den informationen är grunden för kontrollerad uppdateringshantering.

---

## Slutlig arkitektur

På högsta nivå kan LUMS förstås som fem lager:

```text id="7b4p6n"
┌───────────────────────────────────────────────┐
│                   Gränssnitt                  │
│       Mänsklig interaktion och synlighet      │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                    API                        │
│  Autentisering, auktorisering, validering    │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                 Beständighet                   │
│    Jobb, klienter, användare, resultat, granskning  │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                    Agent                      │
│     Lokal körning och systemrapportering      │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│            Ursprungliga Linux-verktyg         │
│            APT / dpkg / pacman                │
└───────────────────────────────────────────────┘
```

Varje lager har ett specifikt ansvar.

Gränssnittet tillhandahåller interaktion.

API:t framtvingar policy.

SQLite tillhandahåller beständigt tillstånd.

Agenten utför kontrollerad körning på klientsidan.

Den ursprungliga pakethanteraren utför den faktiska systemförändringen.

---

## Slutlig princip

LUMS är byggt kring en central princip:

> **Observera systemet. Kontrollera förändringen. Registrera resultatet.**

Den principen gäller för programvaruarkitekturen, uppdateringskörning, säkerhetsmål,
återhämtningsmekanismer och dokumentation.