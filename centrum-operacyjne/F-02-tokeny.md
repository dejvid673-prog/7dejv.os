# F-02 — Optymalizacja tokenów
Wersja 1.1 | 2026-12-02 | PLAN, nie wyniki testów. O = obowiązkowe; W = warunkowe.
Zakres: faktyczne zużycie tokenów AI; koszt, czas i jakość jako mierniki kontrolne. Nie budować nowej platformy, jeśli istniejące mechanizmy wystarczą. Zadania powiązane z F-01, ale własne metryki.

| ID | Zadanie | Narzędzia | Właściciel | Wynik / odbiór |
|---|---|---|---|---|
| T00.1 O | Ustalić runtime, dostawców, modele, wersje, limity i sposób raportowania usage | Hermes/Codex logi i konfiguracja, API usage | DEVOPS | lista mierzalnych metryk; brakujące pola jawnie null |
| T00.2 O | Zinwentaryzować istniejące skrypty i optymalizacje, MCP, cache, prompty, skille | GitHub, rg, manifest F-01 | DEVELOPER | co już istnieje i czego nie duplikować |
| T00.3 O | Rozłożyć kontekst na system, skill metadata/body, schema tools, historia, retrieval, tool results, output | runtime context breakdown, tokenizer zgodny z modelem | DEVELOPER | rozkład rzeczywisty lub oznaczony szacunek |
| T01.1 O | Research natywnych funkcji Hermes i dostawców: kontekst, kompresja, caching, narzędzia, delegowanie | oficjalne docs i kod wersji zainstalowanej | RESEARCH | tabela supported/configured/tested |
| T01.2 O | Porównać istniejące rozwiązania z własnym kodem; sprawdzić licencje | GitHub, docs, testy sandbox | DEVELOPER/AUDITOR | decyzje reuse/adapt/skip, bez wdrażania w ciemno |
| T03.1 O | Wyposażyć DEVELOPER w pomiar i testy, AUDITOR w niezależną ewaluację | katalog skilli, eval-generator/grader | CORE | test kompetencji, wyraźne luki |
| T04.1 O | Ustalić politykę budżetów per zadanie, limity narzędzi, retry, eskalację | YAML/JSON, testy | CORE/DEVELOPER | kontrakt; brak limitu nie oznacza nieskończonego budżetu |
| T05.1 O | Zbudować zestaw zadań: znalezienie pliku, pytanie z badań, porównanie produktów, audyt kodu, wieloetapowe | fixture, gold answers | KNOWLEDGE/AUDITOR | proponowane >=20 zadań, wersjonowane kryteria |
| T05.2 O | Zmierzyć baseline, powtórzyć próby z tym samym modelem i warunkami | API usage, logi, skrypt benchmark | DEVELOPER | mediana/p95, próby cold/warm, liczba powtórzeń, awarie |
| T05.3 O | Ustalić progi jakości i oszczędności po baseline | raport A/B, rubryka | CORE/AUDITOR | zaakceptowane progi; bez arbitralnych deklaracji 70–90% |
| T07.1 O | Skrócić wspólne instrukcje, usunąć redundantne wersje, zostawić bezpieczeństwo i wymagania | diff, token counter, evals | DEVELOPER | A/B, bez regresji zasad |
| T07.2 O | Ładować skille tylko do odpowiednich zadań; rozdzielić indeks od pełnych instrukcji | Hermes/Codex mechanizm discovery, katalog router | DEVELOPER | pozytywne i negatywne testy routingu |
| T07.3 O | Ograniczyć schema narzędzi i rozmiar odpowiedzi MCP, paginować, selekcjonować pola | toolsets/allowlist, JSON schemas, wrapper | DEVELOPER | test prawidłowej funkcji i odmowy poza zakresem |
| T07.4 O | Najpierw wyszukiwać w indeksie F-01, pobierać fragmenty zamiast całych dokumentów | FTS5, rg, bounded get_source | KNOWLEDGE/DEVELOPER | jakość cytowań i tokeny vs pełny kontekst |
| T07.5 O | Trzymać długie artefakty poza kontekstem; handoff przez ID, wynik, dowody, następny krok | GitHub/Drive private, schema handoff | CORE | test wznowienia i niezależnej weryfikacji |
| T07.6 O | Przenosić powtarzalne operacje do kodu: hash, filtrowanie, JSON, parsowanie, obliczenia | Python, SQL, shell, testy | DEVELOPER | wyniki deterministyczne, brak niepotrzebnych wywołań modelu |
| T07.7 W | Włączyć/ocenić prompt cache i cache wyników po uwzględnieniu rewizji, ACL, TTL | natywny cache dostawcy, lokalny cache | DEVELOPER/DEVOPS | cold/warm cost, invalidation; brak przecieku między użytkownikami |
| T07.8 W | Kompresja długiej historii i checkpointy z linkami | natywna kompresja, szablon checkpointu | DEVELOPER | utrzymanie decyzji/ograniczeń, koszt kompresji w bilansie |
| T07.9 W | Routing do mniejszych lub lokalnych modeli na zadania o niskim ryzyku | Ollama/runtime po audycie zasobów, benchmark | DEVOPS/DEVELOPER | porównanie jakości, opóźnień i kosztu; lokalne tokeny również liczyć |
| T07.10 W | Delegowanie izolowanych zadań tylko jeśli ogranicza koszt lub poprawia jakość | Hermes routing/subagent, handoff | CORE | agregacja zużycia parent+children, brak pętli delegowania |
| T07.11 W | Ekstrakcja stron i dokumentów bez nadmiaru treści | Firecrawl/HTTP parser, Docling, cache | DEVELOPER | tokeny i jakość ekstrakcji; przestrzeganie dostępu/licencji |
| T08.1 O | Osobne A/B dla zmian, następnie zintegrowany test | benchmark, evals, logi | AUDITOR | efekty nie sumowane bez pomiaru, wszystkie retry w koszcie |
| T08.2 O | Testy regresji bezpieczeństwa, cytowań, kompletności i poprawności odpowiedzi | zestaw referencyjny, testy injection | AUDITOR | zero krytycznych regresji, progi zgodne z T05.3 |
| T08.3 O | Decyzja keep/revert dla każdej zmiany | ADR, raport metryk | CORE | brak optymalizacji, która pogarsza wynik ponad ustalone progi |
| T09.1 O | Zapisać konfigurację, runbook, rollback i prosty raport okresowy | Git, logi JSONL | DEVOPS/DEVELOPER | powtarzalność benchmarku i możliwość wyłączenia zmian |
| T09.2 W | Automatyczny alert na regresję tokenów tylko gdy jest regularne użycie | istniejący monitoring/cron | DEVOPS | próg po baseline, brak zbędnych kosztów monitorowania |

