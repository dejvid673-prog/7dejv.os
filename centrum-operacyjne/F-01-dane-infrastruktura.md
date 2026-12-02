# F-01 — Dane i infrastruktura
Wersja 1.1 | 2026-12-02 | Status: PLAN, zadania nieuruchomione. Plan niesensytywny.
Cel: szybkie odnajdywanie wiarygodnych informacji i ponowne używanie wyników bez utrzymywania rozbudowanej infrastruktury AI.
O = obowiązkowe dla fundamentu; W = warunkowe, tylko po udowodnieniu potrzeby. Każdy identyfikator jest stabilny. Narzędzia to kandydaci do weryfikacji; wskazane role nie są deklaracją uruchomienia agentów.

## 0. Audyt zerowy (bez zapisów w źródłach)
| ID | Zadanie | Narzędzia | Właściciel | Wynik / odbiór |
|---|---|---|---|---|
| D00.1 O | Ustalić zakres źródeł i uprawnienia, klasy poufności | Drive API metadata, GitHub API, lokalny shell | CORE/KNOWLEDGE | lista źródeł, dostęp read-only i niedostępne obszary |
| D00.2 O | Zinwentaryzować repozytoria: gałęzie, PR, drzewa, rozmiar, role | GitHub API, git ls-tree | KNOWLEDGE | manifest ref/SHA, ryzyko konfliktów; żadnego kasowania |
| D00.3 O | Zinwentaryzować Drive: pliki, foldery, MIME, identyfikatory i modyfikacje | Drive files.list z paginacją | KNOWLEDGE | liczności, braki, duplikaty nazw, bez masowego odczytu treści |
| D00.4 O | Sprawdzić dyski i lokalne archiwa, dostępne miejsce | PowerShell/Get-ChildItem, du/df, Python | DEVOPS | wolne miejsce, rozkład rozmiarów i typów; bez sekretów w logu |
| D00.5 O | Audyt środowiska: OS, RAM, CPU/GPU, Docker, usługi, sieć, backup, runtime | narzędzia systemowe, docker ps/version, logi, dostęp zdalny tylko uprawniony | DEVOPS | wersje, dostępność, blokery; bez instalacji |
| D00.6 O | Audyt modeli, MCP, skilli i ich realnego ładowania | rejestry GitHub, Hermes/Codex konfiguracja z redakcją sekretów, próbne wywołania | DEVOPS/DEVELOPER | mapa canonical/installed/tested; test połączenia i ograniczeń |
| D00.7 O | Ocenić zawartość reprezentatywnej próbki: badania, PDF, MD, arkusze, SDS, obrazy | Python, istniejące ekstraktory | KNOWLEDGE/RESEARCH | próbka ze zróżnicowaniem typów, rozmiaru, języka, jakości |
| D00.8 O | Udokumentować stan, dublowanie ról źródeł i ryzyka | manifest CSV/JSONL, raport MD | CORE/AUDITOR | niezależnie sprawdzone liczby i ograniczenia, lista do decyzji |

## 1–2. Research i wybór minimalnego stosu
| ID | Zadanie | Narzędzia | Właściciel | Wynik / odbiór |
|---|---|---|---|---|
| D01.1 O | Porównać Drive API, rclone i dostęp lokalny pod kątem odczytu, limitów, rewizji, uprawnień | oficjalne docs, izolowana próbka | RESEARCH/DEVOPS | macierz wyboru, jeden główny sposób na źródło |
| D01.2 O | Porównać ekstrakcję tekstu i tabel: proste parsery vs Docling | Python, Docling, próbka referencyjna | DEVELOPER/KNOWLEDGE | dokładność, czas, RAM, zachowanie stron i tabel |
| D01.3 O | Porównać ripgrep i SQLite FTS5; sprawdzić polskie formy, DOI/CAS, frazy i filtrowanie | rg, SQLite, testy zapytań | DEVELOPER | decyzja o indeksie z wynikami |
| D01.4 W | Zbadać PostgreSQL/pgvector i hybrydowe wyszukiwanie tylko jeśli FTS nie wystarczy | docs, izolowana baza | DEVELOPER | mierzalny przyrost jakości względem FTS i koszt utrzymania |
| D01.5 O | Sprawdzić licencje, aktywność projektu, bezpieczeństwo zależności, zgodność systemową | GitHub releases, oficjalne docs, skan zależności | RESEARCH/AUDITOR | rejestr wersji i decyzja use/adapt/skip |
| D02.1 O | Wybrać istniejące komponenty i odrzucić duplikaty funkcji | wyniki D00/D01, ADR | CORE | minimalny stos, argumentacja, plan wycofania |

