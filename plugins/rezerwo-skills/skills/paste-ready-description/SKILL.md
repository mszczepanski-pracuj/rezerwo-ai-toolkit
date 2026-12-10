---
name: paste-ready-description
description: Przygotowuje krótki opis zadania do Jiry gotowy do wklejenia albo odświeża istniejący – sprawdza go względem ticketu i zmian na gałęzi, wstawia pełne linki do zadań, nie łamie akapitów i od razu kopiuje tekst do schowka. Kopiuje też do schowka każdy gotowy tekst z rozmowy (np. opis PR-a). Użyj, gdy użytkownik pisze „daj opis do schowka”, „skopiuj do schowka”, „przygotuj opis zadania do Jiry”, „czy opis w Jirze jest aktualny”, „czy KA są aktualne”, „skróć opis”. Nie używaj do pisania kodu, code review, rozbijania story na zadania ani do pisania opisu PR-a od zera.
allowed-tools: Read, Grep, Glob, Write
---

# Opis gotowy do wklejenia

Użytkownik wkleja tekst do Jiry sam. Twoje zadanie: krótki, aktualny tekst, który po wklejeniu
działa bez poprawek, i od razu w schowku.

## Wariant A – tekst już jest gotowy

Jeśli użytkownik prosi tylko o skopiowanie tekstu, który jest już w rozmowie (np. opisu PR-a),
nie zmieniaj go. Przejdź od razu do sekcji „Schowek”.

## Wariant B – opis zadania do Jiry

1. Ustal zadanie: ścieżka do pliku, klucz w poleceniu albo w nazwie gałęzi.
2. Przeczytaj ticket i ticket nadrzędny, jeśli jest wskazany. Przeczytaj zmiany: plik z diffem
   (np. `changes.diff`) albo `git diff <baza>...HEAD`. Jeśli zmian nie ma, pomiń krok 3
   i napisz o tym jednym zdaniem.
3. Wypisz rozbieżności:
   - kryterium akceptacji, którego zmiany nie spełniają,
   - zachowanie w kodzie, którego nie opisuje żadne kryterium,
   - sprzeczność między kodem a planem lub ticketem.
   Każdą zamień na pytanie do użytkownika. Nie rozstrzygaj jej po cichu. Nie wymyślaj rozbieżności,
   których nie widać w plikach.
4. Napisz opis w formacie poniżej.
5. Skopiuj go do schowka.

## Format opisu (po polsku)

Sekcje w tej kolejności: `Cel`, `Zakres`, `Kryteria akceptacji`, `Uwagi techniczne`, `Poza zakresem`,
a `Pytania` tylko wtedy, gdy krok 3 coś znalazł.

- Kryteria akceptacji tylko takie, które da się sprawdzić (wejście i oczekiwany wynik).
  Bez kryteriów typu „kod jest czytelny” albo „dane się zapisują”, jeśli nikt tego nie zobaczy.
- Uwagi techniczne: najwyżej 5 punktów, bez kodu i bez szczegółów, które developer i tak zobaczy w repo.
- Każde odwołanie do zadania to pełny, goły adres `<adres-jiry>/browse/KLUCZ`. Nigdy sam klucz
  i nigdy link w Markdownie `[KLUCZ](adres)`: po wklejeniu do Jiry taki link nie działa.
  Adres Jiry weź z polecenia, pamięci albo CLAUDE.md. Jeśli go nie znasz, zapytaj raz.
- Jeden akapit to jedna linia. Nie łam linii w środku zdania: po wklejeniu zostają twarde złamania.
- Cały opis ma najwyżej 2000 znaków.

Gdy użytkownik pisze „skróć”, skróć cały opis, a nie jedną sekcję, i skopiuj go ponownie bez pytania.

## Schowek

1. Zapisz tekst w pliku tymczasowym (UTF-8), poza repozytorium.
2. Skopiuj go poleceniem systemu:
   - Windows (PowerShell): `Get-Content -Raw -Encoding UTF8 <plik> | Set-Clipboard`.
     Nie używaj `clip.exe`, bo psuje polskie znaki.
   - macOS: `pbcopy < <plik>`.
   - Linux: `xclip -selection clipboard < <plik>` albo `wl-copy < <plik>`.
3. Jeśli nie masz dostępu do powłoki albo polecenie się nie powiodło, napisz to jednym zdaniem
   i pokaż cały tekst w jednym bloku kodu, gotowy do ręcznego skopiowania.

## Odpowiedź

Gdy kopiowanie się udało, napisz krótko:
- co skopiowano (tytuł i liczba znaków),
- listę rozbieżności albo zdanie, że ich nie ma.

Pełnego tekstu nie powtarzaj, chyba że użytkownik o to prosi albo kopiowanie się nie udało.
