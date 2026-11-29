# Strumienie, potoki i edytory

[← Indeks działu](index.md) · [Strona główna](../index.md)

Każdy proces ma standardowe deskryptory: stdin (0, wejście), stdout (1, wyjście), stderr (2, błędy). Stdout i stderr są niezależne, choć terminal często wyświetla oba. `>` tworzy lub nadpisuje plik, `>>` dopisuje, `<` pobiera wejście z pliku, `2>` przekierowuje błędy, `|` łączy stdout jednego procesu ze stdin następnego. `/dev/null` odrzuca zapisane dane.

```bash
cat file.txt
echo "Hello World!" >> file.txt
echo "Overwrite" > file.txt
nano file.txt
vi file.txt
gedit
```

`cat` (concatenate) czyta i łączy zawartość plików, `echo` wypisuje argumenty. Nano to terminalowy edytor z widocznymi skrótami: Ctrl+O zapis, Ctrl+X wyjście, Ctrl+G pomoc, Ctrl+W szukanie, Ctrl+\ zamiana. Vim ma tryb normalny (polecenia), insert (`i`), wyjście do normalnego (`Esc`), `:w` zapis, `:q` zamknięcie, `:wq` zapis i zamknięcie, `u` undo, Ctrl+R redo, `/wzorzec` wyszukiwanie, `n` następne dopasowanie, `:set number` i `:set nonumber` numery linii. Gedit jest graficzny, obsługuje zaznaczanie Ctrl+A, zapis Ctrl+S, kolory składni i wtyczki. Zamknięcie procesu może spowodować utratę niezapisanych zmian.

## Laboratoria

- [LNX-02-L1 — System Information](../labs/lnx-02-l1.md)
- [LNX-02-L2 — Moving Files in the File System](../labs/lnx-02-l2.md)
- [LNX-02-L3 — Editing Files](../labs/lnx-02-l3.md)
- [LNX-02-L4 — Search](../labs/lnx-02-l4.md)
