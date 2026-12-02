# C-02 — narzędzia, MCP i API
Status PLANNED. Zakres: ChatGPT, Codex, Hermes, źródła danych, marketplace i infrastruktura. Nie budować MCP dla każdej czynności.
| ID | Zadanie | Narzędzia / rola | Odbiór |
|---|---|---|---|
| M01 O | Inwentaryzacja w każdym runtime: dostęp, wersja, transport, auth, schema, uprawnienia i koszty kontekstu | list tools, konfiguracje z redakcją, T00 / DEVOPS | macierz installed/configured/tested |
| M02 O | Przypisać zadania do connector/API/CLI/MCP, wykryć dublowanie | katalog, benchmark / CORE | jedna preferowana ścieżka + fallback |
| M03 O | Research aktualnych API GitHub, Drive, Allegro, ERLI i WordPress; wersje, zakresy, limity, zmiany | oficjalne docs, changelog, repo upstream / RESEARCH | datowane źródła, zakres read/write, brak niepotwierdzonych funkcji |
| M04 O | Testy read-only połączeń, błędów auth, paginacji, rate limit i niewłaściwych danych | sandbox/fixtures, logi / DEVELOPER | test per integracja lub BLOCKED |
| M05 W | Zredukować aktywne toolsety, ograniczyć wyjścia, wdrożyć selekcję na żądanie | MCP config, F-02 A/B / DEVELOPER | mniejsze zużycie bez regresji |
| M06 W | Rozbudować istniejące MCP tylko dla zidentyfikowanej luki | SDK, schema, testy / DEVELOPER | limit wyników, allowlist, idempotencja, dry-run, potwierdzenie write |
| M07 W | Automatyzować stabilny proces przez n8n/skrypt | n8n, Python, webhook / DEVOPS | retry, alert, możliwość wyłączenia, test |
| M08 O | Audyt bezpieczeństwa i aktualności, instrukcja utrzymania | dependency scan, testy / AUDITOR | brak sekretów, zakres uprawnień, właściciel i data przeglądu |
Kryterium: rozwiązanie minimalne, nie liczba MCP. Operacje produkcyjne commerce dopiero wg C-01.
