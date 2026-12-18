# Git

Data: 10.12.2026-15.12.2026

## Co zrobiłem
- Przerobiłem tutorial dla początkujących na platformie learngitbranching.

## Co poznałem
- Komendy Gita.
- Do wizualizacji "drzewa" można użyć VS Code (sekcja Graph w Source Control), komendy `git log --oneline --graph --all` albo programów TortoiseGit lub Fork.

## Czego się nauczyłem

### Podstawy
- `git add <plik>` (dodaje plik do poczekalni, czyli wybiera, co ma trafić do commita)
- `git commit` (tworzy commit z plików dodanych przez `git add`)
- `git status` (pokazuje stan zmian), przykład:
  ```
  Changes not staged for commit:
  modified: app.js
  modified: styles.css
  ```
- `git log` (pokazuje historię commitów)
- Plik `.gitignore`: lista plików, których Git ma nie śledzić (hasła, logi, pliki tymczasowe)

### Gałęzie i HEAD
- `git branch <nazwa-gałęzi>` (tworzy gałąź)
- `git switch <nazwa-gałęzi>` (przełącza między gałęziami)
- `git switch -c <nazwa-gałęzi>` (obie poprzednie komendy w jednej)
- `git merge <gałąź>` (łączy wskazaną gałąź z gałęzią, na której stoję, tworząc commit łączący)
- `git rebase <gałąź>` (kopiuje commity z mojej gałęzi i dokleja je na końcu innej gałęzi, dzięki czemu historia jest jedną prostą linią)
- `git rebase main bugFix` (przełącza się na bugFix i wykonuje rebase na main w jednym kroku; skrót dla `git switch bugFix` i `git rebase main`)
- `git rebase -i HEAD~4` (interaktywny rebase: pozwala zmienić kolejność ostatnich 4 commitów, usunąć niektóre albo połączyć kilka w jeden)
- `git cherry-pick <commit1> <commit2> <...>` (kopiuje wskazane commity i dokleja je w miejscu, gdzie stoi HEAD)
- `git switch --detach <commit>` (przenosi HEAD na wskazany commit, HEAD jest wtedy odłączony od gałęzi)
- `git switch --detach main^` lub `main~1` (przenosi HEAD o jeden commit wstecz od main); `main^^` lub `main~2` (o dwa commity wstecz)
- `git branch -f <gałąź> <commit>`, np. `git branch -f main HEAD~3` (przesuwa gałąź "na siłę" na wskazany commit, tu: 3 commity za HEAD)

