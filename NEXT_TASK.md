# Następne zadanie — R01.1–R01.2
Stan: READY_FOR_APPROVAL dla bezpiecznego backupu po potwierdzeniu chronionego miejsca. HOLD dla resetu. Zgoda R00 obejmowała odczyt i plan, nie wykonanie kopii.
Wejścia: [audyt R00](audits/2026-12-02-R00-zero-audit.md), [plan R-01](projects/R-01-reset.md), [runbook backupu](projects/R-01-backup-runbook.md), prywatny manifest przekazany poza repo.
1. Potwierdzić docelowe miejsca na dwóch fizycznych jednostkach, wolną przestrzeń, ochronę danych i uprawnienia. Jeśli ochronę trudno potwierdzić, nie pobierać prywatnych danych do niechronionego miejsca.
2. Uzgodnić zakres R01.1: pilot na małym repo, następnie pozostałe po kontroli pilota; pełne refy, Git mirror, LFS, submoduły i metadane. Nie instalować gh bez zgody na dysk; Git i LFS wystarczą do rozpoczęcia warstwy Git. Jeśli dostęp administracyjny/eksport metadanych wymaga gh, przygotować osobną decyzję.
3. R01.2: SHA-256, git fsck, porównanie refów i próbne odtworzenie w izolacji; zweryfikować kopie LFS i metadanych. Druga kopia niezależnie sprawdzona.
4. Odświeżyć statusy i podsumować obiekty nieobjęte kopią; nie deklarować pełnego backupu przy brakach. R02.2/T00/T05 pomiar bazowy przed jakimkolwiek wycofywaniem skilli.
Nie wykonywać: delete/rename/archive, force push, zmiana widoczności, dezaktywacja skilli, reset, instalacja bez ustalonego dysku. Nie przenosić prywatnego manifestu ani surowych danych do publicznego repo.
Kryterium odbioru: zatwierdzona lokalizacja, kompletność zakresu wg runbooka, dowody z kopii i odtworzenia, jawne luki, decyzja o następnym etapie. Jeżeli nie da się zabezpieczyć wszystkich istotnych obiektów, HOLD dla destrukcji.
