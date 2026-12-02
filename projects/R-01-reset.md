# R-01 — kontrolowany reset GitHub
Status REVIEW po R01. Cel: uporządkować aktywne źródła bez utraty historii. R00 i R01 zatwierdzone i wykonane w dostępnym zakresie. Git i lokalne odtworzenie PASS, pozostałe luki udokumentowane. Bez mutacji innych repo, instalacji i destrukcji. O = obowiązkowe, W = warunkowe.
| ID | Zadanie | Narzędzia / rola | Kryterium |
|---|---|---|---|
| R00.1 O | Spis repo, gałęzi, tagów, PR, Issues, releases, LFS, workflow, zależności i widoczności | GitHub API, git ls-remote / KNOWLEDGE | pełna paginacja, jawne niedostępne dane |
| R00.2 O | Sprawdzić dostęp GitHub CLI i uprawnienia do operacji administracyjnych | gh auth status z redakcją, Remote Desktop Commander jeśli dostęp / DEVOPS | zdolność potwierdzona bez pokazywania tokenu; brak mutacji |
| R00.3 O | Ustalić prywatny dysk backupu, pojemność i politykę kopii | PowerShell, df, Git / DEVOPS | uzgodnione miejsce, wymagania ochrony |
| R01.1 O | Git mirror/bundle, refy, LFS; oddzielnie metadane PR/Issues, releases/attachments, konfiguracja dostępna do eksportu | git clone --mirror, git bundle, git lfs, gh api / DEVOPS | manifest kompletności, brak sekretów w logach; nie obiecywać backupu sekretów |
| R01.2 O | Weryfikacja sum, git fsck, porównanie refów i próbny restore | Git, SHA-256, izolowane środowisko / AUDITOR | raport odtwarzalności i luk; historia Git nie zastępuje pełnego backupu GitHub |
| R02.1 O | Mapa aktywne/archiwum/kandydat do odzyskania; jedno miejsce per typ | manifest, ADR / CORE | uzasadnienie i właściciel, zależności CI/API/remote |
| R02.2 O | Zapisać baseline skilli/MCP przed wycofaniem | F-02 T00/T05 / DEVELOPER | porównywalny pomiar albo jawny brak |
| R03.1 W | Zmienić widoczność, nazwy, archiwizować po zatwierdzeniu | gh repo edit/archive lub UI / DEVOPS | zweryfikowana operacja, linki i remotes |
| R03.2 W | Wycofać stare instrukcje z aktywnych ścieżek, zachować archiwum | git, konfiguracja runtime / DEVELOPER | test discovery, brak aktywnych duplikatów, rollback |
| R03.3 W | Usuwanie wyłącznie wskazanych repo po restore i zgodzie | GitHub UI/gh jeśli uprawnione / CORE | brak nieodwracalnego działania bez zgody; preferuj archiwizację |
| R04.1 O | Odbiór struktury i spójności źródeł, aktualizacja planu | manifest, test linków / AUDITOR | brak konfliktu aktywnych instrukcji; dowody |
Bramki: zgoda na odczyt poza obecnym zakresem; backup + restore przed destrukcją; osobna lista zatwierdzonych mutacji. Nie wykonywać masowego resetu tylko dla porządku.

Dowody: [audyt R00](../audits/2026-12-02-R00-zero-audit.md), [raport R01](../audits/2026-12-02-R01-backup-restore.md), [runbook R01](R-01-backup-runbook.md). Kolejny pakiet: [NEXT_TASK](../NEXT_TASK.md). Nie uznawać lokalnego restore za dowód gotowości do destrukcji.
