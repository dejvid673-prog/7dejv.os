# Procedury na żądanie
To krótkie procedury koordynatora, nie automatycznie zainstalowane skille ChatGPT. Czytaj właściwy akapit lub plik tylko przy zadaniu. Rozbudować dopiero gdy test wykaże brak.
| Procedura | Kiedy | Kroki i wynik |
|---|---|---|
| CORE | zawsze | AGENTS + NEXT_TASK; zakres, właściciel, budżet, dowód; po pracy status |
| PROJECT | nowy etap | inwentaryzacja, research, audyt, architektura i kryteria, realizacja, test, odbiór |
| AUDIT | przed/po zmianie | źródło i wersja, porównaj wymagania z artefaktami, test negatywny, wynik PASS/HOLD z dowodem |
| RESEARCH | niepewne/aktualne | pytanie, źródła oficjalne/recenzowane, daty i wersje, ocena sprzeczności, decyzja i luki |
| KNOWLEDGE | dane | manifest, uprawnienia, hash/rewizja, ekstrakcja, klasyfikacja, provenance, walidacja, indeks |
| [TOKEN](CONTEXT-AND-USAGE.md) | praca AI | baseline, ograniczenie kontekstu/narzędzi, A/B, koszt i jakość, revert regresji |
| TOOLS | wybór/delegowanie | istniejące narzędzie -> CLI/API -> MCP gdy potrzebny; dostęp, minimalne uprawnienia, test |
## Kontrakt handoff
task_id, owner, scope, inputs (identyfikatory i rewizje), output_ref, changes, tests/evidence, status, risks, next_task, budget/usage jeśli dostępne. Nie przekazuj całej historii. Przy braku dostępu zgłoś BLOCKED i niezależne zadania.
## Odbiór
Każdy wynik musi mieć kryterium, dowód i ograniczenie. Samoaudyt oznaczyć jako samoocenę. Po każdym dużym etapie decyzja użytkownika o następnym; bez mikroakceptacji.
