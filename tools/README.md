# Katalog narzędzi — stan planistyczny
Nie jest listą potwierdzonych instalacji. Weryfikację aktualności i wersji wykonać w C-02/M01–M04. Minimalizować dublowanie.
| Narzędzie | Zastosowanie | Stan / test |
|---|---|---|
| GitHub connector | odczyt i zapis planu | potwierdzone w tym repo; administracja repo niepotwierdzona |
| Git, gh | backup/refy i administracja | lokalny dostęp do sprawdzenia, bez tokenów w logu |
| Remote Desktop Commander | autoryzowany shell lokalny | dostęp do sprawdzenia |
| Google Drive connector/API | metadane, dokumenty | sprawdzić zakres, paginację i uprawnienia |
| Python, PowerShell, shell | operacje deterministyczne | wersje i test lokalny |
| ripgrep, SQLite FTS5 | szybkie wyszukiwanie | kandydaci do F-01 próbki |
| Docling/proste parsery, rclone | ekstrakcja i transfer | kandydaci; test na formatach i dry-run |
| Docker, PostgreSQL, n8n | usługi i powtarzalne workflow | stan środowiska do audytu; tylko jeśli potrzebne |
| Hermes, Codex, lokalne modele | wykonanie zadań | wersje, discovery, telemetria i dostęp do audytu |
| Firecrawl / web | publiczne źródła | dobrać do zadania i mierzyć wynik |
| Undermind / bazy naukowe | literatura | sprawdzić źródła, dostęp i DOI |
| Allegro, ERLI, PrestaShop API | odczyt i integracje commerce | oficjalne docs + sandbox; write dopiero po zgodzie |
## Rejestr docelowy
tool_id, runtime, task, owner, version, source, permissions, availability, token_overhead, tested_at, evidence, fallback, review_due. Brak danych unknown; rejestr aktualizować po zmianie wersji lub błędzie. Nie powielać wtyczek. [Projekt C-02](../projects/C-02-tools-mcp.md).
