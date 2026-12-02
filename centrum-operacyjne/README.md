# 7DEJV.OS — Centrum operacyjne

Aktualizacja: 2026-12-02 | Wersja 1.0 | Status: plan inicjalny
To jest aktualny punkt wejścia do koordynacji. Starsze materiały dotyczące makiety pozostają odrębnym projektem; nie wyznaczają bieżącej kolejności prac. Repozytorium jest publiczne: tu wyłącznie niesensytywny plan, bez prywatnej korespondencji, danych klientów, sekretów, receptur, danych finansowych i pełnych rozmów. Szczegóły chronione pozostają w źródłach prywatnych.

## Cel
Uporządkowany, prosty w utrzymaniu system wspierający działalność, a nie rozbudowa AI dla samej rozbudowy. W okresie budowy specjaliści AI pracują zadaniowo; po wykonaniu zadania ich kompetencje pozostają w wersjonowanych skillach i dokumentacji. Docelowo koordynator i nadzór marketplace, pozostali specjaliści uruchamiani w razie potrzeby.

## Aktualna kolejność projektów
| ID | Projekt | Status | Priorytet |
|---|---|---|---|
| F-01 | Dane i infrastruktura (dawne 04+05) | Do audytu zerowego | P0 |
| F-02 | Optymalizacja tokenów (dawne 03) | Do audytu zerowego, równolegle | P0 |
| B-01 | Konsolidacja wiedzy badawczej i katalogu produktów | Oczekuje na pilotaż F-01 | P1 |
| B-02 | Sklep, treści i publikacja wiedzy | Oczekuje na dane i gotowość produktów | P1 |
| A-01 | Agenci i Hermes | Wsparcie projektów, rozbudowa tylko potrzebnych kompetencji | P1 |
| C-01 | Panel Allegro / OpenLinker | Odłożony; wrócić po przeglądzie potrzeb | P2 |
| C-02 | MCP, API i automatyzacje | Według realnych potrzeb projektów | P1/P2 |
| B-03 | Atlas ryb | W ramach bazy wiedzy; później publikacja | P1 |
| B-04 | Operacje, logistyka i rentowność | Według potrzeb biznesowych | P1 |

## Etapy F-01 i F-02
- [ ] 0. Audyt zerowy: źródła danych, repozytoria, gałęzie i PR, infrastruktura, modele, skille, MCP, koszty i dostęp. Wynik: manifest, dowody, blokery. Najpierw odczyt, bez usuwania.
- [ ] 1. Research gotowych rozwiązań i dokumentacji; ocena utrzymania, licencji, kosztu, bezpieczeństwa i dopasowania.
- [ ] 2. Konfrontacja z istniejącymi rozwiązaniami; decyzja wykorzystać / zastąpić / odłożyć.
- [ ] 3. Audyt agentów i skilli; minimalne wyposażenie potrzebne do pilotażu.
- [ ] 4. Architektura danych, źródła prawdy, struktura, standard metadanych i kryteria odbioru; audyt planu.
- [ ] 5. Benchmark tokenów przed zmianami: tokeny wejścia/wyjścia/cache, koszt, czas, jakość na reprezentatywnych zadaniach.
- [ ] 6. Pilotaż: jeden ograniczony zbiór dokumentów; manifest, ekstrakcja, deduplikacja, indeks, wyszukiwanie i zweryfikowane odwołania do źródeł.
- [ ] 7. Optymalizacja: selekcja kontekstu, skille na żądanie, filtrowanie narzędzi, cache, routing, skrypty deterministyczne; porównanie A/B.
- [ ] 8. Niezależny audyt jakości, integralności, bezpieczeństwa, odzyskiwania i oszczędności.
- [ ] 9. Skalowanie dopiero po przejściu bramek i dokumentacja utrzymania.

## Zasady danych i narzędzi
Oryginały zachować, duplikaty identyfikować, archiwizować dopiero po weryfikacji. Jedno kanoniczne źródło dla każdego rodzaju danych; indeks wskazuje źródło, nie konkuruje z nim. Dokumenty rozdzielić na źródłowe, robocze, zweryfikowane i zatwierdzone. Badania katalogować według identyfikatora, tematu, źródła i jakości dowodu; nie utożsamiać SDS ze skutecznością ani hipotez z potwierdzonymi wynikami. Nie publikować niezatwierdzonych deklaracji produktowych.

Kandydaci do weryfikacji, nie deklaracja wdrożenia: GitHub, Drive, Python, Docker, n8n, SQLite FTS5, PostgreSQL, Docling, ripgrep, rclone, lokalne modele i Hermes. Najpierw prosty indeks tekstowy; wektory tylko przy udowodnionej potrzebie. Żadnej instalacji bez uzgodnienia miejsca instalacji i potrzeb.

## Agenci i kompetencje
CORE koordynuje; KNOWLEDGE inwentaryzuje, klasyfikuje, indeksuje i dokumentuje; DEVOPS odpowiada za środowisko, kopie i uprawnienia; DEVELOPER buduje skrypty i optymalizuje kontekst; RESEARCH porównuje rozwiązania i źródła; AUDITOR weryfikuje niezależnie. FISH, CHEMISTRY i PRODUCTS wspierają merytoryczną walidację, ALLEGRO obsługuje marketplace zgodnie z potrzebami. Forge wspiera skille na żądanie. Nie tworzyć nowych stałych agentów bez wykazanej potrzeby.

## Standard realizacji i aktualizacji
Przed zadaniem przeczytaj ten plan, a następnie tylko odpowiednie pliki. Inwentaryzacja -> research -> audyt -> struktura i kryteria -> audyt planu -> wykonanie -> testy -> niezależny odbiór. Każdy etap ma wynik i dowód; audyt bez usunięcia braków nie kończy etapu. Nie powtarzaj zakończonych działań bez przyczyny. Po istotnej decyzji lub wykonaniu zadania aktualizuj ten dokument, zachowując historię Git. Zmiany statusu tylko na podstawie dowodów. Nie deklaruj automatycznej aktualizacji między rozmowami, jeżeli nie działa odpowiedni mechanizm.

## Kryteria zakończenia fundamentu
- Znane lokalizacje i odpowiedzialność za dane, odtwarzalne indeksy i kopie.
- Brak utraty oryginałów; zweryfikowana integralność pilotażu i odtworzenie.
- Wyniki wyszukiwania odsyłają do właściwych źródeł.
- Mierzalna redukcja tokenów na ustalonym benchmarku bez nieakceptowalnej utraty jakości; progi ustalić po pomiarze bazowym.
- Procedury możliwe do uruchomienia bez utrzymywania całego zespołu agentów.

## Następny krok
F-01/0: inwentaryzacja metadanych źródeł i audyt struktury, bez masowego pobierania treści. Równolegle F-02/0: ustalenie dostępnych logów zużycia oraz zadań benchmarkowych. Nie rozbudowywać panelu sprzedażowego ani nowych agentów bez uzasadnienia.

## Rejestr decyzji
- 2026-12-02: połączono dane i infrastrukturę, tokeny stanowią odrębny projekt.
- 2026-12-02: priorytetem jest porządek i użyteczna wiedza; agenci specjalistyczni są przede wszystkim zasobem zadaniowym.
- 2026-12-02: repozytorium 7dejv.os (z kropką) jest centrum koordynacji; starsze materiały zachowane, nie są bieżącym planem.
- 2026-12-02: z uwagi na publiczną widoczność zapisano wyłącznie plan niesensytywny. Pełny audyt danych, infrastruktury i testy nadal do wykonania.
