# LNX-02-L3 — Editing Files

[← Laboratoria](index.md) · [Teoria: CLI Fundamentals](../02-cli/index.md)

## Cel
20–30 min; Debian z GNOME, terminal, Firefox, Nano, Vim, Gedit.

## Task 1 — Explore Nano Editor Modes
1. Wejdź do home, utwórz plik `test`, sprawdź listę, otwórz Nano.

```bash
cd ~
touch test
ls
nano test
```

2. Jeśli pojawi się ostrzeżenie File is being edited, potwierdź tylko gdy to Twój plik. Wpisz `nano is simple to learn.`
3. Ctrl+O → Enter (zapis), Ctrl+G (pomoc), Ctrl+X (wyjście z pomocy).
4. Ctrl+W → `simple` → Enter, sprawdź dopasowanie.
5. Ctrl+\ → `simple` → `easy` → Y. Treść powinna brzmieć `nano is easy to learn.`
6. Ctrl+O, Enter, Ctrl+X.

## Task 2 — Edit Files Using Various Editors
1. Firefox → [Lorem Ipsum](https://loremipsum.io), wygeneruj trzy akapity.
2. Terminal w home, uruchom `gedit`. Wklej tekst, Save → nazwa `lorem` → Save.
3. Wyświetl i skopiuj przez przekierowanie, sprawdź zawartość obu plików, następnie nadpisz kopię:

```bash
gedit
cat lorem
cat lorem > lorem_copy
ls
cat lorem_copy
echo "erasing file's content" > lorem_copy
cat lorem_copy
```

## Task 3 — Vim Editor
1. Firefox → https://en.wikipedia.org/wiki/Debian → Select All → Copy.
2. W terminalu w home wykonaj `vi Debian_Wiki`, wklej zawartość (w terminalu Ctrl+Shift+V; w Vim najpierw `i`).
3. Esc, `:w`, Enter. Esc, `:1`; następnie `:set number`.
4. Wyszukaj `swirl` (`:/swirl` w instrukcji; zwykłe `/swirl` w Vim również działa), `n` przechodzi do następnego dopasowania. Zapisz numery i liczbę wystąpień; treść Wikipedii się zmienia.
5. Wyłącz numery `:set nonumber` i zamknij z zapisem `:wq`. W assignment pojawia się zapis `:wa!`, który zapisuje wszystkie bufory, ale sam nie zamyka edytora. To rozbieżność, nie alternatywna funkcja.

## Wynik
Plik `test` zawiera zamienione słowo, `lorem_copy` tylko nowy wiersz, `Debian_Wiki` skopiowaną treść. Dane z sieci mogą być inne niż w oryginalnym przykładzie.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
