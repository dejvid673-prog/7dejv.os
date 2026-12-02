# Status operacyjny
Aktualizacja: 2026-12-02. Źródło statusu: dowody, nie deklaracje.
| ID | Status | Dowód / ograniczenie |
|---|---|---|
| PLAN | DONE | utworzono strukturę i odczytano pliki; [audyt planu](audits/2026-12-02-plan-review.md); to nie odbiór wdrożeń |
| R-01 | READY_FOR_APPROVAL | plan backupu; nie wykonano kopii |
| F-01 | PLANNED | istnieje szczegółowy plan; brak audytu infrastruktury w tym etapie |
| F-02 | PLANNED | plan pomiaru; brak zweryfikowanej telemetrii |
| C-02 | PLANNED | katalog kandydatów; brak testu runtime |
| A-01 | PLANNED | model ról; brak testu instalacji |
| B-01 | PLANNED | brak audytu danych |
| B-02 | PLANNED | brak testu wdrożenia sklepu |
| B-03 | PLANNED | brak walidacji atlasu |
| B-04 | PLANNED | brak audytu operacji |
| C-01 | HOLD | niski priorytet, brak zgody na rozszerzenie |
Statusy zadań: PLANNED / READY / RUNNING / BLOCKED / REVIEW / DONE / SKIPPED. Każdy DONE ma evidence_ref i kryteria; SKIPPED ma uzasadnienie. Nie wpisywać danych prywatnych.

## Rejestr wykonania zadań (tylko zmiany)
Domyślnie wszystkie zadania w planach są PLANNED, C-01 pozostaje HOLD. Wykonanie aktualizuje jeden wiersz per ID; poprzednie wersje w Git. Nie oznaczaj całego projektu DONE po ukończeniu dokumentacji.
| ID zadania | Stan | Właściciel | Dowód/ref | Wynik / blokada / następny krok |
|---|---|---|---|---|
| PLAN-INIT | DONE | CORE | 94e5d2a378efdf9aad50c82e7bab29866fb00d72 | plan 10 projektów i 126 zadań; statyczna weryfikacja |
| R00.1 | PLANNED | KNOWLEDGE | brak | oczekuje na zatwierdzenie odczytu poza repo |
## Utrzymanie
Przed wznowieniem czytaj ten rejestr oraz NEXT_TASK. W stanie BLOCKED wpisz konkretną przyczynę i niezależny krok. Dowody prywatne pozostają poza tym publicznym repo; odnośnik tylko jeżeli nie ujawnia informacji wrażliwych.
