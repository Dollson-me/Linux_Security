# Wyszukiwanie i historia

[← Indeks działu](index.md) · [Strona główna](../index.md)

`grep` wypisuje wiersze pasujące do wzorca; `-i` ignoruje wielkość liter, `-v` odwraca dopasowanie, `-c` liczy pasujące wiersze, `-l` pokazuje nazwy plików, `-n` numery wierszy, `-r` rekurencja, `-w` całe słowa, `--color` wyróżnia wynik. `find` przeszukuje drzewo na bieżąco, obsługuje `-name`, `-type f`, `-type d`, `-maxdepth`, daty i rozmiary. `locate` korzysta z indeksu nazw (aktualizowanego np. `updatedb`), więc wyniki mogą być nieaktualne.

```bash
grep Hello file.txt
find /home -name Desktop
find /var/ -name dpkg.log
find /var/ -name dpkg.log 2>/dev/null
grep firefox /var/log/dpkg.log
find /bin/ -name *.sh 2>/dev/null
find / -name *.sh 2>/dev/null
grep -rw password . --color
grep -in Fire /var/log/dpkg.log --color
history
cat .bash_history
echo > .bash_history
history -c
```

Uwaga techniczna: `*.sh` powinno być ujęte w pojedynczy cudzysłów, jeżeli wzorzec ma interpretować `find`, a nie shell. `history` pokazuje historię powłoki; `.bash_history` przechowuje historię zapisywaną między sesjami Bash w zależności od ustawień. `!!` rozwija ostatnie polecenie. Historia nie jest pełnym, odpornym na modyfikacje audytem. W ćwiczeniu sprawdza się różnicę między historią w pamięci a plikiem. Przy rzeczywistym dochodzeniu nie modyfikuje się historii.

## Laboratoria

- [LNX-02-L1 — System Information](../labs/lnx-02-l1.md)
- [LNX-02-L2 — Moving Files in the File System](../labs/lnx-02-l2.md)
- [LNX-02-L3 — Editing Files](../labs/lnx-02-l3.md)
- [LNX-02-L4 — Search](../labs/lnx-02-l4.md)
