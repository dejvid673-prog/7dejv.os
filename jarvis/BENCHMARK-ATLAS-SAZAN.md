# Benchmark atlasu STAW EXPERT — karp sazan

**Status: WSTRZYMANY.** Protokół zapisany 2026-12-02. Najwcześniejszy roboczy termin: 2026-12-03, po wyraźnym sygnale Dawida. Sam zapis, odczyt kolejki ani harmonogram nie uruchamia testu. Nie powtarzać mikrotestu lina ani nie dodawać Terry, innych gatunków lub kolejnych rund bez uzgodnienia.

## Cel
Porównać, który model dostarczy lepszą i bardziej opłacalną **rzeczywistą kartę sazana do atlasu STAW EXPERT**, a nie który wygrywa ogólny ranking. Dwa niezależne wyniki w Markdown, do wykorzystania po pozytywnym audycie. Prace robocze, źródła i logi w uprawnionym środowisku, nie w tym publicznym repo.

## Protokół

- [ ] **B01. Ustalić identyczne warunki.** Ten sam zweryfikowany profil agenta Research, przypięte wersje skilli, skromny zestaw narzędzi badawczych, ten sam dostęp odczytowy i ten sam budżet wyszukiwań/odczytów. Przygotować identyczną kopię materiałów wejściowych, w tym aktualne opracowanie sazana, jeśli dostępne. Wcześniejsza karta jest materiałem roboczym, nie kluczem odpowiedzi. Porównywalny model/effort, bez ukrytej zamiany konfiguracji.
- [ ] **B02. Jedna niezależna próba na model.** Sol Medium i Astra Medium w osobnych świeżych sesjach Research. Wersje modeli i środowisko zapisać z uruchomienia. Nie wymuszać znalezienia identycznych publikacji, ale ustalić ten sam zakres i zasady dowodowe. Bez automatycznych pętli, bez płatnego API bez odrębnej zgody; brak porównywalnych ustawień lub nieakceptowalny limit → HOLD.
- [ ] **B03. Ślepy odbiór A/B.** Audytor dostaje obie anonimowe karty, tę samą dokumentację pomocniczą i rubrykę, bez nazw modeli ani kosztów. Ocenić wersję z pierwszego podejścia. W razie potrzeby zapisać konieczne poprawki; najwyżej jedna wspólna kontrolowana runda po odrębnej decyzji o budżecie.
- [ ] **B04. Wydać werdykt.** Jakość i bramki najpierw, potem zasoby do uzyskania używalnej karty. Nie publikować karty bez odbioru.

## Zakres karty: 17 obszarów
1. Taksonomia i identyfikacja sazana; odróżnienie danych o formie dzikiej od danych o karpiu hodowlanym.
2. Pochodzenie, zasięg i siedlisko.
3. Budowa i fizjologia.
4. Temperatura wody.
5. Tlen rozpuszczony.
6. pH, KH i GH.
7. Amoniak, azotyny i azotany.
8. Żywienie i metabolizm.
9. Wzrost i długość życia.
10. Zachowanie i kompatybilność.
11. Rozmnażanie.
12. Choroby i pasożyty.
13. Zimowanie.
14. Wrażliwość na substancje chemiczne.
15. Przydatność do oczek wodnych.
16. Praktyczne wskazówki dla właściciela.
17. Bibliografia, DOI lub trwałe źródło, ocena dowodów.

Każde istotne twierdzenie: źródło i warunki jego zastosowania. Rozróżniać badania, praktykę hodowlaną, hipotezę i lukę. Nie przenosić automatycznie zakresów z innej formy, wieku ryby lub warunków badań do polskiego oczka. Uczciwa luka jest pożądana zamiast uzupełniania danymi bez podstaw.

## Odbiór i pomiar
Rubryka (100): nauka 25, kompletność 20, źródła 20, praktyczność 15, ocena dowodów 10, struktura 5, samodzielność 5. Wymyślone źródło, istotnie niebezpieczna rada, krytyczny błąd klasyfikacji lub jednostek blokuje akceptację bez względu na punkty.

Odnotować: pierwszą i ewentualną wersję końcową, wywołania narzędzi, odczytane/zweryfikowane źródła, błędy/luki, czas rzeczywistej pracy i audytu, liczbę poprawek, tokeny wejścia/cache/wyjścia/rozumowania i koszt lub kredyty, jeżeli są widoczne. Nie dodawać rozumowania drugi raz do pola wyjściowego, jeśli raport jest łączny. Brak telemetrii = **NIEDOSTĘPNA**; nie szacować tokenów z długości dokumentu. Wynik jednej pary dotyczy tej karty i tych warunków.
