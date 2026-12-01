# Dokumentacja Bezpieczeństwa LUMS

**LUMS — Serwer Zarządzania Aktualizacjami Linux**

Ten dokument opisuje bieżącą architekturę bezpieczeństwa, wdrożone kontrole bezpieczeństwa, wyniki audytu bezpieczeństwa, ograniczenia operacyjne i decyzje projektowe związane z bezpieczeństwem LUMS.

Dokument odzwierciedla **aktualny stan wdrożonego systemu**. Planowane lub przyszłe ulepszenia są wyraźnie identyfikowane jako takie.

---

# Zasady Bezpieczeństwa

LUMS przestrzega podejścia obronnego w głąb zarządzania aktualizacjami Linux.

Model bezpieczeństwa rozdziela autentykację administracyjną, autentykację klienta, autoryzację, kontrolowaną egzekucję aktualizacji i rejestrowanie audytu.

Główne cele bezpieczeństwa to:

* uwierzytelniany dostęp administracyjny
* autoryzacja oparta na rolach
* uwierzytelniona komunikacja klienta
* kontrolowana egzekucja aktualizacji
* ochrona przed jednoczesnym wykonywaniem zadań
* odzyskowalne zadania aktualizacji
* chronione sekrety
* kontrolowana egzekucja kontenera
* operacje wrażliwe na bezpieczeństwo, które można audytować
* przewidywalna obsługa błędów
* testowanie regresji bezpieczeństwa

LUMS jest przeznaczony głównie dla kontrolowanej infrastruktury, laboratorium i wewnętrznych środowisk sieciowych.

Nie powinno być narażone bezpośrednio na publiczny Internet bez dodatkowego przeglądu bezpieczeństwa i odpowiednich kontroli sieciowych.

---

# Architektura Bezpieczeństwa

LUMS składa się z następujących komponentów istotnych dla bezpieczeństwa:

* Interfejs administracji sieciowej
* REST API
* Baza danych SQLite
* Agent LUMS na zarządzanych klientach
* Backend zarządzania pakietami APT i pacman
* Mechanizmy odrzyskiwania i prac aktualizacyjnych
* Odwrotny proxy Nginx HTTPS
* Wzmocniony kontener Docker

Podstawowy przepływ zarządzania to:

Browser → HTTPS/Nginx → LUMS API → SQLite → LUMS Agent → Package Manager → Result → SQLite → Web UI

Autentykacja i autoryzacja są celowo oddzielone.

Prawidłowa sesja uwierzytelniająca nie daje automatycznie dostępu do wszystkich operacji administracyjnych.

Autoryzacja jest wymuszana po stronie serwera. Interfejs sieciowy dodatkowo ukrywa funkcje, które nie są dostępne dla bieżącej roli, ale widoczność interfejsu użytkownika nigdy nie jest traktowana jako granica bezpieczeństwa.

---

## Autentykacja Administracyjna

Użytkownicy administracyjni uwierzytelniają się za pośrednictwem interfejsu sieciowego LUMS.

Hasła nigdy nie są przechowywane w postaci zwykłego tekstu. LUMS używa haszowania hasła opartego na Argon2 do przechowywania hasła.

Sesje administracyjne używają:

* uwierzytelnionej obsługi sesji po stronie serwera
* wygaśnięcia sesji
* regeneracji sesji
* ochrony CSRF dla żądań przeglądarki zmieniających stan
* ograniczenia szybkości logowania
* anulowania sesji podczas wylogowania
* walidacji roli po stronie serwera

Autentykacja i autoryzacja pozostają oddzielnymi kontrolami bezpieczeństwa.

Pomyślnie uwierzytelniony użytkownik musi nadal posiadać wymaganą uprawnienie
dla chronionych operacji.

---

# Kontrola Dostępu Oparta na Rolach

LUMS aktualnie wspiera trzy role użytkowników sieciowych:

* `administrator`
* `operator`
* `przeglądający`

Szablony ról są przechowywane w `users.role`; poszczególne uprawnienia są przechowywane
po stronie serwera w `user_permissions`.

Serwer ładuje efektywne uprawnienia dla każdego uwierzytelnionego konta.
Informacje o uprawnieniach po stronie klienta kontrolują tylko prezentację i nigdy
nie zastępują autoryzacji po stronie serwera.

## Administrator

Administratorzy mają pełny dostęp administracyjny i operacyjny.

Mogą:

* przeglądać klientów
* tworzyć klientów
* wyłączać klientów
* obracać tokeny klientów
* przeglądać zainstalowane pakiety i dostępne aktualizacje
* tworzyć zadania aktualizacji
* wykonywać obsługiwane operacje aktualizacji
* przeglądać historię zadań aktualizacji
* używać zarządzania pakietami
* używać funkcji konserwacji systemu
* zarządzać użytkownikami
* zarządzać rolami użytkowników
* uzyskiwać dostęp do funkcji administracyjnych

## Operator

Operatorzy mogą wykonywać operacyjne zadania zarządzania aktualizacjami.

Mogą:

* przeglądać klientów
* przeglądać zainstalowane pakiety i dostępne aktualizacje
* tworzyć zadania aktualizacji
* wykonywać obsługiwane operacje aktualizacji
* przeglądać historię zadań aktualizacji
* używać zarządzania pakietami
* używać funkcji konserwacji systemu

Operatorzy nie mogą:

* zarządzać użytkownikami
* zmieniać role użytkowników
* tworzyć klientów
* wyłączać klientów
* obracać tokeny klientów

## Przeglądający

Przeglądający mają ograniczony dostęp tylko do odczytu.

Mogą:

* przeglądać klientów
* przeglądać zainstalowane oprogramowanie

Poniższe obszary zarządzania są ukryte przed kontami przeglądającego:

* Aktualizacje
* Zadania aktualizacji
* Historia aktualizacji
* Zarządzanie pakietami
* Konserwacja systemu

Konta przeglądające nie mogą wykonywać operacji zmieniających stan zarządzania aktualizacjami.

Serwer niezależnie wymusza te ograniczenia poprzez uwierzytelnianie
i sprawdzanie uprawnień dla każdego użytkownika.

---

# Autentykacja Klienta

Każdy zarządzany klient LUMS używa indywidualnego tokena Bearer.

Mechanizm uwierzytelniania podąża za modelem:

`Authorization: Bearer <CLIENT_TOKEN>`

Serwer nie przechowuje tokenów klientów jako wartości zwykłego tekstu.

Zamiast tego LUMS przechowuje skrót SHA-256 w formacie szesnastkowym tokena klienta.

Przepływ uwierzytelniania to:

Client Token → SHA-256 → Token Digest → SQLite

Uwierzytelnianie klienta weryfikuje uwierzytelniony token względem zarejestrowanego klienta i dodatkowo sprawdza odpowiedni stan klienta.

Model bezpieczeństwa nie używa adresu IP źródłowego jako jedynego dowodu tożsamości klienta.

Pozwala to LUMS na pracę w:

* prywatnych sieciach laboratoryjnych
* izolowanej infrastrukturze
* sieciach opartych na NAT
* środowiskach offline
* sieciach, gdzie adresy klientów mogą się zmieniać

Tokeny klientów mogą być obracane przez upoważnionych administratorów.

Rotacja tokena generuje token zastępczy, przechowuje tylko jego skrót, unieważnia token poprzedni, rejestruje działanie administracyjne w dzienniku audytu i prezentuje token zastępczy jednorazowo.

Wartości tokenów klientów w zwykłym tekście nie są zapisywane w rekordach audytu.

---

# Bezpieczeństwo Telemetrii

Dane telemetryczne (CPU, pamięć, metryki sieciowe) podlegają temu samemu modelowi uwierzytelniania i autoryzacji co inne komponenty po stronie klienta.

## Przesłanie Telemetrii

Próbki telemetrii są przesyłane przez `POST /api/telemetry` i wymagają:

* Uwierzytelniania klienta przy użyciu tego samego tokena klienta co raportowanie aktualizacji
* HTTPS dla połączeń zdalnych (zwykły HTTP tylko dla `127.0.0.1`, `localhost`, `::1`)
* Opcjonalnej weryfikacji certyfikatu CA dla niestandardowych urzędów certyfikacji

Punkt końcowy telemetrii weryfikuje:

* Uwierzytelnianie tokena klienta względem przechowywanych skrótów SHA-256
* Strukturę ładunku i typy pól
* Zakresy numeryczne (CPU i pamięć 0-100%, bajty nieujemne)
* Świeżość próbki (odrzuca próbki ze zbyt starymi lub przyszłościowymi znacznikami czasu)