### Cofanie zmian
- `git restore <plik>` (kasuje niezacommitowane zmiany w pliku, bezpowrotnie)
- `git restore --staged <plik>` (wyjmuje plik z poczekalni, czyli cofa `git add`; zmiany w pliku zostają nietknięte)
- `git checkout -- <plik>` (stara wersja `git restore <plik>`: kasuje zmiany w pliku bezpowrotnie)
- `git reset HEAD <plik>` (stara wersja `git restore --staged <plik>`: cofa `git add`, zmiany zostają)
- `git reset HEAD~1` (przesuwa gałąź o jeden commit wstecz, a późniejszy commit znika z historii; dobre dla commitów, których jeszcze nie wysłałem)
- `git revert HEAD` (tworzy nowy commit C2', który odwraca ostatni commit C2; dobre przy pracy z innymi, gdy commit jest już na serwerze)
- `git revert HEAD~1` (tak samo, ale odwraca przedostatni commit)
- `git commit --amend` (zastępuje ostatni commit C nowym C', np. przy niewielkiej poprawce; stary C znika z gałęzi). Ostrzeżenie: nie używać na commitach już wysłanych na GitHuba, z tego samego powodu co `reset`.

### Tagi i szukanie błędów
- `git tag v1 C1` (oznacza commit C1 trwałą etykietą v1, np. wersję wydania)
- `git describe` (opisuje, gdzie jestem względem najbliższego tagu: nazwa tagu, liczba commitów od niego i skrót commita)
- `git bisect` (szuka metodą połowienia commita, który wprowadził błąd)

### Praca ze zdalnym repozytorium
- `git clone <adres>` (klonuje, czyli kopiuje zdalne repozytorium na mój komputer)
- `git fetch` (pobiera dane ze zdalnego repozytorium i aktualizuje moje zdalne gałęzie, np. `origin/main`)
- `git pull` (pobiera i łączy jednocześnie: to `git fetch` i `git merge` w jednym). Po samym `git fetch` pobrane commity można wcielić na trzy sposoby: `git merge o/main`, `git rebase o/main` albo `git cherry-pick o/main`. `git pull` robi to przez merge.
- `git pull --rebase` (zastępuje git fetch i git rebase lub git fetch i git merge)
- `git push` (wypycha z repozytorium lokalnego na zdalne moje commity, których tam jeszcze nie ma)
- `git switch -c totallyNotMain o/main` (tworzy gałąź śledzącą zdalną gałąź `origin/main`)
- `git branch -u o/main foo` (drugi sposób: ustawia śledzenie dla gałęzi foo, która już istnieje)
- `git push <remote> <place>`, np. `git push origin main` (argumenty push: dokąd i którą gałąź wysłać)
- `git push origin <source>:<destination>` (wysyła commity z mojej lokalnej gałęzi source do zdalnej gałęzi destination)
- `git fetch origin <source>:<destination>` (pobiera zdalną gałąź source do mojej lokalnej gałęzi destination)
- `git push origin :side` (kasuje zdalną gałąź side)
- `git fetch origin :bugFix` (tworzy lokalną gałąź bugFix)
- `git pull origin foo` (to samo co `git fetch origin foo` i `git merge o/foo`)
- `git fakeTeamwork` (symulacja pracy kolegi; komenda istnieje tylko w samouczku learngitbranching)

## Problemy i jak je rozwiązałem
- Problemy z zapamiętaniem wszystkich komend: przerabiałem niektóre zadania po kilka razy, ogólna powtórka po kilku dniach.

## Notatki
- `git commit` tworzy nowy commit, czyli zapisaną wersję plików dodanych wcześniej przez `git add`, z opisem zmiany. Działa tylko lokalnie.
- `git push` wysyła do repozytorium zdalnego te moje commity, których tam jeszcze nie ma.
- HEAD pokazuje "tu teraz jestem w historii". Zwykle wskazuje gałąź, np. main.
- `git checkout <commit>` przenosi HEAD na wskazany commit, a pliki w folderze wyglądają jak w tym commicie. HEAD jest wtedy odłączony od gałęzi (detached HEAD), więc służy to do oglądania, a nie do pracy. Wracam przez `git checkout main`.
- main to moja lokalna gałąź główna. Na GitHubie też jest gałąź main, ale mowa o tej na moim komputerze. Na niej robię commity.
- origin/main pokazuje stan z ostatniego kontaktu z GitHubem, a nie stan bieżący. Jeśli kolega wysłał coś godzinę temu, a ja od tamtej pory nie zrobiłem `git fetch` ani `git pull`, moje origin/main o tym nie wie. Na origin/main nie robi się commitów, Git sam ją przesuwa.
- `git fetch` pobiera z repozytorium zdalnego commity, których nie mam. Nie zmienia gałęzi main ani plików w folderze, aktualizuje tylko origin/main. Dowiaduję się, co się zmieniło na GitHubie, ale moja praca stoi w miejscu.
- `git pull` to `git fetch` i od razu `git merge`. Pobiera commity, aktualizuje origin/main, a potem łączy je z gałęzią, na której stoję. Dopiero wtedy pliki w folderze się zmieniają.
- `git reset` przesuwa gałąź do wcześniejszego commita, a późniejsze commity znikają z historii. Pliki zostają, chyba że użyję `--hard`. Używam go do commitów, których jeszcze nie wysłałem.
- `git revert` tworzy nowy commit, który odwraca zmiany wskazanego commita. Historia zostaje nietknięta. Używam go do commitów, które są już na GitHubie.

Próba synchronizacji
Próba synchronizacji 2