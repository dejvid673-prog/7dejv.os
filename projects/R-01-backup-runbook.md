# R01 — kopia bezpieczeństwa i odtworzenie
Status PLAN / do zatwierdzenia. Wersja 1.0, 2026-12-02. Zależność: [R00](../audits/2026-12-02-R00-zero-audit.md). Cel: zachować historię i metadane przed ewentualnym kontrolowanym resetem, bez zmian w zdalnych repo. Nie utożsamiać kopii Git z kompletnym backupem GitHub.
## A. Zatwierdzenie miejsca i uprawnień
- Użyć dwóch fizycznie odrębnych jednostek lokalnych; rozmiary i proponowane miejsca przekazane prywatnie. Obie kopie na jednym PC nie chronią przed kradzieżą, pożarem, awarią całego urządzenia ani ransomware. Po uzgodnieniu dodatkowa kopia offline/poza urządzeniem.
- PRIMARY_BACKUP_ROOT i SECONDARY_BACKUP_ROOT mają być zatwierdzone przez użytkownika, poza publicznym repo, z ograniczonym ACL i sprawdzoną ochroną danych. Nie wstawiać haseł ani kluczy do logów. Osobny niepowtarzalny katalog snapshotu (data/run_id), bez nadpisywania starej kopii. Kontrola wolnego miejsca przed pilotem i po oszacowaniu na podstawie rzeczywistej objętości. Rozmiar z GitHub API nie jest pojemnością backupu.
- Git i LFS są dostępne, gh niepotwierdzone. Zacząć od Git i odczytu; brak gh nie blokuje warstwy Git. Dodatkową autoryzację/API lub instalację gh uzgodnić (w tym dysk instalacji); minimalne uprawnienia, bez ujawniania poświadczeń.
## B. Warstwa Git (R01.1)
1. Odczytać aktualny spis repo, komplet paginacji, default branch, wszystkie refy i SHA, zapisać osobno PR head/merge refs. Ustalić snapshot przed zapisem; powtórzyć odczyt po wykonaniu kopii i porównać zmiany. Jeśli refy zmieniły się podczas backupu, oznaczyć snapshot, uzupełnić lub rozpocząć nowy, nie nadpisywać starego.
2. Pilot na małym, niekrytycznym repo. Lokalny mirror z adresu bez poświadczeń w URL: git clone --mirror <repo-url> <nowy-katalog.git>. Bez push, bez fetch do istniejących repo użytkownika. Logować kod wyjścia, repo, refy, wersję Git, bajty, czas; błędy jawne. Sprawdzić refy PR, których normalny mirror może nie pobrać, i pobrać dostępne refy do własnych przestrzeni backupu, zachowując mapowanie. Nie próbować przywracać zastrzeżonych refs/pull przez push.
3. Git LFS: git -C <mirror.git> lfs fetch --all origin. Zidentyfikować pointery na wszystkich zachowanych refach/historii, weryfikować OID SHA-256 i długość każdego wymaganego obiektu. Nie mylić pointera z plikiem binarnym. Wykonać kontrolę LFS w odtworzeniu; zwykły git fsck nie sprawdza payloadów LFS.
4. Submoduły: zinwentaryzować gitlinki, .gitmodules i przypięte commity także poza main. Zachować wymagane commity upstream i materiały potrzebne do odtworzenia, jeśli licencja i dostęp na to pozwalają. Niedostępne submoduły to luka, nie pomijać. Mirror nadrzędnego repo nie zawiera zawartości submodułu.
5. Oddzielny bundle repozytorium (opcjonalna warstwa przenośna): git -C <mirror.git> bundle create <repo.bundle> --all. Nie uznawać bundle za kopię LFS, GitHub metadata ani submodułów. Utrzymać mirror i immutable snapshot. Nie wykonywać git push --mirror.
6. Po pozytywnym pilocie objąć pozostałe repo partiami z checkpointami i ograniczeniem równoległości; zbadać błędy przed retry. Nie obejmować niecommitowanych lokalnych plików bez osobnego spisu i zakresu. Nie usuwać istniejących klonów.
## C. Metadane i obiekty GitHub (oddzielnie od B)
| Warstwa | Metoda | Walidacja |
|---|---|---|
| PR i Issues | REST API z paginacją lub autoryzowany eksport migracyjny użytkownika bez blokowania repo (osobna decyzja, bez gwarancji restore) | liczba ID, komentarze, review, rozmowy, etykiety, kamienie milowe, relacje i stan; brak -> wyjątek |
| Releases, assets, wiki | odczyt metadanych i pobranie istniejących zasobów z prawami; osobny clone wiki jeśli istnieje | liczba i SHA-256, status dostępności |
| Załączniki | autoryzowany eksport/pobranie, bez publikowania URL zawierających token | manifest plików, suma i jawne luki |
| Actions | pliki YAML w Git, osobno potrzebne zachowane logi/artifacts i historia runs | rozliczyć retencję, niedostępne artefakty; nie uruchamiać workflow przy odtworzeniu |
| Ustawienia i integracje | repo config, rulesets/protection, collaborators/permissions, deploy keys (publiczne/metadane), hooks, environments, branch defaults, nazwy sekretów, zależności | kompletność uprawnień, wrażliwe metadane w chronionym miejscu; wartości sekretów nieeksportowalne z API, odzyskanie wyłącznie z zatwierdzonego magazynu |
| Lokalne źródła | read-only spis lokalnych klonów, statusy dirty/untracked, konfiguracje runtime bez sekretów | osobny plan zabezpieczenia; nie usuwać lokalnych danych na podstawie kopii GitHub |
Eksport migracyjny może zawierać wybrane metadane i załączniki, ale nie gwarantuje kompletności ani możliwości odtworzenia na GitHub.com. Nie uruchamiać migracji lub lock bez zgody. Zachować format JSON i dokumentację odtwarzania; nie odtwarzać prywatnych treści publicznie.
## D. Weryfikacja i restore (R01.2)
1. Każdy mirror: git -C <mirror.git> fsck --full; exit code, rozróżnić ostrzeżenia dangling od brakujących/uszkodzonych obiektów. Porównać oczekiwane heads/tags i zachowane inne refy z aktualnym manifestem, nie tylko main. Sprawdzić SHA-256 plików pakietu. Git bundle verify jeśli bundle utworzony, następnie próbne git clone --mirror <backup> <izolowany-katalog> i porównanie refów/obiektów; w każdym repo wykonać odczyt wybranych plików i historii; w pilocie także checkout bez uruchamiania kodu. Nie przywracać na zdalne repo ani nie odpalać Actions.
2. Zweryfikować wszystkie wymagane LFS payloady i submodule pinned commits, odtworzyć reprezentatywną próbkę wraz z zależnościami; rozliczyć wyjątki. Metadane: walidacja JSON, porównanie ID, liczb, powiązań i hash załączników. Sam eksport JSON nie dowodzi importowalności; odtworzenie ustawień i dyskusji opisać lub testować w izolacji wyłącznie po osobnej zgodzie.
3. Skopiować zamknięty snapshot na drugą zatwierdzoną jednostkę, nie synchronizować z kasowaniem. Ponownie porównać hash wszystkich plików i wykonać próbny restore z drugiej kopii. Jeżeli różnice, STOP. Backup po weryfikacji oznaczyć read-only w miarę możliwości; odłączona kopia po uzgodnieniu.
4. Manifest: run_id, data, repo_id, visibility, default ref, ref/SHA przed i po, mirror/bundle, LFS OID/bytes, submodule commit, lista eksportowanych obiektów i ustawień, status, błąd, checksum, wersje narzędzi, restore_result, reviewer, wyjątek. Prywatne dane i logi wyłącznie poza repo centrum.
## E. Bramki bezpieczeństwa
G0: użytkownik potwierdził chronione miejsce i zakres; pilot bez zapisu do GitHub. G1: mirror/metadata i ich luki udokumentowane. G2: weryfikacja wszystkich repo, odtworzenie i druga kopia; wynik niezależny gdy dostępny, w przeciwnym razie jawna samoocena. G3: osobna decyzja R02/R03 dopiero po rozliczeniu luk, pomiarze bazowym skilli/MCP i akceptacji użytkownika. Nie usunąć niczego, jeśli utrata ważnych obiektów jest możliwa. 
## Źródła techniczne
- https://docs.github.com/en/repositories/archiving-a-github-repository/backing-up-a-repository
- https://docs.github.com/en/rest/migrations/users
- https://git-scm.com/docs/git-bundle
- https://git-scm.com/docs/git-fsck
- https://git-scm.com/docs/git-clone
Plan opiera się na dokumentacji i odczycie dostępności, nie na wykonanym backupie. Żadna kopia ani test restore nie zostały uruchomione w R00.