## Kontrakt pomiaru
run_id, task_id, variant, runtime_version, model/provider, configuration_hash, dataset_version, input_tokens_total, cached_input_tokens (podzbiór gdy tak raportuje provider), output_tokens, reasoning_tokens (osobno jeśli dostępne, nie dublować), cache_write_tokens (wg semantyki providera), calls, tool_calls, retries, child_runs, duration_ms, provider_cost, currency, price_as_of, pass/fail, evidence_ref, error. Brak = null. Szacunki jawnie oznaczone. Nie umieszczać promptów z danymi prywatnymi w publicznym repo.
Reduction = 1 - suma tokenów po zmianie / suma tokenów baseline dla porównywalnego zestawu prób. Mierzyć też tokeny per udane zadanie i koszt per udane zadanie, oraz success rate. Koszt cache według taryfy, nie utożsamiać z liczbą tokenów. Koszty lokalnego sprzętu/energii oddzielnie. Porównywać przy tym samym kryterium jakości, odnotować zmianę modelu. Dane raportować per typ zadania, nie tylko łącznie.
## Bramki
T-G0: telemetry baseline możliwe; T-G1: porównywalny benchmark i progi; T-G2: A/B pojedynczych usprawnień; T-G3: pełny test i niezależny odbiór; T-G4: runbook i utrzymanie. Jeżeli runtime nie ujawnia usage, nie deklarować oszczędności jako zmierzonych.
## Dokumentacja
- https://github.com/NousResearch/hermes-agent/blob/main/agent/context_breakdown.py — upstream mechanizm podziału kontekstu, zgodność z lokalną wersją do sprawdzenia.
- https://github.com/NousResearch/hermes-agent — dokumentacja i kod; w audycie przypiąć używany tag/commit.
- https://www.sqlite.org/fts5.html — pełnotekstowy retrieval.
