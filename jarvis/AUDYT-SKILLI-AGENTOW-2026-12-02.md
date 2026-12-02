# Audyt skilli i agentów: 1–2 grudnia 2026

**Werdykt:** domknąć wybraną partię Drive oraz odbiór poprawek skilli, nie budować nowego agenta do produkcji agentów lub skilli. Audyt odczytowy i punktowy przegląd bieżących środowisk; bez zmian profili, importu, aktualizacji, merge lub wdrożenia. Repo publiczne, w tym zapisie są wyłącznie dowody publiczne i wnioski do planu. Szczegóły środowisk i danych pozostają poza repo.

## Co już trwa, co domknąć

| Obszar | Potwierdzony stan / ograniczenie | Najmniejsze następne domknięcie |
|---|---|---|
| R01 – backup Git | [Raport](../audits/2026-12-02-R01-backup-restore.md) dokumentuje 21/21 odtworzeń lokalnych z każdej kopii. Nie jest to pełne odtworzenie GitHuba. | Nie ponawiać całego backupu bez zmiany zakresu; przed ewentualną destrukcją rozliczyć braki i odświeżyć snapshot. |
| Drive STAW EXPERT | Istnieją inwentarz i mapa odczytu. Nie stanowią pełnej kopii ani dowodu opracowania wszystkich materiałów. | Jedna partia: źródła, plik kanoniczny, rozdzielenie kopii od odmiennych wersji, jeden zweryfikowany materiał do dalszego użycia. Bez drugiego pełnego skanu. |
| Skille | [PR #18](https://github.com/dejvid673-prog/7dejv-agent-os/pull/18) scala propozycje #16 i #17 na odrębnej gałęzi. Jest otwartym draftem, nie częścią main. Zdalna kontrola `validate` na sprawdzonym commicie zakończyła się sukcesem; deklarowane testy lokalne i odbiór zachowania to osobne dowody. | Ocenić #18 jako jednego kandydata, zamiast osobno scalać wszystkie trzy PR-y. Zweryfikować discovery w docelowym środowisku i zrobić porównanie starej/nowej wersji dla trzech tych samych zadań, bez nowego importu do produkcji. |
| Hermes / Legion | [PR #19](https://github.com/dejvid673-prog/7dejv-agent-os/pull/19) jest otwartym draftem opartym na gałęzi #18. W opisie import testowy, ale HOLD zachowania (7/16 ścisłych kryteriów w opisanej próbie). Nie utożsamiać tego z gotowością aktualnych lokalnych profili. | Zamiast aktywować całość, wybrać jeden scenariusz potrzebny w praktyce i najpierw potwierdzić efektywny profil i narzędzia. |
| Forge / pozyskiwanie skilli | Nie jest konieczny jako stały wykonawca. Repo ma narzędzia i procedury do użycia na żądanie, a [rejestr upstream](https://github.com/dejvid673-prog/7dejv-agent-os/blob/62916b6d4385e1b131cb5b5ebc33f07963095c08/candidates/upstream/registry.json) zawiera 34 kandydatów z 9 źródeł; kandydat nie jest instalacją. | Nie rozwijać teraz Forge ani nie pobierać paczek w ciemno. Dopiero konkretna luka uzasadnia własny mały skill lub przegląd określonej wersji znanego źródła. |

## Agenci: co utrzymać w kolejce

- **Stały punkt koordynacji:** Jarvis. Nie utrzymywać równoległego koordynatora do tych samych zadań.
- **Pilotaż zadaniowy:** KNOWLEDGE do jednej partii Drive. FISH, PRODUCTS oraz CHEMISTRY/RESEARCH tylko do konkretnej weryfikacji. Codex dopiero od uzgodnionego wdrożenia; AUDITOR na żądanie do niezależnego odbioru.
- **Rezerwa:** agent inwentaryzacji skilli i organizator skilli mogą działać jako krótkie procedury, nie jako stale działające profile. Audytorzy repo, dokumentacji, jakości, bezpieczeństwa i regresji nie wymagają osobnych stale działających agentów. Projektowy completion-owner można zastąpić kolejką i kryterium odbioru.
- **Osobne bramki:** Allegro dopiero pojedynczym przypadkiem odczytu/eksportu; ERLI nie uruchamiać przez ogólny skill; dwie definicje związane ze starym sklepem na półkę, nie usuwać.
- [Rejestr definicji](https://github.com/dejvid673-prog/7dejv-agent-os/blob/62916b6d4385e1b131cb5b5ebc33f07963095c08/registry/agents.json): 10 kanonicznych definicji na main. Treść 8 identyczna z wersją przed oknem audytu, 1 zmieniona, 1 nowa. To inny zbiór niż 13 ról z mapy kompetencji i 10 lokalnych receptur Legionu. Definicji nie liczyć jako uruchomionych.

## Skille: wszystkie 33 sprawdzone w dwóch wersjach

Odczytano i porównano 33 pliki `SKILL.md` z [main](https://github.com/dejvid673-prog/7dejv-agent-os/tree/62916b6d4385e1b131cb5b5ebc33f07963095c08/skills) i ich 33 odpowiedniki z [PR #18](https://github.com/dejvid673-prog/7dejv-agent-os/tree/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills). Nazwy i ścieżki są obecne w obu wersjach. Zbadano rejestr, identyczność zawartości w repo i metadane `description`. Nie uruchamiano zawartości skilli. Na main 28/33 treści ma identyczny blob jak przed 1 grudnia, mimo zmian układu katalogów. W PR #18 zmieniono 33/33; każdy opis jest krótszy. Suma opisów: **6496 → 3032 znaki (−53,3%)**. To pomiar tekstu, **nie tokenów**, wydatków ani jakości routingu. Długość całej treści po odjęciu frontmatter zmieniła się znacznie mniej (45 750 → 44 635 znaków). Test A/B ma porównać jakość oraz łączne użycie z retry i delegacjami, jeśli telemetria istnieje.

| Skill | Opis main → PR #18 (znaki) | Proponowany sposób użycia |
|---|---:|---|
| [7dejv-agent-contract-builder](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/01-orchestration/7dejv-agent-contract-builder/SKILL.md) | 228 → 94 | Rezerwa, nie jako stały agent |
| [7dejv-agent-overlap-detector](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/01-orchestration/7dejv-agent-overlap-detector/SKILL.md) | 210 → 91 | Rezerwa, nie jako stały agent |
| [7dejv-catalog-router](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/01-orchestration/7dejv-catalog-router/SKILL.md) | 154 → 144 | Pilotaż: tylko właściwe zadanie |
| [7dejv-stage-registry-builder](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/01-orchestration/7dejv-stage-registry-builder/SKILL.md) | 195 → 92 | Na żądanie |
| [repository-inventory-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/01-orchestration/repository-inventory-skill/SKILL.md) | 181 → 104 | Pilotaż: tylko właściwe zadanie |
| [skills-normalization-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/01-orchestration/skills-normalization-skill/SKILL.md) | 199 → 88 | Pilotaż: tylko właściwe zadanie |
| [7dejv-eval-generator](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-eval-generator/SKILL.md) | 178 → 103 | Na żądanie |
| [7dejv-eval-grader](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-eval-grader/SKILL.md) | 174 → 99 | Na żądanie |
| [7dejv-readiness-status-calculator](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-readiness-status-calculator/SKILL.md) | 163 → 86 | Pilotaż: tylko właściwe zadanie |
| [7dejv-repo-index-generator](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-repo-index-generator/SKILL.md) | 207 → 72 | Na żądanie |
| [7dejv-repository-quality-audit-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-repository-quality-audit-skill/SKILL.md) | 211 → 80 | Na żądanie |
| [7dejv-skill-contract-builder](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-skill-contract-builder/SKILL.md) | 224 → 102 | Na żądanie |
| [7dejv-skill-factory](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-skill-factory/SKILL.md) | 228 → 92 | Rezerwa, nie jako stały agent |
| [7dejv-skill-linter](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/02-quality-evaluation/7dejv-skill-linter/SKILL.md) | 146 → 91 | Na żądanie |
| [7dejv-external-dependency-auditor](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/03-security-compliance/7dejv-external-dependency-auditor/SKILL.md) | 188 → 82 | Na żądanie |
| [7dejv-prompt-injection-defense](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/03-security-compliance/7dejv-prompt-injection-defense/SKILL.md) | 179 → 98 | Na żądanie |
| [7dejv-secret-scanner](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/03-security-compliance/7dejv-secret-scanner/SKILL.md) | 182 → 69 | Na żądanie |
| [7dejv-json-schema-hardener](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/04-knowledge-data/7dejv-json-schema-hardener/SKILL.md) | 226 → 84 | Na żądanie |
| [7dejv-product-data-contract-validator](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/04-knowledge-data/7dejv-product-data-contract-validator/SKILL.md) | 186 → 82 | Pilotaż: tylko właściwe zadanie |
| [airtable-cli](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/04-knowledge-data/airtable-cli/SKILL.md) | 242 → 113 | Wstrzymane do realnego zadania |
| [airtable-filters](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/04-knowledge-data/airtable-filters/SKILL.md) | 333 → 90 | Wstrzymane do realnego zadania |
| [airtable-overview](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/04-knowledge-data/airtable-overview/SKILL.md) | 179 → 90 | Wstrzymane do realnego zadania |
| [7dejv-composition-evidence-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/05-science-rd/7dejv-composition-evidence-skill/SKILL.md) | 195 → 101 | Na żądanie |
| [7dejv-dosage-test-planning-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/05-science-rd/7dejv-dosage-test-planning-skill/SKILL.md) | 183 → 88 | Na żądanie |
| [7dejv-formulation-brief-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/05-science-rd/7dejv-formulation-brief-skill/SKILL.md) | 178 → 82 | Na żądanie |
| [7dejv-label-a6-mono-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/06-product-design/7dejv-label-a6-mono-skill/SKILL.md) | 187 → 85 | Na żądanie |
| [7dejv-label-front-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/06-product-design/7dejv-label-front-skill/SKILL.md) | 148 → 87 | Na żądanie |
| [7dejv-product-naming-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/06-product-design/7dejv-product-naming-skill/SKILL.md) | 158 → 77 | Na żądanie |
| [7dejv-product-pipeline-router](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/06-product-design/7dejv-product-pipeline-router/SKILL.md) | 258 → 96 | Pilotaż: tylko właściwe zadanie |
| [7dejv-product-release-audit-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/06-product-design/7dejv-product-release-audit-skill/SKILL.md) | 163 → 100 | Na żądanie |
| [7dejv-market-research-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/07-sales-marketing/7dejv-market-research-skill/SKILL.md) | 252 → 96 | Na żądanie |
| [7dejv-offer-analysis-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/07-sales-marketing/7dejv-offer-analysis-skill/SKILL.md) | 153 → 87 | Na żądanie |
| [7dejv-product-copy-skill](https://github.com/dejvid673-prog/7dejv-agent-os/blob/dda022312ac82996fbc51e2a0ea8612cf34ce19a/skills/07-sales-marketing/7dejv-product-copy-skill/SKILL.md) | 208 → 87 | Na żądanie |

**Reguła archiwizacji:** data modyfikacji to filtr, nie decyzja. Świeże przeniesienie katalogu lub wykonanie kopii nie odmładza treści. Starszy element bez zmian i bez aktywnego odwołania jest kandydatem do archiwum po sprawdzeniu zależności; nie kasować go i nie uznawać za wyłączony bez sprawdzenia środowiska. Prywatne miejsce etapowania migracji nie jest drugą biblioteką kanoniczną. Nie zamykać PR-ów ani zmieniać ustawień runtime na podstawie tego audytu.

**Minimum do odbioru #18:** próba 1: znalezienie jednego dokumentu kanonicznego; próba 2: karta treści z dowodem i poprawnym oznaczeniem braków; próba 3: prosty handoff techniczny bez zbędnych narzędzi. W każdej próbie sprawdzić, jaki skill wybrano, jakość wyniku i użycie, jeśli mierzalne. Brak danych oznacza UNKNOWN. Nie włączać #19 jako warunku rozpoczęcia.
