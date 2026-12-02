# Katalog narzędzi — stan planistyczny
Nie jest listą potwierdzonych instalacji. Weryfikację aktualności i wersji wykonać w C-02/M01–M04. Minimalizować dublowanie.
| Narzędzie | Zastosowanie | Stan / test |
|---|---|---|
| GitHub connector | odczyt i zapis planu | odczyt 21 repo i zapis centrum potwierdzone; ochrona main w próbie HTTP 403, administracja repo niepotwierdzona |
| Git, Git LFS, gh | backup/refy i administracja | Git i LFS dostępne lokalnie; odczyt prywatnego repo PASS; gh nie znaleziono w PATH ani sprawdzonych standardowych lokalizacjach, nie instalowano |
| Remote Desktop Commander | autoryzowany shell lokalny | połączenie z lokalnym Windows i odczyt narzędzi/wolnego miejsca potwierdzone 2026-12-02 |
| Google Drive connector/API | metadane, dokumenty | sprawdzić zakres, paginację i uprawnienia |
| Python, PowerShell, shell | operacje deterministyczne | Python i PowerShell dostępne w odczytanej sesji lokalnej; nie jest to pełny audyt środowiska |
| ripgrep, SQLite FTS5 | szybkie wyszukiwanie | kandydaci do F-01 próbki |
| Docling/proste parsery, rclone | ekstrakcja i transfer | kandydaci; test na formatach i dry-run |
| Docker, PostgreSQL, n8n | usługi i powtarzalne workflow | stan środowiska do audytu; tylko jeśli potrzebne |
| Hermes, Codex, lokalne modele | wykonanie zadań | wersje, discovery, telemetria i dostęp do audytu |
| Firecrawl / web | publiczne źródła | dobrać do zadania i mierzyć wynik |
| Undermind / bazy naukowe | literatura | sprawdzić źródła, dostęp i DOI |
| Allegro, ERLI, PrestaShop API | odczyt i integracje commerce | oficjalne docs + sandbox; write dopiero po zgodzie |
## Rejestr docelowy
tool_id, runtime, task, owner, version, source, permissions, availability, token_overhead, tested_at, evidence, fallback, review_due. Brak danych unknown; rejestr aktualizować po zmianie wersji lub błędzie. Nie powielać wtyczek. [Projekt C-02](../projects/C-02-tools-mcp.md).

Dowód zakresu odczytu: [R00 — audyt zerowy](../audits/2026-12-02-R00-zero-audit.md). Szczegóły lokalne i prywatny manifest nie są publikowane.
