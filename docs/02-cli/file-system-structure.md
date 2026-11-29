# Nawigacja, listowanie i typy plików

[← Indeks działu](index.md) · [Strona główna](../index.md)

```bash
cd /home/john
cd Documents/
cd /usr/
cd local/
cd man/
cd /usr/local/man/
cd ~
cd -
cd ..
cd /
ls
ls -l
ls -a
ls -la
ls -lh
```

`cd` zmienia katalog; `~` oznacza katalog domowy, `-` poprzedni katalog, `..` nadrzędny, `.` bieżący. Tab uzupełnia nazwy. `ls -l` pokazuje typ i prawa, liczbę dowiązań, właściciela, grupę, rozmiar, czas modyfikacji i nazwę. `-a` ujawnia nazwy zaczynające się kropką, `-h` przedstawia wielkości w czytelnych jednostkach, `-R` przegląda rekurencyjnie.

| Znak | Typ |
|---|---|
| `-` | Zwykły plik |
| `d` | Katalog |
| `b` | Urządzenie blokowe |
| `c` | Urządzenie znakowe |
| `p` | Nazwane potoki FIFO |
| `l` | Dowiązanie symboliczne |
| `s` | Gniazdo lokalne |

Pliki konfiguracyjne powłok: `.bashrc`, `.kshrc`, `.cshrc`, `.profile`, historyczny `.rhosts`. Ukrycie nazwy kropką nie jest kontrolą dostępu. Hard link wskazuje ten sam inode i nie przechodzi między systemami plików; soft link wskazuje ścieżkę, może przechodzić między systemami plików i stać się zerwany.

## Laboratoria

- [LNX-02-L1 — System Information](../labs/lnx-02-l1.md)
- [LNX-02-L2 — Moving Files in the File System](../labs/lnx-02-l2.md)
- [LNX-02-L3 — Editing Files](../labs/lnx-02-l3.md)
- [LNX-02-L4 — Search](../labs/lnx-02-l4.md)
