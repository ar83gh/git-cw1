Przewidywanie rezultatu po zmianie jedocześnie pricing.json oraz README.md - dwa przypadki:

1. Po samej edycji plików (brak git add i git commit)
-------------------------------------------------------
(Jestem na main!)

- HEAD (d2d0bfd, main):
  Bez zmian. Nadal wskazuje na commit d2d0bfd ("Początek") i przechowuje stare
  (zatwierdzone) wersje pricing.json oraz README.md wraz z pozostałymi plikami
  śledzonymi w tym commicie.

- Indeks (Staging Area):
  Bez zmian. Zawiera dokładnie tę samą migawkę co HEAD (d2d0bfd). Sama edycja
  na dysku nie przenosi niczego do indeksu.

- Drzewo robocze (Working Tree):
  Zawiera nowe, zmodyfikowane wersje pricing.json oraz README.md. Pozostałe
  pliki z ls -la (DECYZJE.md, DEKLARACJA_AI.md, RECENZJA.md, .gitignore)
  pozostają bez zmian, a .env i secret.env nadal leżą na dysku jako pliki
  ignorowane.

2. Jak to się zmieni w kolejnych krokach
-------------------------------------------------------
- Po "git add pricing.json README.md":
  * HEAD: nadal d2d0bfd (bez zmian).
  * Indeks: aktualizowany do nowych wersji pricing.json i README.md.
  * Drzewo robocze: takie samo jak indeks dla tych dwóch plików.

- Po "git commit -m \"...\"":
  * HEAD: przesuwa się na nowy commit (potomek d2d0bfd), a wskaźnik gałęzi main idzie razem z nim.
  * Indeks i drzewo robocze: zrównują się z nowym HEAD (czyste drzewo robocze).

==================================================================================
Przewidywany rezultat po proof-part-price, proof-part-docs

Po zmianie pliku HEAD będzie wskazywać na gałąź main (a main nadal stoi na d2d0bfd).
Index będzie bez zmian.
Plik będzie miał zmienioną zawartość.

Po git add
HEAD nadal będzie wskazywać na gałąź main.
Index zaktualizuje się i będzie zawierał dane oczekujące commit.
Pliki będą zmienione.

Po git commit 
HEAD przesunie się na najnowszy commit poprzez main.
Index zgodzi się z nowym HEAD.
Pliki pozostaną nowej wersji, ale przestaną być zmodyfikowane względem HEAD — stan 
jest teraz czysty (z perspektywy git status, nie będzie już oczekujących zmian).


==================================================================================
Przewidywany rezultat przy konflikcie (dwie osoby zmieniły ten sam fragment pliku)

(Start w main)

Po zmianie w pliku HEAD będzie wskazywać na gałąź main.
Index będzie bez zmian.
Plik będzie miał zmienioną zawartość.

Po git add
HEAD nadal będzie wskazywać na gałąź main.
Index zaktualizuje się i będzie zawierał dane konfliktowe (!) oczekujące na poprawienie.
Plik nadal będzie zmieniony albo poprawiony (wykasowane będą znaczniki <, =, >)

Po git commit
HEAD przesunie się na najnowszy commit poprzez main.
Index zgodzi się z nowym HEAD.
Plik pozostanie w nowej wersji będąc już zmodyfikowanym względem HEAD (czysty stan bez oczekiwania 
na zmiany).