## 3–4. Wyposażenie i architektura przed implementacją
| ID | Zadanie | Narzędzia | Właściciel | Wynik / odbiór |
|---|---|---|---|---|
| D03.1 O | Zmapować wymagane skille z katalogiem 7dejv-agent-os, sprawdzić realne ścieżki ładowania | registry/capabilities.json, router, test runtime | CORE/DEVELOPER | lista istniejące/adaptacja/brak, dowody |
| D03.2 O | Przygotować minimalne instrukcje i testy kompetencji tylko na pilotaż | skill factory/linter, evals | DEVELOPER/AUDITOR | testy pozytywne i negatywne, brak nadmiarowych skilli |
| D04.1 O | Zdefiniować źródła prawdy i właścicieli, strefy raw/processed/verified/published/archive | ADR, schemat repo i katalogów | CORE/KNOWLEDGE | jeden właściciel typu danych, bez powielania aktywnych źródeł |
| D04.2 O | Zaprojektować manifest dokumentów, rewizji, chunków, rekordów i powiązań | JSON Schema, SQLite/CSV | KNOWLEDGE/DEVELOPER | kontrakt + test walidacji |
| D04.3 O | Zaprojektować idempotentny proces: discover -> extract -> validate -> index -> review -> promote | Python, kolejka plikowa/SQLite | DEVELOPER | wznowienie po przerwaniu; brak niekontrolowanego zapisu |
| D04.4 O | Określić ACL, przechowywanie sekretów, backup, retencję i logi | uprawnienia systemowe, narzędzie backupu po audycie | DEVOPS/AUDITOR | model zagrożeń, procedura odtworzenia |
| D04.5 O | Audyt planu i kryteriów; zatwierdzić zakres pilotażu i miejsce instalacji | checklist, ADR | AUDITOR/CORE | bramka GO/HOLD; istotne koszty, instalacje i kasowanie wymagają decyzji |

## 5–7. Pilotaż, nie masowa migracja
| ID | Zadanie | Narzędzia | Właściciel | Wynik / odbiór |
|---|---|---|---|---|
| D05.1 O | Zdefiniować próbkę i zbiór pytań z ręcznie potwierdzonymi źródłami | CSV/JSONL, dokumenty referencyjne | KNOWLEDGE/AUDITOR | proponowane 30–50 plików i 20 pytań; liczby do dostosowania po audycie |
| D06.1 O | Utworzyć manifest i odczytać kopie robocze bez modyfikacji oryginałów | Drive export/download, rclone copy po dry-run, Python | KNOWLEDGE | source_id, rewizja, checksum jeśli dostępny, ścieżka; raport wyjątków |
| D06.2 O | Ekstrahować treść, strony, tabele, nagłówki; OCR tylko gdy potrzebny | proste parsery, Docling warunkowo | DEVELOPER | zweryfikowane odwzorowanie stron/tabel, błędy do kolejki |
| D06.3 O | Wykryć identyczne pliki i potencjalne wersje | SHA-256, DOI/ISBN/metadane, reguły podobieństwa | KNOWLEDGE | grupy duplikatów, zachowane oryginały, nie łączyć automatycznie różnych badań |
| D06.4 O | Klasyfikować i normalizować metadane; przy niepewności kierować do kolejki | reguły, słowniki, lokalny LLM tylko po ocenie | KNOWLEDGE/RESEARCH | etykiety, confidence, źródło i review_status |
| D06.5 O | Budować indeks fragmentów z odsyłaczami do oryginałów | SQLite FTS5, rg, Python | DEVELOPER | top-k + snippet + locator, filtry; ACL przed wynikami |
| D06.6 O | Ocenić wyszukiwanie na pytaniach referencyjnych | evals, ręczna kontrola | AUDITOR | recall@k, precision/citation correctness, odpowiedzi bez dowodu oznaczone |
| D06.7 O | Test wznowienia, idempotencji, błędnych plików, odmowy dostępu i izolacji treści | pytest, fixture, logi | DEVELOPER/AUDITOR | żadnego cichego pominięcia i nieautoryzowanego dostępu |
| D07.1 O | Rejestrować zmiany od ostatniego skanu | Drive changes.list, Git ref/SHA, lokalny mtime+hash | DEVELOPER | checkpoint dopiero po udanym zapisie; zmiany, usunięcia i cofnięcie uprawnień |
| D07.2 W | Dodać harmonogram i monitoring tylko jeśli ręczne uruchamianie jest problemem | cron/Task Scheduler/n8n; alerty | DEVOPS | log uruchomień, retry z limitem, możliwość zatrzymania |
| D07.3 W | Udostępnić bounded search/get_source/metadata przez istniejący MCP tylko gdy CLI nie wystarczy | MCP SDK, schema, allowlist | DEVELOPER | paginacja, limity, read-only, test uprawnień |

