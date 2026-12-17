# GIT

Data: 10.12.2026-15.12.2026

## Co zrobiłem
- przerobiłem tutorial dla początkujących na platformie learngitbranching 
  
## Co poznałem 
- komendy do GITa
- do wizualizacji "drzewa" można użyć opcji VS Code (sekcja Graph w Source Control) albo komenda git log --oneline --graph --all alternatywnie programów TortoiseGita lub Forka

## Czego się nauczyłem
- `git commit` (tworzenie commita)
- `git branch <nazwa-gałęzi>` (tworzenie gałęzi)
- `git switch` (przełączanie między gałęziami)
- `git switch -c <nazwa-gałęzi>` obie poprzednie komendy w jednej
- `git merge` (łączenie gałęzi)
- `git rebase` (łączenie gałęzi, prosta ścieżka, odcięcie i scalenie) inaczej kopiuje commity z mojej gałęzi i dokleja je na końcu innej gałęzi, dzięki czemu historia jest jedną prostą linią
- `git switch` --detach <nazwa> (przenoszenie HEADa)
- `git log`
- `git switch` --detach main^ lub ^^ lub ~1 (przenoszenie HEADa o w przypadku ^ lub ~1 jeden poziom niżej a ^^ lub ~2 dwa poziomy niżej)
- `git branch -f main HEAD~3 lub -f <nazwa> <nazwa>` (forsowanie gałęzi "na siłę")
- `git reset HEAD~1` (resetowanie zmian w commitach i powrót do poprzednich - dobre jeżeli pracuje na komputerze sam)
- `git revert HEAD~1` (odwrócenie C-C'- dobre przy pracy wspólnej z innymi na serwerze) *(HEAD~1 - jeden do tyłu C1-C2-C1', HEAD do przodu C1-C2-C2') git revert HEAD tworzy nowy commit C2', który odwraca ostatni commit C2. git revert HEAD~1 odwraca przedostatni
- `git cherry-pick <Commit1> <Commit2> <...> `(przenoszenie zmian poza lokalizacją HEAD) inaczej kopiuje wskazane commity i dokleja je w miejscu, gdzie stoi HEAD
- `git rebase -i HEAD~4` (interaktywne skopiowanie, przebazowanie commitów) inaczej pozwala zmienić kolejność ostatnich commitów, usunąć niektóre albo połączyć kilka w jeden
- `git add` (co ma być dodane)
- `git status` (status zmian) np.
Changes not staged for commit:
modified: app.js
modified: styles.css
.gitignore (rzeczy które chcemy nie zapisywać hasła, logi, śmieci)
- `git restore <file>` (wyrzuca zmiany bezpowrotnie)
- `git restore --staged <file>` (wyjmuje plik z poczekalni, czyli cofa git add. Zmiany w pliku zostają nietknięte)
- `git reset HEAD <file>` (stara wersja `git restore --staged <file>`: cofa git add, zmiany zostają)
- `git checkout -- <file>` (stara wersja `git restore <file>`: kasuje zmiany w pliku bezpowrotnie)
- `git commit --amend` (dokonanie niewielkiej zmiany C-C' gdzi C jest usuwane) ostrzeżenie: nie używać na commitach już wysłanych na GitHuba, z tego samego powodu co reset
- `git tag V1 C1` (zaznaczanie ważnych miejsc)
- `git describe` (opisywanie gdzie jesteśmy miedzy tagami "przodkami")
- `git bisect` (szuka metodą połowienia commita, który wprowadził błąd)
- `git rebase main bugFix` przełącza się na bugFix i wykonuje rebase na main w jednym kroku - to skrót dla git switch bugFix; git rebase main
- `git clone` (klonowanie)
- `git fetch` (pobieranie danych ze zdalnego repozytorium, aktualizuje miejsce, które wskazują nasze zdalne gałęzie)
- `git pull` (jest to pobieranie i mergowanie jednocześnie łączy komendy git fetch i git merge w jedno) (git cherry-pick o/main
git rebase o/main git merge o/main) git fetch możesz wcielić pobrane commity na trzy sposoby, a git pull robi to przez merge
- `git fakeTeamwork` (symulacja pracy, komenda tylko w samouczku leargitbranching)
- `git push` -wypycha z repozytorium lokalnego  na zdalne commita
- `git pull --rebase` (zastępuje git fetch i git rebase lub git fetch i git merge)
- `git switch -c totallyNotMain o/main` (tworzenie gałęzi śledzącej zdalny origin main)
- git branch -u o/main foo (drugi sposób na ustawianie śledzenia dla gałęzi, która już istnieje)
- `git push <remote> <place>` (do argumentów push)
- `git push origin <source>:<destination>` (wypychanie na zdalne origin źródła z jednej gałęzi na inną)
-  `git fetch origin <source>:<destination>`
-  `git push origin :side` (kasowanie gałęzi) 
-  `git fetch origin :bugFix` (tworzenie gałęzi)
-  `git pull origin foo` nie różni się od: git fetch origin foo; git merge o/foo
  

## Problemy i jak je rozwiązałem
- problemy z zapamiętaniem wszystkich komend, przerabiałem niektóre zadania po kilka razy, ogólna powtórka po kilku dniach 

## Notatki
- git commit tworzy nowy commit, czyli zapisaną wersję plików dodanych wcześniej przez git add, z opisem zmiany. Działa tylko lokalnie.
- git push wysyła do repozytorium zdalnego te moje commity, których tam jeszcze nie ma
- head pokazuje "tu teraz jestem w historii" 
- git checkout <commit> przenosi HEAD na wskazany commit, a pliki w folderze wyglądają jak w tym commicie. HEAD jest wtedy odłączony od gałęzi (detached HEAD), więc służy to do oglądania, a nie do pracy. Wracam przez git checkout main.
- main to moja lokalna gałąź główna. Na GitHubie też jest gałąź main, ale mowa jest o tej na moim komputerze. Na niej robię commity. Origin/main pokazuje stan z ostatniego kontaktu z GitHubem, a nie stan bieżący. Jeśli kolega wysłał coś godzinę temu, a ja od tamtej pory nie zrobiłem git fetch ani git pull, moje origin/main o tym nie wie. Na origin/main nie robi się commitów, Git sam ją przesuwa.
- fetch pobiera z repozytorium zdalnego commity, których nie mam. Fetch nie robi: nie zmienia gałęzi main ani plików w folderze. Aktualizuje tylko origin/main. Czyli dowiaduje się, co się zmieniło na GitHubie, ale praca stoi w miejscu.
- git pull to git fetch i od razu git merge. Pobiera commity, aktualizuje origin/main, a potem łączy je z gałęzią main. Dopiero wtedy pliki w folderze się zmieniają
- git reset przesuwa gałąź do wcześniejszego commita, a późniejsze commity znikają z historii. Pliki zostają, chyba że użyję --hard. Używam go do commitów, których jeszcze nie wysłałem.
- git revert tworzy nowy commit, który odwraca zmiany wskazanego commita. Historia zostaje nietknięta. Używam go do commitów, które są już na GitHubie.