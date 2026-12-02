# B-02 — sklep i publikacja
Status PLANNED. Kierunek: **WordPress**. Najpierw zweryfikować właściwą witrynę i realny stan hostingu. Ścieżka treści (atlas, artykuły, „Diagnoza oczka”) nie musi czekać na koszyk. Treści po bramkach B-01/B-03; publikacja po odbiorze. Nie zakładać działającego WooCommerce ani innego systemu sklepowego bez sprawdzenia.
| ID | Zadanie | Narzędzia / rola | Odbiór |
|---|---|---|---|
| W01 O | Audyt WordPressa, hostingu, motywu, wtyczek, kopii i ewentualnego silnika sprzedaży | odczyt panelu, Git, logi / DEVOPS | mapa faktycznej instalacji i ryzyk |
| W02 O | Architektura nawigacji, kategorii, treści, produktów i SEO | mapa treści i klikalny prototyp HTML w zwykłym ChatGPT / CORE | minimalne potrzeby klienta i zakres MVP |
| W03 O | Środowisko testowe, backup i plan wycofania | Docker/hosting staging / DEVOPS | restore, izolacja od produkcji |
| W04 O | Przygotować import danych z zatwierdzonych kart | API/import, walidacja / DEVELOPER | próbka, poprawność wariantów, cen, atrybutów |
| W05 O | Wdrożyć podstawowe ścieżki zakupowe, płatności, wysyłkę, regulaminy | zweryfikowane rozszerzenie WordPress, testy sandbox / Codex | checkout i zamówienie testowe, wymagania prawne do weryfikacji |
| W06 W | Publikować atlas, artykuły i poradniki problemowe w WordPressie | B-03, SEO / CORE | linki, źródła, wydajność i czytelność |
| W07 O | Testy bezpieczeństwa, dostępności, wydajności i mobilne, odbiór | testy, logi / AUDITOR | bramki go-live, brak krytycznych regresji |
| W08 W | Publikacja i obserwacja po zgodzie | backup, deployment / DEVOPS | potwierdzenie środowiska produkcyjnego i rollback |
