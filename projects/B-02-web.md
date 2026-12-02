# B-02 — sklep i publikacja
Status PLANNED. Wdrożenie dopiero po audycie istniejącego sklepu i środowiska; treści po bramkach B-01/B-03.
| ID | Zadanie | Narzędzia / rola | Odbiór |
|---|---|---|---|
| W01 O | Audyt wersji PrestaShop, CMS, hostingu, motywu, modułów, kopii | odczyt panelu, Git, logi / DEVOPS | mapa faktycznej instalacji i ryzyk |
| W02 O | Architektura nawigacji, kategorii, treści, produktów i SEO | mapa treści, prototyp / CORE | minimalne potrzeby klienta i zakres MVP |
| W03 O | Środowisko testowe, backup i plan wycofania | Docker/hosting staging / DEVOPS | restore, izolacja od produkcji |
| W04 O | Przygotować import danych z zatwierdzonych kart | API/import, walidacja / DEVELOPER | próbka, poprawność wariantów, cen, atrybutów |
| W05 O | Wdrożyć podstawowe ścieżki zakupowe, płatności, wysyłkę, regulaminy | PrestaShop moduły, testy sandbox / DEVELOPER | checkout i zamówienie testowe, wymagania prawne do weryfikacji |
| W06 W | Publikować atlas i treści eksperckie przez dobrany CMS | B-03, SEO / CORE | linki, źródła, wydajność i czytelność |
| W07 O | Testy bezpieczeństwa, dostępności, wydajności i mobilne, odbiór | testy, logi / AUDITOR | bramki go-live, brak krytycznych regresji |
| W08 W | Publikacja i obserwacja po zgodzie | backup, deployment / DEVOPS | potwierdzenie środowiska produkcyjnego i rollback |
