# C-01 — commerce: Allegro, ERLI, OpenLinker
Status HOLD. Nie uruchamiać teraz rozbudowy panelu. Ocenić potrzeby obu marketplace i sklepu, bez preferowania jednego bez danych.
| ID | Zadanie | Narzędzia / rola | Odbiór |
|---|---|---|---|
| C01 O | Ocenić realne zamówienia, potrzeby i koszt istniejących rozwiązań vs własne | dane prywatne, B-04 / CORE | uzasadnienie biznesowe lub HOLD |
| C02 O | Audyt OpenLinker, wersji, licencji, kodu, testów i wdrożenia | Git, docs, sandbox / DEVELOPER | odróżnić makietę od działającego systemu |
| C03 O | Porównać wymagania Allegro/ERLI/PrestaShop, mapy statusów i API | aktualne oficjalne docs, C-02 / RESEARCH | kontrakty, limity i dostęp |
| C04 O | Minimalne MVP: odczyt zamówień/ofert, kontrola danych, wysyłki i błędów | istniejące API, sandbox / DEVELOPER | kryteria i brak zbędnych funkcji |
| C05 W | Integracja zapisu, sync, retry i idempotencja | API, testy integracyjne / DEVELOPER | poprawne statusy, rollback, brak podwójnych operacji |
| C06 W | Panel i wdrożenie po zatwierdzeniu | OpenLinker lub wybrane rozwiązanie / DEVOPS | E2E, uprawnienia, audyt produkcyjny |
| C07 O | Odbiór, utrzymanie i nadzór marketplace | runbook, monitoring / CORE/AUDITOR | rzeczywista użyteczność i koszt |
