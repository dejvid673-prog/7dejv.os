# Następne zadanie — R02.1 + R02.2 / F-02 baseline
Stan READY_FOR_APPROVAL. R01: dwie kopie 21/21 Git zweryfikowane, pełne odtworzenie usługi GitHub niepotwierdzone. HOLD dla destrukcji i zmian konfiguracji.
Kolejka wykonawcza: [10 kroków Jarvisa](jarvis/PLAN-10.md). Ten plik nadal jest jedynym punktem wejścia do aktywnego pakietu; bieżąca aktualizacja dokumentacji nie zmienia decyzji o uruchomieniu R02/T05.
Wejścia: [R01 raport](audits/2026-12-02-R01-backup-restore.md), [R-01](projects/R-01-reset.md), [F-02](centrum-operacyjne/F-02-tokeny.md), [C-02](projects/C-02-tools-mcp.md).
1. R02.1: wykorzystać manifest R00/R01 i istniejące kopie; opracować mapę aktywne / archiwum / odzyskać na żądanie z właścicielami, zależnościami i wyjątkami. Bez kasowania, rename, archiwizacji, przenoszenia lub zmian widoczności. Zidentyfikować źródła prawdy i nieczytane lokalne zmiany.
2. R02.2/T00: odczyt runtime, wersji Hermes/Codex i dostępnej telemetrii; spis skilli/MCP/konfiguracji bez sekretów. Ocenić co rzeczywiście ładowane, a co jest jedynie plikiem.
3. T05: przygotować reprezentatywne zadania i metodę baseline, wykonać pomiary tylko jeśli dostępne i bez dodatkowych niezatwierdzonych kosztów. Oddzielić usage dostawcy, cache i szacunki; brak telemetry = UNKNOWN. Wstrzymać zmiany do pomiaru.
4. Ustalić luki backupu i ich ważność: wiki, branch protection, rulesets prywatne, ustawienia/integracje, Actions, lokalne zmiany. Przed ewentualnym resetem ponownie potwierdzić snapshot i zgodę.
Wyjście: mapa repo i źródeł, raport baseline i dostępności, kolejność optymalizacji, uaktualnione centrum.
Zakaz: nie usuwaj danych, nie dezaktywuj skilli, nie instaluj i nie zmieniaj runtime, nie wykonuj produkcyjnych zapisów. Zmiany tylko w dokumentach centrum. Nie deklaruj mierzalnych oszczędności bez danych. Osobna zgoda na kolejny etap.