Nieprawidłowe ładunki są odrzucane z odpowiednimi kodami stanu HTTP.
| Audyt | Obszar                                   | Status                    |
| ----- | ---------------------------------------- | ------------------------- |
| #01   | Klucze obce SQLite                       | PASS                      |
| #02   | Konfiguracja runtime SQLite              | PASS                      |
| #03   | Obsługa limitów czasu aktualizacji       | PASS                      |
| #04   | Ograniczanie szybkości logowania         | PASS                      |
| #05   | Walidacja danych wejściowych API         | PASS                      |
| #06   | Unieważnianie sesji                      | PASS                      |
| #07   | Rotacja tokenów klientów                 | PASS                      |
| #08   | Obsługa adresów IP / sieci offline       | PASS                      |
| #09   | Odzyskiwanie zadań / punkty kontrolne    | PASS                      |
| #10   | Odporność APT                            | PASS                      |
| #11   | Wykrywanie ponownego uruchomienia Arch   | PASS                      |
| #12   | Testy jednostkowe / walidacja wyników API | PASS                     |
| #13   | Testy symulacyjne                        | PASS                      |
| #14   | Ciągła integracja                        | PASS                      |
| #15   | Logowanie aplikacji / audytu             | PASS                      |
| #16   | Wersjonowanie / wydania                  | Sprawdź [Releases](https://github.com/NovaForgeCtrl/LUMS/releases) i [tagi](https://github.com/NovaForgeCtrl/LUMS/tags) |
| #17   | Kontrola dostępu oparta na rolach        | PASS                      |

