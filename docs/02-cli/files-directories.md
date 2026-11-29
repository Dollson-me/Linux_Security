# Operacje na plikach i katalogach

[← Indeks działu](index.md) · [Strona główna](../index.md)

`touch` aktualizuje znaczniki czasu, a jeśli plik nie istnieje, tworzy pusty plik. `mkdir` tworzy katalog, `-p` również brakujących rodziców. `cp` kopiuje, `mv` przenosi lub zmienia nazwę, `rm` usuwa wpisy plików, `rmdir` usuwa puste katalogi. `-r` lub `-R` stosuje operację rekurencyjnie, `-f` pomija część pytań i błędów, `-i` prosi o potwierdzenie. Zwykłe usunięcie nie musi nadpisać danych na dysku.

```bash
touch test.txt
mkdir test_folder
rm test.txt
rmdir test_folder/
cp file.txt Desktop/
mv file.txt Desktop/
mv file.txt ./renamed_file.txt
for i in {1..10}; do mkdir folder_$i; done
mkdir folder{11..20}
rm ./pliktekstowy
```

Wildcard `*` jest rozwijany przez powłokę i zwykle nie obejmuje plików ukrytych. Uważaj na `rm -rf` i na nadpisywanie w `cp`/`mv`. Nie wykonuj operacji usuwania na katalogu głównym. Polecenia z kolejnymi nazwami są przykładami niezależnymi, nie jednym skryptem do wykonania bez sprawdzenia stanu.

## Laboratoria

- [LNX-02-L1 — System Information](../labs/lnx-02-l1.md)
- [LNX-02-L2 — Moving Files in the File System](../labs/lnx-02-l2.md)
- [LNX-02-L3 — Editing Files](../labs/lnx-02-l3.md)
- [LNX-02-L4 — Search](../labs/lnx-02-l4.md)
