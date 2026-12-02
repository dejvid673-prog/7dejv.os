# C-01 — commerce: Allegro, ERLI, OpenLinker
Status PLANNED dla ograniczonego pilotażu Allegro. Najpierw odczyt/test i decyzja na podstawie istniejącego OpenLinkera. Bez rozszerzania na produkcyjne zapisy; ERLI i powiązanie ze sklepem osobno.
| ID | Zadanie | Narzędzia / rola | Odbiór |
|---|---|---|---|
| C01 O | Ocenić realne zamówienia, potrzeby i koszt istniejących rozwiązań vs własne | dane prywatne, B-04 / CORE | uzasadnienie biznesowe lub HOLD |
| C02 O | Audyt OpenLinker, wersji, licencji, kodu, testów i wdrożenia | Git, docs, sandbox / DEVELOPER | odróżnić makietę od działającego systemu |
| C03 O | Porównać wymagania Allegro; powiązania z ERLI i WordPressem w osobnym zakresie, mapy statusów i API | aktualne oficjalne docs, C-02 / RESEARCH | kontrakty, limity i dostęp |
| C04 O | Minimalny pilot: odczyt jednego zamówienia lub oferty testowej, status/błąd i eksport indeksu | istniejące API, sandbox / DEVELOPER | wynik od odczytu do eksportu, zero produkcyjnych zapisów |
| C05 W | Integracja zapisu, sync, retry i idempotencja | API, testy integracyjne / DEVELOPER | poprawne statusy, rollback, brak podwójnych operacji |
| C06 W | Panel i wdrożenie po zatwierdzeniu | OpenLinker lub wybrane rozwiązanie / DEVOPS | E2E, uprawnienia, audyt produkcyjny |
| C07 O | Odbiór, utrzymanie i nadzór marketplace | runbook, monitoring / CORE/AUDITOR | rzeczywista użyteczność i koszt |