Tabela rejestruje zakres i wyniki wcześniejszych weryfikacji; nie jest certyfikacją ani gwarancją dla późniejszych rewizji. Odpowiednie kontrole należy ponownie wykonać na dokładnym kodzie przeznaczonym do wdrożenia. Dostępność wydań jest dynamiczna: sprawdź [Releases](https://github.com/NovaForgeCtrl/LUMS/releases) i [tagi](https://github.com/NovaForgeCtrl/LUMS/tags) repozytorium, zamiast wnioskować o stanie na podstawie tego dokumentu.

Token klienta nie jest zawarty w ładunku JSON i nie jest rejestrowany w danych wyjściowych agenta.

## Kontrola dostępu telemetrii

Zapytania o historię telemetrii i przegląd floty wymagają uprawnień `clients.view`.

Poniższe punkty końcowe wymagają uwierzytelniania:

* `GET /api/telemetry/history/<client_id>?hours=1-168` - historia klienta
* `GET /api/telemetry/overview` - podsumowanie floty

Żądania nieuwierzytelnione lub nieautoryzowane są odrzucane.

## Klasyfikacja danych telemetrycznych

Telemetria zawiera wyłącznie metryki zasobów systemowych:

* Procent wykorzystania CPU
* Procent i bajty wykorzystania pamięci
* Liczniki bajtów sieciowych (kumulatywne, bez danych ładunku)

Telemetria **nie** zawiera:

* Operacji zarządzania pakietami
* Wyjścia poleceń lub dzienników
* Aktywności użytkownika
* Zawartości plików
* Danych pakietów sieciowych
* Prywatnych wartości konfiguracji

Ta klasyfikacja danych ogranicza telemetrię do metryk wykorzystania zasobów odpowiednich do monitorowania operacyjnego.

## Przechowywanie i przechowywanie danych

Próbki telemetrii są przechowywane w tabeli `telemetry_samples` z następującym schematem:

```sql
CREATE TABLE telemetry_samples (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    client_id INTEGER NOT NULL,
    timestamp TEXT NOT NULL,
    cpu_percent REAL NOT NULL,
    memory_percent REAL NOT NULL,
    memory_total_bytes INTEGER NOT NULL,
    memory_available_bytes INTEGER NOT NULL,
    network_rx_bytes INTEGER,
    network_tx_bytes INTEGER,
    FOREIGN KEY (client_id) REFERENCES clients(id)
)
```

Dane starsze niż 7 dni są automatycznie usuwane podczas przetwarzania nowych zgłoszeń telemetrii.

Dane telemetryczne podlegają tym samym rozważaniom dotyczącym kopii zapasowych i szyfrowania co reszta bazy danych LUMS.

Kopie zapasowe nie są szyfrowane przez LUMS; użyj szyfrowania na poziomie hosta lub oddzielnego szyfrowania kopii zapasowych, jeśli jest to wymagane.

---

# Audyt Bezpieczeństwa

Audyt bezpieczeństwa przeprowadzany jest stopniowo.

Każdy obszar audytu jest przeglądany względem rzeczywistej implementacji, po którym następują testy zautomatyzowane, weryfikacja izolowana lub weryfikacja produkcyjna, gdzie ma to zastosowanie.

Bieżące obszary audytu:

| Audyt | Obszar                                      | Status                    |
| ----- | ------------------------------------------- | ------------------------- |
| #01   | Klucze obce SQLite                          | PASS                      |
| #02   | Konfiguracja runtime SQLite                 | PASS                      |
| #03   | Obsługa limitów czasu aktualizacji          | PASS                      |
| #04   | Ograniczanie szybkości logowania            | PASS                      |
| #05   | Walidacja danych wejściowych API            | PASS                      |
| #06   | Unieważnianie sesji                         | PASS                      |
| #07   | Rotacja tokenów klientów                    | PASS                      |
| #08   | Obsługa adresów IP / sieci offline          | PASS                      |
| #09   | Job Recovery / Checkpointing           | PASS                      |
| #10   | APT Robustness                         | PASS                      |
| #11   | Arch Reboot Detection                  | PASS                      |
| #12   | Unit Tests / API Result Validation     | PASS                      |
| #13   | Simulation Tests                       | PASS                      |
| #14   | Continuous Integration                 | PASS                      |
| #15   | Application / Audit Logging            | PASS                      |
| #16   | Versioning / Releases                  | REVIEWED — OPEN BY DESIGN |
| #17   | Kontrola Dostępu Oparta na Rolach              | PASS                      |
| #18   | Documentation Review                   | IN PROGRESS               |

Audyt #16 celowo różni się od powyższych technicznych kontroli bezpieczeństwa.

LUMS aktualnie nie posiada oficjalnego wydania stabilnego, tagu wersji ani wydania GitHub. Jest to zamierzone, ponieważ projekt pozostaje w aktywnym opracowaniu.

Audyt #18 pozostaje otwarty, dopóki cały zestaw dokumentacji nie zostanie przeanalizowany i zsynchronizowany z bieżącą implementacją.

# Audyt Bezpieczeństwa #01

## Klucze obce SQLite

SQLite foreign-key enforcement is enabled for application database connections.

The application explicitly enables:

`PRAGMA foreign_keys = ON`

To zapewnia wymuszenie integralności referencyj nej dla relacji między powiązanymi rekordami bazy danych.

Audyt zweryfikował:

* wymuszanie kluczy obcych w runtime
* integralność kluczy obcych
* zachowanie cyklu życia klienta
* zachowanie wyłączenia klienta
* zachowanie historycznych informacji o zadaniach
* zachowanie informacji audytowych

Stan klienta jest obsługiwany konserwatywnie.

Where appropriate, clients are disabled rather than removed in a way that would destroy historical operational information.

**Status: PASS**

---

# Audyt Bezpieczeństwa #02

## Konfiguracja Runtime SQLite

Produkcyjna baza danych SQLite została przeanalizowana pod kątem konfiguracji runtime.

Zweryfikowana konfiguracja produkcyjna to:

* `journal_mode`: `wal`
* `busy_timeout`: `5000`
* `synchronous`: `2`

Aplikacja wyraźnie włącza:

`PRAGMA foreign_keys = ON`

Produkcyjna baza danych obecnie używa trybu WAL.

Konfiguracja bazy danych została udokumentowana na podstawie rzeczywistego zweryfikowanego stanu produkcyjnego, a nie historycznej konfiguracji rozwojowej.

Skonfigurowany timeout zajętości zmniejsza natychmiastowe błędy bazy danych, gdy inna transakcja tymczasowo przechowuje bazę danych.

Ustawienie klucza obcego na poziomie aplikacji zapewnia integralność referencyjną dla każdego połączenia z bazą danych.

Audyt obejmował weryfikację produkcyjną aktywnej konfiguracji SQLite.

**Status: PASS**

---

# Audyt Bezpieczeństwa #03

## Obsługa limitów czasu aktualizacji i procesów

Wykonanie aktualizacji jest chronione przed nieskończonym blokowaniem procesów menedżera pakietów.

Przepływ wykonania to:

Uruchamianie procesu
↓
Odczytywanie wyjścia procesu
↓
Monitorowanie limitu czasu
↓
Osiągnięty limit czasu?
↓
Zakończenie procesu
↓
Okres przejścia
↓
Proces nadal uruchomiony?
↓
Wymuszenie zakończenia procesu, jeśli wymagane
↓
Zakończenie zadania

Implementacja wykorzystuje kontrolowaną obsługę podprocesów, dzięki czemu procesy milczące nie mogą blokować się nieskończenie podczas oczekiwania na wyjście.

Obsługa limitów czasu została przetestowana względem:

* procesów milczących
* normalnego zakończenia procesu
* warunków limitu czasu
* procesów odpornych na normalne zakończenie
* rezerwowego wymuszenia
* zachowania limitu czasu na poziomie integracji

Mechanizm limitu czasu zapobiega pozostawaniu operacji zarządzania pakietami w nieskończonym stanie aktywnym.

Błędy i warunki limitu czasu są zwracane jako kontrolowane wyniki zadań i rejestrowane w stanie zadania.

Obecna udokumentowana wersja agenta LUMS to:

`1.7.0`

**Status: PASS**

---

# Audyt Bezpieczeństwa #04

## Ograniczanie szybkości logowania

Próby logowania administracyjnego są ograniczane.

Obecna polityka eskalacji to:

* 5 nieudanych prób → 30 sekund
* 6 nieudanych prób → 60 sekund
* 7 nieudanych prób → 120 sekund
* 8 lub więcej nieudanych prób → 300 sekund

Stan ograniczenia szybkości jest utrwalany w SQLite.

Równoczesne błędy logowania używają blokowania transakcji bazy danych z:

`BEGIN IMMEDIATE`

To zapobiega obejściu przeznaczonego stanu ograniczenia szybkości przez równoczesne błędy uwierzytelniania poprzez warunki wyścigu.

Pomyślne uwierzytelnianie czyści odpowiedni stan błędu.

Audyt obejmował:

* odizolowane zachowanie ograniczenia szybkości
* równoczesne błędy uwierzytelniania
* wycofanie transakcji
* obsługę blokady bazy danych
* zachowanie resetowania pomyślnego logowania
* zdarzenia audytu ograniczenia szybkości
* zachowanie logowania w produkcji

Ogranicznik szybkości zapewnia zatem kontrolę po stronie serwera przed powtarzającymi się próbami uwierzytelniania, zamiast polegać na zachowaniu po stronie klienta.

**Status: PASS**

---

## Stan audytu po części 2

Pierwsze cztery obszary audytu bezpieczeństwa są kompletne:

| Audyt | Obszar                              | Status |
| ----- | ----------------------------------- | ------ |
| #01   | Klucze obce SQLite                  | PASS   |
| #02   | Konfiguracja runtime SQLite         | PASS   |
| #03   | Obsługa limitu czasu/przetwarzania  | PASS   |
| #04   | Ograniczanie szybkości logowania    | PASS   |

Poniższe obszary audytu są udokumentowane w sekcjach następujących:

* #05 Walidacja danych wejściowych API
* #06 Unieważnianie sesji
* #07 Rotacja tokenów klientów
* #08 Obsługa adresów IP / sieci offline
* #09 Odzyskiwanie zadań / punkt kontrolny
* #10 Niezawodność APT
* #11 Wykrywanie ponownego uruchomienia Arch
* #12 Testy jednostkowe / walidacja wyników API
* #13 Testy symulacyjne
* #14 Ciągła integracja
* #15 Rejestrowanie aplikacji / audytu
* #16 Wersjonowanie / wydania
* #17 Kontrola dostępu oparta na rolach

Audyt #18 - Przegląd dokumentacji - pozostaje otwarty do czasu przejrzenia kompletnego zestawu dokumentacji i zsynchronizowania z obecną implementacją.

# Audyt Bezpieczeństwa #05

## Walidacja danych wejściowych API

LUMS weryfikuje wrażliwe na bezpieczeństwo dane wejściowe API po stronie serwera.

Wartości dostarczone przez klienta nie są zaufane jedynie dlatego, że pochodzą z uwierzytelnionego interfejsu sieciowego lub zarejestrowanego klienta.

Walidacja jest stosowana do odpowiednich parametrów API, w tym:

* identyfikatory klientów
* nazwy pakietów
* akcje zadań aktualizacji
* listy pakietów
* parametry wyszukiwania
* parametry zarządzania użytkownikami
* operacje tokenów klientów
* dane wyników zadań

Nazwy pakietów są weryfikowane zanim zostaną przekazane do operacji zarządzania pakietami.

API zadań aktualizacji akceptuje tylko wyraźnie obsługiwane działania.

Obecnie obsługiwane działania związane z pakietami to:

* `INSTALL_PACKAGE`
* `REMOVE_PACKAGE`
* `UPDATE_PACKAGE`
* `UPDATE_SYSTEM`

Nieoczekiwane działania są odrzucane.

Listy pakietów są weryfikowane przed utworzeniem zadania.

W przypadku `UPDATE_PACKAGE` żądany pakiet musi być również obecny w dostępnych informacjach o aktualizacjach klienta.

Zapytania bazy danych używają sparametryzowanego SQL, a nie konstruowania instrukcji SQL na podstawie niezaufanych danych wejściowych.

To zapobiega interpretacji wartości kontrolowanych przez użytkownika jako składni SQL.

Audyt obejmował negatywne testowanie danych wejściowych i przypadki testowe zorientowane na iniekcje SQL.

Kontrole walidacji zostały również zweryfikowane za pośrednictwem zautomatyzowanego zestawu testów.

**Status: PASS**

---

# Audyt Bezpieczeństwa #06

## Unieważnianie sesji

LUMS chroni uwierzytelnione sesje administracyjne przed kontynuowaniem użytku po wylogowaniu.

Obsługa sesji obejmuje:

* uwierzytelnionym sesje po stronie serwera
* wygaśnięcie sesji
* regeneracja sesji
* unieważnianie wylogowania
* sprawdzenia uwierzytelniania po stronie serwera
* walidacja roli po stronie serwera

Wylogowanie unieważnia aktywną uwierzytelnioną sesję.

Chronione punkty końcowe API wymagają uwierzytelnionej sesji i nie polegają na stanie po stronie klienta, aby określić, czy użytkownik pozostaje uwierzytelniony.

Stan sesji jest zatem oceniany przez serwer dla chronionych operacji.

Żądania przeglądarki zmieniające stan dodatkowo wymagają ochrony CSRF.

Audyt zweryfikował, że:

* uwierzytelniony dostęp działa normalnie
* chronione punkty końcowe odrzucają żądania nieuwierzytelniajne
* wylogowanie unieważnia aktywną sesję
* poprzednio uwierzytelniona sesja nie może kontynuować używania chronionej funkcjonalności po unieważnieniu
* informacje o rolach są oceniane po stronie serwera

**Status: PASS**

---

# Audyt Bezpieczeństwa #07

## Rotacja tokenów klientów

Each managed LUMS client uses an individual authentication token.

Client tokens are not stored as plaintext values.

Instead, LUMS stores the SHA-256 hexadecimal digest of the client token.

The authentication model is:

`Authorization: Bearer <CLIENT_TOKEN>`

The server hashes the supplied token and compares the resulting digest with the registered client token digest.

Authorized administrators can rotate a client's token.

Token rotation performs the following operations:

1. Generate a replacement token.
2. Calculate its SHA-256 digest.
3. Replace the stored client-token digest.
4. Invalidate the previous token.
5. Record the administrative action in the audit log.
6. Present the replacement token to the administrator.

The previous token cannot authenticate after rotation.

Wartości tokenów w zwykłym tekście nie są zapisywane w dziennikach audytu.

Audyt zweryfikował:

* pomyślne uwierzytelnienie tokenem
* przechowywanie skrótu tokenu
* rotację tokenu
* unieważnianie poprzedniego tokenu
* uwierzytelnienie tokenem zastępczym
* wymagania autoryzacji dla rotacji tokenu
* logowanie audytowe
* ochronę przed nieautoryzowaną rotacją

Rotacja tokenów klienta jest ograniczona do administratorów.

Operatorzy i przeglądający nie mogą obracać tokenów klientów.

**Status: PASS**

---

# Audyt Bezpieczeństwa #08

## IP Address Handling and Offline Networks

LUMS does not use a client's source IP address as the sole proof of client identity.

Client authentication is based on the registered client token.

This design is intentional because managed clients may operate in environments where their network address changes.

Supported deployment scenarios include:

* private laboratory networks
* NAT-based networks
* isolated infrastructure
* dynamically addressed clients
* offline environments
* controlled internal networks

The server therefore separates:

**Network location**

from:

**Client identity**

A valid client token identifies the registered client.

The client's network address may still be recorded for operational and audit purposes, but it is not treated as an authentication credential.

The implementation also avoids assumptions that a client must be reachable from a fixed address.

Jest to szczególnie ważne dla laboratoryjnych środowisk i infrastruktury, gdzie topologia sieci może się zmienić bez zmiany tożsamości logicznej systemu zarządzanego.

Audyt zweryfikował uwierzytelnienie klienta bez polegania na stałym adresie IP źródła.

**Status: PASS**

---

# Stan audytu po części 3

Następujące obszary audytu bezpieczeństwa są ukończone:

| Audyt | Obszar                                      | Status |
| ----- | ------------------------------------------- | ------ |
| #01   | Klucze obce SQLite                          | PASS   |
| #02   | Konfiguracja runtime SQLite                 | PASS   |
| #03   | Limit czasu aktualizacji / obsługa procesów | PASS   |
| #04   | Ograniczanie szybkości logowania            | PASS   |
| #05   | Walidacja danych wejściowych API            | PASS   |
| #06   | Unieważnianie sesji                         | PASS   |
| #07   | Rotacja tokenów klientów                    | PASS   |
| #08   | Obsługa adresów IP / sieci offline          | PASS   |

Następna sekcja obejmuje:

* #09 Odzyskiwanie zadań / punkty kontrolne
* #10 Odporność APT
* #11 Wykrywanie ponownego uruchomienia Arch
* #12 Testy jednostkowe / walidacja wyników API

# Audyt Bezpieczeństwa #09

## Job Recovery and Checkpointing

LUMS update jobs are designed to recover safely from interrupted execution.

Update jobs maintain persistent state in the SQLite database.

Individual package operations are tracked separately from the overall job state.

This allows the Agent to determine which package operations have already completed successfully before an interrupted job is resumed.

During recovery, successfully completed package operations are not executed again.

The recovery logic therefore follows the principle:

`Persistent Job State → Determine Completed Work → Skip Completed Items → Continue Remaining Work`

This reduces the risk of unnecessary repeated package operations after:

* agent interruption
* process termination
* system restart
* temporary communication failure
* ponowne uruchomienie kontenera
* inne przerwy w wykonywaniu

Audyt zweryfikował odzyskiwanie zadań przerwanych i zachowanie punktów kontrolnych.

Odzyskiwanie zostało przetestowane z zadaniami zawierającymi wiele operacji pakietów i z wcześniej pomyślnymi elementami pakietów.

Audyt potwierdził, że ukończona praca jest zachowywana i pozostała praca może być kontynuowana bez zbędnego powtarzania pomyślnych operacji.

**Status: PASS**

---

# Audyt Bezpieczeństwa #10

## Odporność APT

Debian-based package operations are executed through the LUMS package-management layer.

APT-related update operations were reviewed for reliable detection of package-manager state and update results.

The implementation accounts for cases where package-management commands may return successfully while requiring additional interpretation of their output or resulting system state.

Detekcja aktualizacji APT została utwardzona, aby uniknąć polegania na jednym prostym warunku wyjścia komendy.

Audyt obejmował testowanie:

* normalnych operacji APT
* dostępnych aktualizacji pakietów
* instalacji pakietu
* usunięcia pakietu
* wykonywania zadania aktualizacji
* obsługi wyników APT
* zachowania detekcji aktualizacji

Odpowiednie utwardzenie zostało zacommitowane jako:

`c76f331 security: harden apt update detection`

Celem jest zapewnienie, że LUMS nie będzie nieprawidłowo raportować stan zarządzania pakietami wyłącznie na podstawie niekompletnego lub niejasnego wyjścia komendy.

**Status: PASS**

---

# Audyt Bezpieczeństwa #11

## Detekcja ponownego uruchomienia Arch Linux

Operacje pakietów Arch Linux mogą skutkować stanem systemu, gdzie ponowne uruchomienie jest wymagane lub zalecane.

LUMS dlatego ocenia wynikowy stan systemu po odpowiednich operacjach zarządzania pakietami.

Agent rozróżnia normalnego zakończenie operacji pakietu od sytuacji, gdzie wymagane jest ponowne uruchomienie.

Stan ponownego uruchomienia jest raportowany z powrotem do serwera LUMS jako część wyniku zadania.

Pozwala to interfejsowi zarządzania na rozróżnienie między:

* pomyślną operacją pakietu
* pomyślną operacją z wymaganiem ponownego uruchomienia
* operacją nie powiodła się

Audyt zweryfikował detekcję ponownego uruchomienia Arch Linux przy użyciu rzeczywistej ścieżki wykonywania zarządzania pakietami.

Implementacja została przetestowana pod kątem warunków wymagających ponownego uruchomienia i warunków normalnego zakończenia.

**Status: PASS**

---

# Audyt Bezpieczeństwa #12

## Unit Tests and API Result Validation

Zachowanie wrażliwe na bezpieczeństwo jest objęte zautomatyzowanymi testami.

Zestaw testów obejmuje pokrycie dla uwierzytelniania, autoryzacji, walidacji API, zadań aktualizacji, zarządzania pakietami, uwierzytelniania klienta i obsługi wyników.

Ścieżka wyników od Agenta do serwera była specjalnie przejrzana, aby upewnić się, że wyniki zadań nie mogą arbitralnie zmieniać niezwiązanego stanu po stronie serwera.

Przetworzenie wyników waliduje przesłane informacje przed zastosowaniem zmian stanu do odpowiedniego zadania aktualizacji.

Walidacja obejmuje odpowiednie pola wyników i oczekiwane relacje zadań.

Zapobiega to uwierzytelnionym klientom w swobodnym wyborze niezwiązanych zadań lub wstrzykowaniu arbitralnego stanu do bazy danych zadań aktualizacji.

Zestaw testów bezpieczeństwa również obejmuje przypadki negatywne i nieautoryzowane.

Uruchom całą zautomatyzowaną suite testów z głównego katalogu repozytorium za pomocą
`./.venv-test/bin/pytest -q`. Liczba testów zmienia się w czasie; użyj
wyniku bieżącego uruchomienia zamiast stałej liczby w tym dokumencie.

Odpowiednie kontrole bezpieczeństwa zostały dodatkowo zweryfikowane poprzez ukierunkowane przebiegi testów podczas audytu.

**Status: PASS**

---

# Stan audytu po części 4

Następujące obszary audytu bezpieczeństwa są ukończone:

| Audyt | Obszar                                      | Status |
| ----- | ------------------------------------------- | ------ |
| #01   | Klucze obce SQLite                          | PASS   |
| #02   | Konfiguracja runtime SQLite                 | PASS   |
| #03   | Limit czasu aktualizacji / obsługa procesów | PASS   |
| #04   | Ograniczanie szybkości logowania            | PASS   |
| #05   | Walidacja danych wejściowych API            | PASS   |
| #06   | Unieważnianie sesji                         | PASS   |
| #07   | Rotacja tokenów klientów                    | PASS   |
| #08   | Obsługa adresów IP / sieci offline          | PASS   |
| #09   | Odzyskiwanie zadań / punkty kontrolne       | PASS   |
| #10   | Odporność APT                               | PASS   |
| #11   | Wykrywanie ponownego uruchomienia Arch      | PASS   |
| #12   | Testy jednostkowe / walidacja wyników API   | PASS   |

Następna sekcja obejmuje:

* #13 Testy symulacyjne
* #14 Ciągła integracja
* #15 Rejestrowanie aplikacji / audytu
* #16 Wersjonowanie / wydania

# Audyt Bezpieczeństwa #13

## Testy symulacyjne

LUMS zapewnia mechanizm symulacji do testowania przepływów zarządzania aktualizacjami bez wykonywania odpowiedniej operacji zarządzania pakietami w zarządzanym systemie.

Symulacja jest zaimplementowana na poziomie wykonywania Agenta.

Gdy symulacja jest włączona, operacje zarządzania pakietami są reprezentowane i przetwarzane bez zastosowania żądanej zmiany pakietu do systemu operacyjnego.

Pozwala to na testowanie zachowania zadania aktualizacji bez celowego modyfikowania zarządzanego systemu.

Testy symulacyjne obejmują odpowiednie ścieżki zarządzania aktualizacjami, w tym:

* instalacja pakietu
* usunięcie pakietu
* aktualizacje pakietów
* aktualizacje systemu
* wykonywanie zadania
* raportowanie wyników
* pomyślne zakończenie
* obsługa błędów

Mechanizm symulacji został użyty podczas audytu bezpieczeństwa, aby zweryfikować tworzenie zadań, wykonywanie Agenta, obsługę wyników i przejścia stanu po stronie serwera niezależnie od rzeczywistych modyfikacji pakietów.

Tryb symulacji jest mechanizmem testowania i nie zastępuje kontroli autoryzacji normalnych operacji aktualizacji.

**Status: PASS**

---

# Audyt Bezpieczeństwa #14

## Ciągła integracja

LUMS używa zautomatyzowanego testowania, aby wykryć regresje bezpieczeństwa i funkcjonalne przed rozważeniem zmian za ukończone.

Proces CI wykonuje automatyczną suite testów dla projektu.

Środowisko testowe weryfikuje aplikację i funkcjonalność wrażliwą na bezpieczeństwo niezależnie od produkcyjnego kontenera.

Proces CI obejmuje walidację:

* uwierzytelniania
* autoryzacji
* RBAC
* zachowania API
* obsługi zadań aktualizacji
* zachowania zarządzania pakietami
* uwierzytelniania klienta
* walidacji wyników zadań
* obsługi błędów wrażliwej na bezpieczeństwo

Audyt CI został przejrzany po zmianach utwardzania bezpieczeństwa.

Ostateczna zweryfikowana suite testów zakończyła się pomyślnie.

Liczba testów zmienia się w miarę ewolucji projektu. CI zapewnia zautomatyzowaną
barierę regresji dla zmian aplikacji istotnych dla bezpieczeństwa.

**Status: PASS**

---

# Audyt Bezpieczeństwa #15

## Application and Audit Logging

LUMS records security-sensitive administrative and operational events through application-level audit logging.

Audit logging is designed to provide an operational history without storing sensitive credentials.

Relevant security-sensitive actions include events such as:

* authentication-related security events
* administrative actions
* client management
* client-token operations
* update-job creation
* update-job execution
* security-relevant failures

Sensitive credential material is excluded from audit records.

In particular:

* passwords are not logged
* plaintext client tokens are not logged
* secret values are not intentionally written to audit records

Rekordy audytu są skojarzone z odpowiednim kontekstem administracyjnym lub operacyjnym, gdzie ma to zastosowanie.

Implementacja logowania audytu została przejrzona pod kątem:

* pokrycia zdarzeń wrażliwych na bezpieczeństwo
* wykluczenia poświadczeń
* możliwości śledzenia administracyjnego
* obsługi awarii
* trwałości odpowiednich informacji audytu

System logowania jest przeznaczony do wsparcia zarówno rozwiązywania problemów operacyjnych, jak i dochodzeń bezpieczeństwa.

**Status: PASS**

---

# Audyt Bezpieczeństwa #16

## Wersjonowanie i wydania

Wersjonowanie i zarządzanie wydaniami zostały przejrzane jako część audytu bezpieczeństwa.

LUMS jest obecnie w aktywnym opracowaniu i nie ma jeszcze oficjalnego stabilnego wydania.

Obecny stan repozytorium dlatego celowo zawiera:

* brak oficjalnej stabilnej wersji wydania
* brak tagu wydania
* brak Wydania GitHub

Wersjonowanie i zarządzanie wydaniami są częścią przeglądu bezpieczeństwa, ponieważ operatorzy muszą móc zidentyfikować dokładny wdrażany kod i artefakty. Dostępność wydań i wersje komponentów zmieniają się niezależnie od tego przewodnika. Sprawdź aktualne [tagi](https://github.com/NovaForgeCtrl/LUMS/tags) i stronę [Releases](https://github.com/NovaForgeCtrl/LUMS/releases) repozytorium oraz metadane wersji w dokładnej rewizji wdrażanego kodu źródłowego. Nie traktuj tego dokumentu jako aktualnego katalogu wydań.

Bieżące wersje komponentów obejmują:

* LUMS Agent: `1.7.0`
* LUMS Watcher: `1.2.1`

Obecnie nie istnieje pojedyncza formalna liczba wersji reprezentująca kompletną aplikację LUMS.

Jest to celowa decyzja stanu projektu, a nie przypadkowe pominięcie.

Planowany proces wydania to:

1. Ukończyć prace nad implementacją.
2. Ukończyć przegląd bezpieczeństwa.
3. Przejrzeć i zsynchronizować dokumentację.
4. Ukończyć całą zautomatyzowaną suite testów.
5. Zweryfikować CI.
6. Zdefiniować wersję wydania.
7. Utworzyć odpowiedni tag Git.
8. Opublikować wydanie GitHub.
9. Zachować wydanie jako udokumentowaną linię bazową.

Nie tworzy się oficjalnego wydania tylko dlatego, że audyt bezpieczeństwa osiąga konkretny numer audytu.

Tworzenie wydania będzie miało miejsce dopiero po ukończeniu pozostałych prac nad implementacją i dokumentacją.

**Status: PRZEGLĄDZIANE — OTWARTE Z PROJEKTU**

Wydanie należy opublikować dopiero po ukończeniu implementacji, przeglądu bezpieczeństwa, dokumentacji i testów regresji dla danej rewizji.

---

# Stan audytu po części 5

Następujące obszary audytu bezpieczeństwa są ukończone:

| Audyt | Obszar                                      | Status                    |
| ----- | ------------------------------------------- | ------------------------- |
| #01   | Klucze obce SQLite                          | PASS                      |
| #02   | Konfiguracja runtime SQLite                 | PASS                      |
| #03   | Limit czasu aktualizacji / obsługa procesów | PASS                      |
| #04   | Ograniczanie szybkości logowania            | PASS                      |
| #05   | API Input Validation                   | PASS                      |
| #06   | Session Revocation                     | PASS                      |
| #07   | Client Token Rotation                  | PASS                      |
| #08   | IP Address Handling / Offline Networks | PASS                      |
| #09   | Job Recovery / Checkpointing           | PASS                      |
| #10   | APT Robustness                         | PASS                      |
| #11   | Arch Reboot Detection                  | PASS                      |
| #12   | Unit Tests / API Result Validation     | PASS                      |
| #13   | Simulation Tests                       | PASS                      |
| #14   | Continuous Integration                 | PASS                      |
| #15   | Application / Audit Logging            | PASS                      |
| #16   | Versioning / Releases                  | REVIEWED — OPEN BY DESIGN |
| Audyt | Obszar                                   | Status                    |
| ----- | ---------------------------------------- | ------------------------- |
| #01   | Klucze obce SQLite                       | PASS                      |
| #02   | Konfiguracja runtime SQLite              | PASS                      |
| #03   | Limit czasu aktualizacji / obsługa procesów | PASS                   |
| #04   | Ograniczanie szybkości logowania         | PASS                      |
| #05   | Walidacja danych wejściowych API         | PASS                      |
| #06   | Unieważnianie sesji                      | PASS                      |
| #07   | Rotacja tokenów klientów                 | PASS                      |
| #08   | Obsługa adresów IP / sieci offline       | PASS                      |
| #09   | Odzyskiwanie zadań / punkty kontrolne    | PASS                      |
| #10   | Odporność APT                            | PASS                      |
| #11   | Wykrywanie ponownego uruchomienia Arch   | PASS                      |
| #12   | Testy jednostkowe / walidacja wyników API | PASS                     |
| #13   | Testy symulacyjne                        | PASS                      |
| #14   | Ciągła integracja                        | PASS                      |
| #15   | Logowanie aplikacji / audytu             | PASS                      |
| #16   | Wersjonowanie / wydania                  | Sprawdź [Releases](https://github.com/NovaForgeCtrl/LUMS/releases) i [tagi](https://github.com/NovaForgeCtrl/LUMS/tags) |

The remaining numbered technical audit area is:

* #17 Kontrola Dostępu Oparta na Rolach

The documentation review is tracked separately as:

* #18 Documentation Review — IN PROGRESS

# Audyt Bezpieczeństwa #17
# Audyt bezpieczeństwa #17

## Kontrola Dostępu Oparta na Rolach

LUMS łączy szablony ról z indywidualnie przypisanymi uprawnieniami. Obsługiwane szablony to `administrator`, `operator` i `przeglądający`; wybranie szablonu wybiera jego uprawnienia domyślne, które administrator może dostosować do każdego konta.

Rola pozostaje metadanymi konta. Chronione trasy autoryzują się na podstawie zestawu uprawnień przechowywanych na serwerze, a nie etykiety roli. Interfejs ukrywa niedostępne funkcje dla użyteczności, podczas gdy serwer pozostaje granicą bezpieczeństwa.

---

## RBAC Permission Model

| Permission        | Access granted |
| ----------------- | -------------- |
| `clients.view`    | View clients and system information |
| `software.view`   | View installed software |
| `updates.view`    | View available updates, jobs, and history |
| `packages.search` | Search package repositories |
| `jobs.manage`     | Create package operations and update jobs |
| `clients.manage`  | Register/remove clients and rotate client tokens |
| `users.manage`    | Create users and manage roles and permissions |

The default role templates are:

| Template        | Default permissions |
| --------------- | ------------------- |
| `administrator` | All permissions |
| `operator`      | Client/software/update visibility, package search, and job management |
| `przeglądanie`        | Client visibility and installed-software visibility |

Client-related permissions require `clients.view`. `jobs.manage` also requires
`updates.view`. The UI loads permissions for the authenticated account and
omits controls the user cannot use; server-side checks independently enforce
the same grants.

---

## Authorization Enforcement

Protected operations use server-side authentication and permission checks.

The authorization model follows the principle:

`Authenticate → Load User Permissions → Authorize Operation → Execute`

Authentication alone is not sufficient to access privileged operations.

State-changing operations additionally require CSRF protection where applicable.

Examples of protected administrative operations include:

* update-job creation
* package installation
* package removal
* package updates
* system updates
* package-management operations
* client creation
* client disabling
* client-token rotation
* user creation
* user-management functions

Protected endpoints explicitly define the permission required for the
corresponding operation.

A missing permission is rejected by the server even if the user manually
constructs the corresponding HTTP request.

This prevents bypassing the RBAC model by directly calling an API endpoint that is hidden in the web interface.

---

## Viewer Restrictions

The Viewer template is intentionally restricted by its default permission set.

For accounts without the corresponding grants, the client interface does not expose:

* Updates
* Update Jobs
* Update History
* Package Management
* System Maintenance

The server additionally prevents accounts without the corresponding grants
from performing protected operations.

The JavaScript interface does not load update-management data without
`updates.view`.

This reduces unnecessary exposure of operational information while maintaining server-side authorization as the actual security control.

Installed software remains available to Viewer accounts as a read-only information function.

---

## Administrative User Management

User management requires the `users.manage` permission.

Users with that permission can create accounts without permissions and then
assign individual grants or apply a role template in the permission editor.
Role templates have descriptions explaining their default grants.

Authorized user managers can save an internal note per account. Notes are
limited to 2,000 characters, are not included in audit-log details, and are
not visible to the account owner.

User creation includes:

* username validation
* role validation
* password validation
* Argon2 password hashing
* duplicate-user detection
* audit logging
* CSRF protection
* server-side authorization

User-management endpoints are not accessible without `users.manage`.

The server rejects unknown permissions and invalid dependency combinations.
At least one active account must retain `users.manage`; changes that would
remove the last user manager are rejected.

Passwords are never stored in plaintext.

---

## RBAC Database Migration

Role-template information remains in the user database record. Individual
grants are stored in the `user_permissions` table with a foreign key to the
user account. Migration `003-user-permissions` creates that table and seeds
existing accounts from their current role template, preserving their access
during the transition. Migration `004-user-admin-notes` adds the private
`users.admin_note` field; existing accounts receive an empty note. Migration
`005-backup-permission` grants `backups.manage` to existing Administrator
accounts.

Database backup creation requires `backups.manage`; the Administrator
template includes this permission by default. The server writes SQLite online
backups only to the server-configured `LUMS_BACKUP_DIR`; it does not accept
filesystem paths from the browser. Backup files are created with owner-only
permissions and are integrity-checked before publication.

---

## Testowanie bezpieczeństwa RBAC

Zachowanie RBAC jest objęte zautomatyzowanymi testami.

Testy obejmują:

* autoryzacja administratora
* autoryzacja operatora
* ograniczenia dla przeglądającego
* chroniony dostęp do API
* nieautoryzowane operacje
* ograniczenia zarządzania klientem
* ograniczenia zadań aktualizacji
* ograniczenia zarządzania użytkownikami
* widoczność strony klienta
* zachowanie interfejsu specyficzne dla uprawnień

Testy RBAC obejmują domyślne szablony ról, niestandardowe uprawnienia, zależności uprawnień
i autoryzację po stronie serwera. Weryfikacja produkcyjna powinna
obejmować konta z dostosowanymi uprawnieniami, a także domyślne szablony
Administrator, Operator i Przeglądający.

---

## Wynik bezpieczeństwa RBAC

Implementacja RBAC zapewnia warstwową autoryzację:

1. Uwierzytelnianie ustanawia tożsamość użytkownika.
2. Serwer ładuje uprawnienia użytkownika.
3. Chronione trasy wymuszają wymagane uprawnienie.
4. Ochrona CSRF ma zastosowanie do odpowiednich zmian stanu przeglądarki.
5. Interfejs sieciowy ukrywa niedostępną funkcjonalność.
6. Zautomatyzowane testy weryfikują granice autoryzacji.

Interfejs nie zapewnia sam mechanizmu autoryzacji.

Serwer pozostaje autorytatywną granicą bezpieczeństwa.

**Status: PASS**

# Audyt Bezpieczeństwa #18

## Przegląd dokumentacji

Dokumentacja bezpieczeństwa jest przejrzana w stosunku do aktualnie wdrażanego systemu LUMS.

Celem tego przeglądu jest upewnienie się, że dokumentacja bezpieczeństwa opisuje rzeczywistą implementację, a nie wcześniejszy stan programowania.

Przegląd obejmuje:

* uwierzytelnianie
* autoryzację
* RBAC
* uwierzytelnianie klienta
* obsługę tokenów
* obsługę sesji
* ochronę CSRF
* ograniczanie szybkości
* Konfiguracja SQLite
* wykonywanie aktualizacji
* odzyskiwanie zadań
* zarządzanie pakietami
* utwardzanie kontenera
* ekspozycja sieciowa
* obsługa sekretów
* bezpieczeństwo zależności i kompilacji
* uprawnienia systemu plików
* logowanie aplikacji i audytu
* wersjonowanie i obsługa wydań
* zautomatyzowane testy bezpieczeństwa

Dokumentacja musi odróżniać:

* wdrożone kontrole
* zweryfikowane zachowanie produkcyjne
* planowane ulepszenia
* celowo otwarte decyzje projektowe

Historyczne szczegóły implementacji nie powinny być przedstawiane jako bieżąca konfiguracja produkcyjna.

W szczególności dokumentacja odzwierciedla bieżącą produkcyjną konfigurację SQLite zamiast bieżącej konfiguracji WAL.

Bieżący runtime produkcyjny jest dokumentowany jako:

* `journal_mode = wal`
* `busy_timeout = 5000`
* `synchronous = 2`
* aplikacyjny `PRAGMA foreign_keys = ON`

Bieżące zachowanie Viewer-RBAC jest również dokumentowane zgodnie z wdrożonym interfejsem produkcyjnym.

Użytkownicy Viewer mają dostęp do:

* informacji o kliencie
* zainstalowanego oprogramowania

Użytkownicy Viewer nie mają dostępu do:

* Aktualizacji
* Zadań aktualizacji
* Historii aktualizacji
* Zarządzania pakietami
* Konserwacji systemu

Przegląd dokumentacji również usuwa lub zastępuje przestarzałe odniesienia do wcześniejszych liczników testów, stanów migracji, konfiguracji wdrożeń i zachowania tylko do programowania.

Ten przewodnik należy weryfikować względem odpowiedniej implementacji po każdej zmianie funkcji lub mechanizmów bezpieczeństwa. Historycznych twierdzeń nie należy przedstawiać jako aktualnego stanu bez ich sprawdzenia.

---

# Dodatkowe utwardzanie bezpieczeństwa

Numerowany audyt bezpieczeństwa obejmuje główne kontrole bezpieczeństwa aplikacji.

Dodatkowe utwardzanie zostało wykonane po oryginalnej sekwencji audytu i jest częścią bieżącej linii bazowej bezpieczeństwa.

Te kontrole są dokumentowane tutaj, ponieważ reprezentują ważne właściwości bezpieczeństwa bieżącego wdrożenia.

---

## Container Hardening

The production LUMS container runs with a hardened Docker configuration.

The production container uses:

* non-root application user
* read-only root filesystem
* porzucone możliwości Linux
* `no-new-privileges`
* ograniczone systemy plików tymczasowych
* montaż sekretu tylko do odczytu
* dedykowany tom danych aplikacji
* polityka ponownego uruchomienia
* publikacja portu aplikacji tylko na loopback

Zatem główny system plików aplikacji nie jest zapisywalny podczas normalnej operacji.

Lokalizacje zapisywalne są wyraźnie ograniczone do lokalizacji wymaganych przez aplikację.

Produkcyjny kontener został niezależnie sprawdzony w celu weryfikacji efektywnej konfiguracji runtime.

Utwardzony runtime został również przetestowany poprzez weryfikację, że:

* zapisy systemu plików aplikacji się nie powiodą
* `/tmp` pozostaje dostępny gdzie jest wymagany
* `/var/lib/lums` pozostaje zapisywalny
* plik sekretu pozostaje tylko do odczytu
* aplikacja pozostaje operacyjna

---

## Ekspozycja sieciowa

Port aplikacji LUMS nie jest bezpośrednio eksponowany do sieci LAN.

Port aplikacji Docker jest powiązany z interfejsem loopback:

`127.0.0.1:5050`

Dostęp zewnętrzny jest zapewniony przez Nginx.

Host produkcyjny eksponuje zamierzone usługi sieciowe poprzez zaporę sieciową i odwrotny proxy.

Wdrożenie zostało zweryfikowane w celu zapobieżenia bezpośredniego dostępu zdalnego do wewnętrznego portu aplikacji Docker.

Zapora sieciowa używa modelu domyślnie-odmów dla ruchu przychodzącego i przetransportowanego.

Zamierzone usługi dostępne na zewnątrz to:

* SSH
* HTTP
* HTTPS

Żądania HTTP są przekierowywane do HTTPS przez serwer sieciowy.

Domyślna strona Nginx została usunięta, aby niezwiązana zawartość domyślna nie była eksponowana.

---

## Bezpieczeństwo transportu

Dostęp do sieci web administratora jest zapewniony poprzez HTTPS.

HTTP jest przekierowywany do HTTPS.

Punkt końcowy TLS jest obsługiwany przez Nginx zamiast aplikacji Flask/Gunicorn bezpośrednio.

To utrzymuje bezpieczeństwo transportu i obsługę aplikacji osobno.

Wewnętrzny port aplikacji Gunicorn zatem nie jest zamierzoną publiczną punktem końcowym HTTP.

Bieżące wdrożenie jest zamierzone dla kontrolowanej infrastruktury wewnętrznej.

Przyszłe wdrożenie z bezpośrednią ekspozycją do publicznego internetu wymagałoby dodatkowego przeglądu bezpieczeństwa.

---

## Sekrety i konfiguracja

Produkcyjne sekrety nie są przechowywane w drzewie źródłowym aplikacji.

Klucz sekretu LUMS jest dostarczany poprzez chroniony plik sekretu.

Produkcyjny kontener otrzymuje sekret poprzez:

`/run/secrets/lums_secret`

Plik sekretu jest montowany tylko do odczytu.

Aplikacja odczytuje sekret poprzez skonfigurowany mechanizm pliku sekretu.

Obsługa repozytorium i kontekstu kompilacji Docker została przejrzona, aby zapobiec przypadkowemu dołączeniu:

* plików bazy danych
* plików kopii zapasowych
* plików sekretów
* kluczy prywatnych
* certyfikatów
* dzienników runtime
* lokalnych artefaktów kopii zapasowych

Repozytorium również ignoruje typowe tymczasowe wzory kopii zapasowych używane podczas programowania.

---

## Bezpieczeństwo zależności i kompilacji

Produkcyjny obraz Docker używa przypiętego skrótu obrazu podstawowego Python.

Produkcyjne zależności runtime są wyraźnie przypięte do wersji.

Bieżący zestaw produkcyjnych zależności obejmuje:

* Flask `3.1.3`
* argon2-cffi `25.1.0`
* Gunicorn `23.0.0`

Kontekst kompilacji Docker jest ograniczony poprzez `.dockerignore`.

Powtórzenia kompilacji produkcyjnych porównano podczas audytu.

Odpowiednie metadane zależności i pakietów pozostały spójne między powtarzającymi się kompilacjami, poza oczekiwanymi różnicami kodów bajtowych Pythona generowanymi.

Zapewnia to reprodukowalną linię bazową dla obrazu produkcyjnego, utrzymując kontekst kompilacji na ograniczonym poziomie.

---

## Uprawnienia systemu plików i runtime

Produkcyjna aplikacja działa jako dedykowany użytkownik `lums` zamiast root.

Trwałe dane aplikacji są przechowywane w dedykowanym woluminie danych LUMS.

Główny system plików aplikacji jest tylko do odczytu.

Dostęp do zapisu w runtime jest ograniczony do wyraźnie wymaganych lokalizacji.

Runtime produkcyjny został zweryfikowany pod kątem odrzucenia nieautoryzowanych zapisów w systemie plików aplikacji.

Zmniejsza to wpływ przypadkowej lub złośliwej modyfikacji pliku wewnątrz kontenera aplikacji.

---

# Podsumowanie audytu bezpieczeństwa

Obecna implementacja LUMS przeszła szeroką przegląd bezpieczeństwa obejmujący:

* uwierzytelnianie
* autoryzację
* RBAC
* bezpieczeństwo sesji
* ochronę CSRF
* ograniczanie szybkości logowania
* bezpieczeństwo tokenów klientów
* walidację API
* odporność na wstrzykiwanie SQL
* integralność SQLite
* wykonywanie aktualizacji
* obsługę limitów czasu
* odzyskiwanie zadań
* odporność zarządzania pakietami
* walidację wyników
* symulację
* ciągłą integrację
* logowanie audytowe
* utwardzanie kontenera
* ekspozycję sieciową
* bezpieczeństwo transportu
* obsługę sekretów
* uprawnienia systemu plików
* bezpieczeństwo zależności i kompilacji

Numerowane wyniki audytu to:

| Audyt | Obszar                                      | Status                    |
| ----- | ------------------------------------------- | ------------------------- |
| #01   | Klucze obce SQLite                          | PASS                      |
| #02   | Konfiguracja runtime SQLite                 | PASS                      |
| #03   | Limit czasu aktualizacji / obsługa procesów | PASS                      |
| #04   | Ograniczanie szybkości logowania            | PASS                      |
| #05   | Walidacja danych wejściowych API            | PASS                      |
| #06   | Unieważnianie sesji                         | PASS                      |
| #07   | Rotacja tokenów klientów                    | PASS                      |
| #08   | Obsługa adresów IP / sieci offline          | PASS                      |
| #09   | Odzyskiwanie zadań / punkty kontrolne       | PASS                      |
| #10   | Odporność APT                               | PASS                      |
| #11   | Wykrywanie ponownego uruchomienia Arch      | PASS                      |
| #12   | Testy jednostkowe / walidacja wyników API   | PASS                      |
| #13   | Testy symulacyjne                           | PASS                      |
| #14   | Ciągła integracja                           | PASS                      |
| #15   | Logowanie aplikacji / audytu                | PASS                      |
| #16   | Wersjonowanie / wydania                     | PRZEGLĄDZIANE — OTWARTE Z PROJEKTU |
| #17   | Kontrola dostępu oparta na rolach           | PASS                      |
| #18   | Przegląd dokumentacji                       | W TOKU                    |

Kontrole bezpieczeństwa technicznego przeglądzane w audytach #01–#15 i #17 zostały zaliczone.

Audyt #16 pozostaje celowo otwarty, ponieważ LUMS nie osiągnął jeszcze swojego pierwszego oficjalnego stabilnego wydania.

Audyt #18 pozostaje otwarty do czasu przejrzenia i zsynchronizowania całej dokumentacji projektu z ostatecznym stanem implementacji.

Żaden wynik audytu bezpieczeństwa nie powinien być interpretowany jako gwarancja wolności od podatności.

Bezpieczeństwo to proces bieżący.

Zmiany w aplikacji, Agencie, zależnościach, konfiguracji kontenera, ekspozycji sieciowej, modelu uwierzytelniania lub architekturze wdrażania powinny wyzwolić kolejny przegląd bezpieczeństwa dotkniętych mechanizmów.

---

# Plan Bezpieczeństwa

Obecna podstawa bezpieczeństwa opiera się na zweryfikowanym stanie implementacji i wdrożenia produkcyjnego.

Podstawa obejmuje:

* uwierzytelnianie po stronie serwera
* RBAC po stronie serwera
* haszowanie haseł Argon2
* skróty SHA-256 tokenów klientów
* ochronę CSRF
* ograniczanie szybkości logowania
* parametryzowany SQL
* walidowane dane wejściowe API
* kontrolowane wykonywanie menedżera pakietów
* odzyskiwanie zadań aktualizacji
* rejestrowanie audytu
* utwardzony runtime Docker
* HTTPS przez Nginx
* ekspozycję portu aplikacji tylko na pętlę zwrotną
* ograniczenia zapory sieciowej
* chronione sekrety produkcyjne
* przypięte zależności produkcji
* ograniczone uprawnienia systemu plików
* zautomatyzowane testy bezpieczeństwa

Przyszłe zmiany powinny zachować te właściwości, chyba że celowa zmiana architektoniczna zastąpi je równoważnym lub silniejszym mechanizmem.

* bezpieczeństwo sesji
* ochronę CSRF
* ograniczanie szybkości logowania
* bezpieczeństwo tokenów klientów
* walidację API
* odporność na wstrzykiwanie SQL
* integralność SQLite
* wykonywanie aktualizacji
* obsługę limitów czasu
* odzyskiwanie zadań
* odporność zarządzania pakietami
* walidację wyników
* symulację
* ciągłą integrację
* logowanie audytowe
* utwardzanie kontenera
* ekspozycję sieciową
* bezpieczeństwo transportu
* obsługę sekretów
* uprawnienia systemu plików
* bezpieczeństwo zależności i kompilacji

Numerowane wyniki audytu to:

| Audyt | Obszar                                   | Status                    |
| ----- | ---------------------------------------- | ------------------------- |
| #01   | Klucze obce SQLite                       | PASS                      |
| #02   | Konfiguracja runtime SQLite              | PASS                      |
| #03   | Limit czasu aktualizacji / obsługa procesów | PASS                   |
| #04   | Ograniczanie szybkości logowania         | PASS                      |
| #05   | Walidacja danych wejściowych API         | PASS                      |
| #06   | Unieważnianie sesji                      | PASS                      |
| #07   | Rotacja tokenów klientów                 | PASS                      |
| #08   | Obsługa adresów IP / sieci offline       | PASS                      |
| #09   | Odzyskiwanie zadań / punkty kontrolne    | PASS                      |
| #10   | Odporność APT                            | PASS                      |
| #11   | Wykrywanie ponownego uruchomienia Arch   | PASS                      |
| #12   | Testy jednostkowe / walidacja wyników API | PASS                     |
| #13   | Testy symulacyjne                        | PASS                      |
| #14   | Ciągła integracja                        | PASS                      |
| #15   | Logowanie aplikacji / audytu             | PASS                      |
| #16   | Wersjonowanie / wydania                  | Sprawdź bieżące wydania i tagi |
| #17   | Kontrola dostępu oparta na rolach        | PASS                      |

Mechanizmy bezpieczeństwa technicznego przejrzane w audytach #01–#15 i #17 zostały zaliczone.

Dostępność wydań i tagów może się zmieniać niezależnie od tego przewodnika. Aktualny stan sprawdź w [Releases](https://github.com/NovaForgeCtrl/LUMS/releases) i na liście [tagów](https://github.com/NovaForgeCtrl/LUMS/tags) repozytorium.

Żadnego wyniku audytu bezpieczeństwa nie należy interpretować jako gwarancji, że LUMS jest wolny od podatności.

Bezpieczeństwo jest procesem ciągłym.

Zmiany w aplikacji, Agencie, zależnościach, konfiguracji kontenera, ekspozycji sieciowej, modelu uwierzytelniania lub architekturze wdrożenia powinny wywołać kolejny przegląd bezpieczeństwa dotkniętych mechanizmów.

---

# Podstawa bezpieczeństwa

Ta podstawa opisuje mechanizmy skonfigurowane w kodzie źródłowym i wytycznych wdrożeniowych. Nie dowodzi, że stosuje je konkretna instalacja; zweryfikuj efektywne ustawienia w środowisku docelowym.

Podstawa obejmuje:

* uwierzytelnianie po stronie serwera
* RBAC po stronie serwera
* hashowanie haseł Argon2
* skróty SHA-256 tokenów klientów
* ochronę CSRF
* ograniczanie szybkości logowania
* parametryzowany SQL
* walidowane dane wejściowe API
* kontrolowane wykonywanie menedżera pakietów
* odzyskiwanie zadań aktualizacji
* logowanie audytowe
* utwardzony runtime Docker
* HTTPS przez Nginx
* ekspozycję portu aplikacji tylko na loopback
* ograniczenia firewalla
* chronione sekrety produkcyjne
* przypięte zależności produkcyjne
* ograniczone uprawnienia systemu plików
* automatyczne testy bezpieczeństwa

Przyszłe zmiany powinny zachować te właściwości, chyba że celowa zmiana architektury zastąpi je równoważnym lub silniejszym mechanizmem.

---

# Konserwacja bezpieczeństwa

Mechanizmy bezpieczeństwa powinny być ponownie walidowane, gdy wprowadzane są znaczące zmiany.

Przykłady obejmują:

* zmiany uwierzytelniania
* nowe role użytkowników
* nowe punkty końcowe API
* zmiany w zarządzaniu pakietami
* zmiany w wykonywaniu Agenta
* migracje bazy danych
* aktualizacje zależności
* zmiany w pliku Dockerfile
* zmiany w runtime kontenera
* zmiany w proxy odwrotnym
* zmiany w firewall
* zmiany w zarządzaniu sekretami
* przygotowanie wydania

Testowanie bezpieczeństwa powinno być przeprowadzane przed opublikowaniem oficjalnego wydania.

Dokumentacja bezpieczeństwa powinna być aktualizowana, ilekroć zweryfikowana linia bazowa bezpieczeństwa zmienia się.

---

# Gotowość do wydania

Pierwsze oficjalne wydanie LUMS zostanie utworzone dopiero po:

1. ukończeniu pracy implementacyjnej
2. ukończeniu przeglądu bezpieczeństwa
3. ukończeniu przeglądu dokumentacji
4. pomyślnym przejściu pełnego zautomatyzowanego zestawu testów
5. pomyślnym przejściu CI
6. zdefiniowaniu ostatecznej wersji
7. utworzeniu tagu Git
8. opublikowaniu wydania GitHub

Aż do tego czasu LUMS pozostaje aktywnie rozwijany projekt.

---

# Oświadczenie podsumowujące

LUMS jest zaprojektowany jako kontrolowana platforma do zarządzania aktualizacjami Linuksa z bezpieczeństwem jako kwestią architektoniczną.

Model bezpieczeństwa nie polega na jednym mechanizmie ochronnym.

Zamiast tego, uwierzytelnianie, autoryzacja, walidacja, kontrolowane wykonywanie, trwałość, odzyskiwanie, rejestrowanie, izolacja kontenera, ograniczenia sieciowe i zautomatyzowane testowanie współpracują jako warstwowe kontrole.

Projekt celowo preferuje jawne wymuszanie po stronie serwera zamiast bezpieczeństwa poprzez interfejs.

Obecna podstawa bezpieczeństwa jest dokumentowana zgodnie ze zweryfikowanym stanem implementacji, a nie historycznym zachowaniem w trakcie rozwoju.

Podstawa bezpieczeństwa dokumentuje zweryfikowany stan implementacji, a nie historyczne zachowanie w trakcie rozwoju. Sama w sobie nie dowodzi, że konkretna instalacja stosuje opisane mechanizmy; zweryfikuj efektywne ustawienia w środowisku docelowym.

---

**LUMS — Zarządzanie aktualizacjami Linux bez szumu.**

`segfault // override`