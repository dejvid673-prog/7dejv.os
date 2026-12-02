# R01.1–R01.2 — raport backupu i odtworzenia
Data: 2026-12-02. Zakres zaakceptowany: dwie lokalne kopie i weryfikacja. Snapshot R01-20261202-ee04d476. Stan centrum przed snapshotem ee04d476cb40cbd4482dd3cd15511ecdc928c256. Wrażliwe manifesty, ścieżki, surowe metadane i logi pozostają poza publicznym repo. Nie usuwano danych, nie instalowano programów, nie zmieniano innych repo ani konfiguracji runtime.
## Dowody wykonania
| Kontrola | Wynik |
|---|---|
| Dostęp / NTFS | obie lokalizacje zatwierdzone; dwa różne dyski fizyczne; nowe katalogi ograniczone do bieżącego użytkownika, SYSTEM i administratorów; zweryfikowane ACL |
| Git mirror / refy | 21/21 PASS; 101 heads, 90 innych refów, 0 tagów; 191 refów zgodnych przed/po i w restore |
| Git fsck i restore lokalne | 21/21 z pierwszej kopii, 21/21 z drugiej po naprawie; pilot checkout i README z obu |
| LFS | skan blobów historii i niezależna kontrola git lfs ls-files --all zgodne; 0 wymaganych OID |
| Submoduły | 15/15 przypiętych wersji w historycznych refach; pobranie pinned commit jako shallow snapshot, fsck i SHA; druga kopia 15/15 oraz próbny restore jednego upstream PASS. Nie jest to pełna historia upstream |
| Metadane | 21 repo, 61 PR (29 otwartych), 11 Issues, 15 komentarzy, 61 zapytań o reviews (0 reviews), 0 inline comments, 0 releases; 72 pola liczby komentarzy porównane bez różnic. Zachowano eksport JSON i raport walidacji |
| Integralność | 1124 pliki / 236590776 B, 656 katalogów w każdej kopii; obie zgodne SHA-256 i strukturą po poprawce. Nie obejmuje dodatkowych artefaktów testów restore |
| Evidence | checksums.json: SHA-256 51cd181dd9ac5a311b82577015220d55cf03055a3c3d1912ccbb28b72a2e10d2; końcowy restore-tests/repair-verification.json: SHA-256 dbcba9aeef73b4819da9ebc12fae9a8b54e58d119a4ff4fb95ee4cae7deae874; obie kopie tego raportu zgodne |
## Kontrola błędów i poprawki
Pierwsza próba zabezpieczenia ACL poleceniem Set-Acl nie udała się (moduł nie załadowany); przed pobraniem danych zastosowano icacls i sprawdzono wynik dla nowych katalogów. Pierwsze kopiowanie na drugi dysk odtworzyło wszystkie pliki, ale nie puste katalogi. Odtworzenie 21 mirrorów zwróciło exit 128 (brak struktury refs), mimo zgodnych sum kontrolnych. Zdiagnozowano przyczynę, utworzono wyłącznie 126 brakujących katalogów, bez nadpisywania plików i bez kasowania błędnych prób. Ponownie porównano całe drzewa i sumy, wykonano nowe testy odtworzenia 21/21 PASS; proces naprawczy zakończył się kodem 0. Pierwotny verification.json jest śladem pierwszej nieudanej próby, miarodajny wynik końcowy znajduje się w restore-tests/repair-verification.json. Runbook uzupełniono o kontrolę katalogów.
## Ograniczenia
- Rulesets: 13 publicznych repo odczytano (puste listy), 8 prywatnych zwróciło 403. Branch protection, collaborators, hooks, environments, deploy keys, ustawienia Actions, pełne etykiety i milestones nieobjęte kompletnym eksportem. Endpointy labels/milestones niedostępne w próbach. Zapisano repo metadata oraz dostępne relacje PR/Issues; brak gwarancji odtworzenia tych obiektów na GitHub.com.
- Wiki: 8 wyłączonych, 13 włączonych zwróciło not found/not initialized; nie można potwierdzić istnienia lub braku treści. Brak standardowych URL załączników w wyeksportowanych materiałach nie jest pełnym dowodem braku załączników. Historia runs, artifacts i logi Actions nieobjęte kopią. Wartości sekretów nie pobierane.
- Lokalne niecommitowane zmiany nieobjęte snapshotem. Nie zweryfikowano szyfrowania dysków; kopie na jednym komputerze nie zapewniają ochrony przed ransomware, pożarem lub kradzieżą. Nie zmieniano widoczności repo. Backup nie jest niezmienny na poziomie sprzętowym, nie udostępniono go publicznie.
- Weryfikacja programowa wykonana przez koordynatora (samoocena, brak niezależnego audytora); nie odtwarzano produkcyjnych repo ani nie uruchamiano CI. Przed ewentualną destrukcją odświeżyć stan refów, zabezpieczyć nowe commity centrum i rozliczyć luki.
## Decyzja
R01.1 REVIEW: kopia Git i dostępnych metadanych wykonana, pełne metadane administracyjne niepotwierdzone. R01.2 DONE w zakresie lokalnej integralności/restore, nie pełnego restore usługi. GO do R02.1/R02.2 po zatwierdzeniu pakietu odczytowego; HOLD dla wszelkiej destrukcji. [NEXT_TASK](../NEXT_TASK.md).
