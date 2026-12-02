# A-01 — agenci i skille
Status PLANNED. Cel: zadaniowi specjaliści, nie stały Legion. [Matryca](../agents/OPERATING_MODEL.md).
| ID | Zadanie | Narzędzia / rola | Odbiór |
|---|---|---|---|
| A01 O | Spis obecnych profili, instrukcji, skilli i rzeczywistych runtime | katalogi, konfiguracja, test discovery / KNOWLEDGE | canonical vs installed vs tested; wersje |
| A02 O | Zmierzyć narzut opisów i instrukcji przed wycofaniem | T00/T05 / DEVELOPER | baseline lub brak telemetry |
| A03 O | Ustalić zadania, które wykonuje koordynator bez delegacji | matryca ról / CORE | jeden właściciel na zadanie |
| A04 O | Zbudować minimalne procedury, znaleźć/zaadaptować kompetencje tylko pod pilotaż | oficjalne skille, istniejące repo, evals / DEVELOPER | precyzyjne wejście/wyjście, ograniczenia i test |
| A05 W | Wycofać zbędne skille po backupie i pomiarze, zachować manifest | R03.2, konfiguracja runtime / DEVOPS | brak ładowania archiwalnych definicji, rollback |
| A06 O | Test pojedynczych ról na prawdziwych zadaniach testowych; błędy i odmowa | Hermes/Codex jeśli dostęp, fixture / AUDITOR | dowód z wykonania, nie ocena profilu |
| A07 W | Test delegacji i handoff, parent/child usage | Hermes, F-02 / CORE | korzyść ponad pracę jednego agenta |
| A08 O | Plan wygaszania agentów po zamknięciu projektu | rejestr, runbook / CORE | zachowana wiedza, możliwość ponownego uruchomienia; wyłączenie harmonogramów |
Nie tworzyć nowego agenta jeśli wystarcza skill, procedura lub skrypt. ChatGPT zwykły czat czyta wskazane dokumenty na żądanie; nie obiecywać automatycznego discovery.
