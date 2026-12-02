# MASTER PLAN — wersja 2.0
Cel: w ciągu tygodnia uporządkować fundament i uzyskać działający pilotaż, nie obiecywać zakończenia całej firmy. Harmonogram orientacyjny zależny od dostępu i bramek. Każdy projekt ma jedno źródło szczegółowego planu, identyfikatory zadań i dowody w STATUS/audits; nie kopiować checklist do wielu miejsc.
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
| C-01 Commerce (Allegro, ERLI, OpenLinker) | P2 | [C-01](projects/C-01-commerce.md) | uzasadnienie biznesowe i decyzja o zakresie |
## Sekwencja pierwszego tygodnia
- Dzień 1: centrum, audyt planu, R-01 odczyt i projekt backupu; nie kasować.
- Dzień 2: F-02 baseline i C-02 inwentaryzacja; F-01 metadane i dostęp.
- Dzień 3: wybór minimalnego stosu, aktualizacja narzędzi i krótki routing; audyt przed wdrożeniem.
- Dzień 4: F-01 próbka i A-01 wyposażenie tylko potrzebnych ról.
- Dzień 5: F-01 indeks/pilotaż, F-02 A/B; walidacja źródeł i bezpieczeństwa.
- Dzień 6: B-01 pierwsza zweryfikowana partia, przekazanie do B-03/B-02.
- Dzień 7: odbiór, test odtworzenia, raport realnych oszczędności jeśli mierzalne, decyzja o kolejnym tygodniu.
Nie trzeba wykonywać wszystkich warunkowych zadań. Priorytet: bezpieczeństwo, dostęp, jakość, działający minimalny proces. Jeśli brak dostępu, robić niezależne kroki, nie omijać bramek.
## Przepływ zależności
R-01 backup przed czyszczeniem. F-01 i F-02 audyty równoległe; F-02 baseline przed wycofywaniem skilli i zmianami konfiguracji. C-02 i A-01 dostarczają tylko kompetencje wymagane do pilotażu, bez cyklicznej zależności od gotowego F-01. F-01 architektura przed implementacją, F-01 pilotaż przed skalowaniem. F-02 integracyjny benchmark po pilotażu. B-01 przed publikacją danych; B-03 częścią wiedzy, B-02 może przygotowywać środowisko niezależnie od zatwierdzenia treści. C-01 odłożony, C-02 wspiera wszystkie kanały. B-04 może rozpocząć od pomiarów niezależnie.
## Bramki
G0 stan i dostęp; G1 wybrana architektura i ryzyka; G2 pilotaż z dowodami; G3 odbiór, koszt i jakość; G4 utrzymanie i odzyskanie. Każda bramka: GO/HOLD/SKIP z powodem i dowodem. Obowiązkowe bezpieczeństwo nie podlega SKIP. Brak niezależnego audytora oznacza samoocenę, nie niezależny PASS. Właściciel biznesowy zatwierdza nieodwracalne działania.
