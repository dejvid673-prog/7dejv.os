# MASTER PLAN — wersja 2.1
Cel: w ciągu tygodnia uporządkować fundament i uzyskać działający pilotaż, nie obiecywać zakończenia całej firmy. Harmonogram orientacyjny zależny od dostępu i bramek. Każdy projekt ma jedno źródło szczegółowego planu, identyfikatory zadań i dowody w STATUS/audits; nie kopiować checklist do wielu miejsc.
Krótka kolejka i odbiory: [10 kroków Jarvisa](jarvis/PLAN-10.md).
| Projekt | Priorytet | Plan | Warunek rozpoczęcia |
|---|---|---|---|
| R-01 Reset i zabezpieczenie | P0 | [R-01](projects/R-01-reset.md) | centrum gotowe; osobna zgoda na operacje poza repo |
| F-01 Dane i infrastruktura | P0 | [F-01](centrum-operacyjne/F-01-dane-infrastruktura.md) | audyt odczytowy i dostęp |
| F-02 Tokeny | P0 | [F-02](centrum-operacyjne/F-02-tokeny.md) | baseline przed zmianami |
| C-02 Narzędzia, MCP i API | P0/P1 | [C-02](projects/C-02-tools-mcp.md) | inwentaryzacja i zadania referencyjne |
| A-01 Agenci i skille | P1 | [A-01](projects/A-01-agents.md) | audyt runtime, potrzeba konkretnego zadania |
| B-01 Wiedza i produkty | P1 | [B-01](projects/B-01-knowledge-products.md) | F-01 pilotaż, źródła zweryfikowane |
| B-03 Atlas ryb | P1 | [B-03](projects/B-03-fish.md) | B-01 kontrakt dowodu |
| B-02 Sklep i publikacja | P1 | [B-02](projects/B-02-web.md) | gotowość odpowiedniej partii danych/produktów |
| B-04 Operacje i rentowność | P1 | [B-04](projects/B-04-operations.md) | dane operacyjne; proporcjonalnie do sprzedaży |
| C-01 Commerce (Allegro, ERLI, OpenLinker) | P1: pilotaż Allegro | [C-01](projects/C-01-commerce.md) | odczyt/testy; produkcja i rozszerzenia poza pilotażem |
## Sekwencja pierwszego tygodnia
- Dzień 1: centrum, audyt planu, R-01 odczyt i projekt backupu; nie kasować.
- Dzień 2: F-02 baseline i C-02 inwentaryzacja; F-01 metadane i dostęp.
- Dzień 3: wybór minimalnego stosu, aktualizacja narzędzi i krótki routing; audyt przed wdrożeniem.
- Dzień 4: F-01 próbka i A-01 wyposażenie tylko potrzebnych ról.
- Dzień 5: F-01 indeks/pilotaż, F-02 A/B; walidacja źródeł i bezpieczeństwa.
- Dzień 6: B-01 pierwsza zweryfikowana partia, przekazanie do B-03/B-02.
- Dzień 7: odbiór, przegląd luk istniejącego testu odtworzenia, raport realnych oszczędności jeśli mierzalne, decyzja o kolejnym tygodniu. Powtórzyć restore tylko dla zmiany lub uzupełnionego zakresu.
Nie trzeba wykonywać wszystkich warunkowych zadań. Priorytet: bezpieczeństwo, dostęp, jakość, działający minimalny proces. Jeśli brak dostępu, robić niezależne kroki, nie omijać bramek.
## Przepływ zależności
R-01 backup przed czyszczeniem. F-01 i F-02 audyty równoległe; F-02 baseline przed wycofywaniem skilli i zmianami konfiguracji. C-02 i A-01 dostarczają tylko kompetencje wymagane do pilotażu, bez cyklicznej zależności od gotowego F-01. F-01 architektura przed implementacją, F-01 pilotaż przed skalowaniem. F-02 integracyjny benchmark po pilotażu. B-01 przed publikacją danych; B-03 częścią wiedzy, B-02 może przygotowywać środowisko niezależnie od zatwierdzenia treści. C-01 wraca w zakresie odczytowego pilotażu Allegro; C-02 wspiera wszystkie kanały. B-04 może rozpocząć od pomiarów niezależnie.
## Bramki
G0 stan i dostęp; G1 wybrana architektura i ryzyka; G2 pilotaż z dowodami; G3 odbiór, koszt i jakość; G4 utrzymanie i odzyskanie. Każda bramka: GO/HOLD/SKIP z powodem i dowodem. Obowiązkowe bezpieczeństwo nie podlega SKIP. Brak niezależnego audytora oznacza samoocenę, nie niezależny PASS. Właściciel biznesowy zatwierdza nieodwracalne działania.

## Reguły wykonawcze po audycie planu
- W tabelach z kilkoma rolami pierwsza jest odpowiedzialna za wynik, pozostałe wspierają lub recenzują. Gdy potrzebny niezależny odbiór, wykonawca nie może go sam deklarować.
- O oznacza wymagane po uruchomieniu projektu, a nie że wszystkie zadania należy wykonać w pierwszym tygodniu. W oznacza warunkowe; pominięcie zapisujemy jako SKIPPED z uzasadnieniem. Bezpieczeństwo i rzetelność nie podlegają pominięciu.
- R00.1 i D00.2: jeden aktualny manifest GitHub, D00.2 wykorzystuje go i uzupełnia tylko braki. D00.6, T00.2, A01, M01: jeden spis runtime/skilli/MCP, różne widoki, jedna wersja dowodu. Nie odczytywać ponownie źródła, chyba że jest zmiana, błąd lub niepełny zakres.
- R01.1–R01.2 mogą iść równolegle z pomiarem T00/T05; żadnego wycofania skilli ani zmiany kontekstu przed zebraniem baseline. R03 wymaga zatwierdzonego zakresu i zweryfikowanego restore.
- D01/D02/D04 wybierają minimalną architekturę, D03 i A04 wyposażają wyłącznie wymagane role. M04 potwierdza dostęp do niezbędnych źródeł. Nie czekać na ukończenie wszystkich agentów ani integracji.
- T05.1/T05.2 benchmark początkowy używa obecnej metody pobierania danych; D05.1 może dostarczyć ten sam zbiór testowy. T07.4 testujemy po D06.5. D08.3 wymaga porównania jakości i kosztu z T08.1/T08.2; nie blokuje wcześniejszego pilotażu.
- B-01 ma pierwszeństwo przed masowym nowym researchem: P01–P04 -> decyzja o lukach -> P05/P06 -> P08. P07 jest obowiązkową bramką dla produktu wymagającego specjalistycznej weryfikacji przed sprzedażą; warunkowość dotyczy typu produktu, nie prawa ani bezpieczeństwa. P08 nie oznacza dopuszczenia produktu do sprzedaży.
- B-03 najpierw jedna karta; B-02 może przygotować szkielet niezależnie, ale publikacja wymaga zatwierdzonych treści i zgodności. B-04 O01–O04 może wesprzeć wybór produktów. C-01 C01 wyznacza granice pilotażu; brak uzasadnienia blokuje rozszerzenia, nie ocenę istniejących zasobów.
- Przed każdym zadaniem potwierdzić wejście, zależności, właściciela, potrzebne narzędzia i uprawnienia. Po zadaniu zapisać tylko zmiany w rejestrze STATUS. Nie kopiować wszystkich 126 zadań do dodatkowych checklist.
