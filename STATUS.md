# Status operacyjny
Aktualizacja: 2026-12-02. Źródło statusu: dowody, nie deklaracje.
| ID | Status | Dowód / ograniczenie |
|---|---|---|
| PLAN | DONE | utworzono strukturę i odczytano pliki; [audyt planu](audits/2026-12-02-plan-review.md); to nie odbiór wdrożeń |
| R-01 | REVIEW | 21/21 Git i dwie kopie zweryfikowane; pełne metadane administracyjne i pozostałe bramki przed resetem HOLD |
| F-01 | PLANNED | istnieje szczegółowy plan; brak audytu infrastruktury w tym etapie |
| F-02 | PLANNED | plan pomiaru; brak zweryfikowanej telemetrii |
| C-02 | PLANNED | katalog kandydatów; brak testu runtime |
| A-01 | PLANNED | model ról; brak testu instalacji |
| B-01 | PLANNED | brak audytu danych |
| B-02 | PLANNED | WordPress jest bieżącym kierunkiem; publiczny widok i wdrożenie nieodebrane |
| B-03 | PLANNED | brak walidacji atlasu |
| B-04 | PLANNED | brak audytu operacji |
| C-01 | PLANNED | pilotaż Allegro w odczycie; zapis produkcyjny i rozszerzenie nadal HOLD |
Statusy zadań: PLANNED / READY / RUNNING / BLOCKED / REVIEW / DONE / SKIPPED. Każdy DONE ma evidence_ref i kryteria; SKIPPED ma uzasadnienie. Nie wpisywać danych prywatnych.

## Rejestr wykonania zadań (tylko zmiany)
Domyślnie zadania w planach są PLANNED; C-01 HOLD dotyczy zapisu produkcyjnego i rozszerzeń. Wykonanie aktualizuje jeden wiersz per ID; poprzednie wersje w Git. Nie oznaczaj całego projektu DONE po ukończeniu dokumentacji.
| ID zadania | Stan | Właściciel | Dowód/ref | Wynik / blokada / następny krok |
|---|---|---|---|---|
| PLAN-INIT | DONE | CORE | 94e5d2a378efdf9aad50c82e7bab29866fb00d72 | plan 10 projektów i 126 zadań; statyczna weryfikacja |
| R00.1 | REVIEW | KNOWLEDGE | [audyt zerowy](audits/2026-12-02-R00-zero-audit.md) | 21 repo zinwentaryzowanych; LFS i historyczne submoduły sprawdzone w R01; luki administracyjne nadal jawne |
| R00.2 | BLOCKED | DEVOPS | [audyt zerowy](audits/2026-12-02-R00-zero-audit.md) | lokalny Git i LFS oraz odczyt prywatnego repo potwierdzone; gh niedostępne i ochrona gałęzi HTTP 403; pełna administracja niepotwierdzona |
| R00.3 | DONE | DEVOPS | [plan kopii](projects/R-01-backup-runbook.md) | lokalizacje zatwierdzone; uprawnienia NTFS ograniczone, szyfrowanie niepotwierdzone |
| R01.1 | REVIEW | DEVOPS | [raport R01](audits/2026-12-02-R01-backup-restore.md) | 21/21 mirror, 191 refów, 15/15 przypiętych wersji submodułów, eksport dostępnych metadanych; luki ustawień/wiki/Actions |
| R01.2 | DONE | CORE (samoocena techniczna) | [raport R01](audits/2026-12-02-R01-backup-restore.md) | 21/21 odtworzeń z każdej kopii, 1124 pliki i 656 katalogów zgodne; zakres lokalnego Git, nie pełne odtworzenie usługi GitHub |
| R02.1 | READY | CORE | [następny pakiet](NEXT_TASK.md) | klasyfikacja źródeł i propozycja archiwizacji bez zmian |
| R02.2 | READY | DEVELOPER | [następny pakiet](NEXT_TASK.md) | odczytowy baseline i ocena telemetry przed zmianami skilli/MCP |
| PLAN-JARVIS | DONE | Jarvis | [kolejka i dziennik](jarvis/README.md) | struktura i aktualizacja priorytetów; bez zmian wdrożeniowych |
## Utrzymanie
Przed wznowieniem czytaj ten rejestr oraz NEXT_TASK. W stanie BLOCKED wpisz konkretną przyczynę i niezależny krok. Dowody prywatne pozostają poza tym publicznym repo; odnośnik tylko jeżeli nie ujawnia informacji wrażliwych.
