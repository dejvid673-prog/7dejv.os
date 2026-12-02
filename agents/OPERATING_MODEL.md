# Role i minimalne wyposażenie
Nowy model operacyjny (nie definicje runtime). Role są odpowiedzialnościami; kilka może wykonać koordynator, jedna osoba lub agent. Nie uruchamiać wszystkich naraz.
| Rola | Zadania | Minimalne kompetencje do sprawdzenia | Narzędzia i dostęp | Test odbioru | Cykl życia |
|---|---|---|---|---|---|
| CORE | Plan, routing, decyzje | projekt, audit, budżet, handoff | GitHub read/write w zakresie, indeks | poprawny wybór jednego zadania i wznowienie | stały |
| KNOWLEDGE | F-01/B-01 | manifest, klasyfikacja, duplikaty, provenance | Drive read, Python, SQL, rg | poprawna próbka, zero utraty | zadaniowy |
| DEVOPS | R-01/F-01 | backup, restore, shell, Docker, ACL | dostęp lokalny po potwierdzeniu, Git/gh | próbny restore, raport środowiska | zadaniowy |
| DEVELOPER | F-02/C-02/A-01 | kod, testy, telemetry, schema, MCP | Git, Python, Codex/Hermes jeśli dostęp | A/B, test regresji | zadaniowy |
| RESEARCH | porównania, badania | wyszukiwanie, aktualność, ocena dowodów | oficjalne docs, bazy literatury | odpowiedź z weryfikowalnym źródłem | zadaniowy |
| AUDITOR | bramki, dowody | eval, bezpieczeństwo, testy niezależne | odczyt artefaktów/logów, test fixture | wykrycie celowo zasianego błędu | na żądanie |
| PRODUCTS | B-01 | portfolio, koszty, brief, ryzyko | dane produktowe private, arkusz | karta bez nieudowodnionych deklaracji | zadaniowy |
| CHEMISTRY | B-01/B-03 | chemia wody, SDS/CLP screening, metodologia | źródła, kalkulator | poprawne jednostki i jawne luki, brak pochopnego dawkowania | zadaniowy |
| FISH | B-03 | taksonomia, biologia, bezpieczeństwo | publikacje, katalog | karta z dowodami i warunkami | zadaniowy |
| MARKETPLACE | C-01 | Allegro/ERLI, kurierzy, API i statusy | sandbox/read-only przed write | poprawny odczyt i scenariusze wyjątków | późniejszy nadzór |
| Forge | A-01 | budowa/adaptacja skilli, linter/eval | katalog definicji | skill minimalny z testem | narzędzie na żądanie |
## Aktywacja
Sprawdź: wersja runtime -> dostępna definicja -> właściwa ścieżka discovery -> ograniczone narzędzia -> test pozytywny/negatywny -> dowód. Skille katalogowe traktować jako kandydatów, dopóki test nie potwierdzi działania. Nowy skill tylko gdy powtarzalne zadanie nie daje się wykonać prostszą instrukcją/skryptem. Specjalistyczne kompetencje nie trafiają do globalnego promptu. Po zakończeniu projektu usuń z aktywnych harmonogramów, zachowaj wersję i instrukcję uruchomienia. 