## 8–9. Odbiór, wdrożenie i utrzymanie
| ID | Zadanie | Narzędzia | Właściciel | Wynik / odbiór |
|---|---|---|---|---|
| D08.1 O | Zweryfikować integralność manifestu, źródła, wyniki, prawa dostępu | hash, porównanie liczności, evals | AUDITOR | 100% rozliczenia plików: przetworzone albo jawny wyjątek; zero utraty oryginałów |
| D08.2 O | Test odtworzenia indeksu i odzyskania próbki | backup, izolowane środowisko | DEVOPS/AUDITOR | odtworzenie i udokumentowany czas; backup nie jest dowodem restore |
| D08.3 O | Decyzja o skalowaniu według jakości i kosztu z F-02 | raport i ADR | CORE/AUDITOR | GO / poprawić / ograniczyć / STOP |
| D09.1 O | Przetwarzać partiami wg wartości biznesowej, utrzymywać kolejkę błędów | sprawdzony pipeline, manifest | KNOWLEDGE | raport partii, kontrola jakości, żadnego równoległego chaosu |
| D09.2 W | Zaplanować przeniesienie/archiwizację starych danych | dry-run, manifest mapowania, backup | KNOWLEDGE/DEVOPS | osobna zgoda na usuwanie, weryfikacja linków i rollback |
| D09.3 O | Uprościć utrzymanie, spisać runbook i wyłączyć zbędne usługi | README, test ręcznego uruchomienia | DEVOPS/CORE | kolejna osoba potrafi uruchomić i odtworzyć bez Legionu |

## Minimalny kontrakt danych
document: source_system, source_id, source_revision, source_uri, title, mime, size_bytes, modified_at, sha256 (nullable), access_class, processing_status, parser_version, canonical_group, review_status.
fragment: document_id, revision, fragment_id, page/heading/row locator, content_hash, text, access_class.
evidence: claim_id, source_id, source_revision, locator, quotation_or_summary, evidence_type, review_status.
Brak danych = null/unknown, nie zero. Dla Google Workspace identyfikator i rewizja/wersja oraz hash eksportu nie są tożsame z oryginalnym checksumem. Nie zapisywać pełnych treści, ścieżek prywatnych ani manifestów poufnych w publicznym repo.

## Bramki
G0: zakres i uprawnienia; G1: decyzja minimalnego stosu; G2: kontrakt i pilotaż zatwierdzony; G3: integralność + jakość i benchmark F-02; G4: restore, koszt, operacyjny runbook. Progi jakości poza brakiem utraty/wycieku ustalić po audycie na danych referencyjnych. Wykonanie poszczególnych zadań potwierdzać odrębnie.
## Dokumentacja kandydatów (sprawdzona na poziomie funkcji, nie lokalnej instalacji)
- https://developers.google.com/workspace/drive/api/reference/rest/v3/files/list
- https://developers.google.com/workspace/drive/api/guides/manage-changes
- https://docling-project.github.io/docling/usage/supported_formats/
- https://www.sqlite.org/fts5.html
- https://github.com/BurntSushi/ripgrep
- https://rclone.org/
