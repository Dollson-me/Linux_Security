# Warunki, pętle i arytmetyka

[← Indeks działu](index.md) · [Strona główna](../index.md)

Warunek `if` opiera się na statusie polecenia; `then` wykonuje blok dla statusu 0, `elif` sprawdza dodatkowy warunek, `else` wykonuje alternatywę, `fi` kończy konstrukcję. `[` jest poleceniem test, więc wymaga spacji wokół argumentów i zamykającego `]`. `[[ ... ]]` to konstrukcja Bash z bezpieczniejszą obsługą części rozwinięć.

| Test | Znaczenie |
|---|---|
| `-eq`, `-ne` | równość i nierówność liczb |
| `-lt`, `-le`, `-gt`, `-ge` | mniej/więcej lub równo |
| `=`, `!=` | porównanie napisów |
| `-z`, `-n` | pusty lub niepusty napis |
| `-f`, `-d`, `-e` | zwykły plik, katalog, istnienie |
| `-r`, `-w`, `-x` | dostęp odczyt/zapis/wykonanie |

```bash
if [ -f file.txt ]; then
    echo "exists"
else
    echo "missing"
fi
for i in {1..10}; do mkdir folder_$i; done
while IFS= read -r line; do
    printf '%s\n' "$line"
done < file.txt
```

`for` iteruje po elementach, `while` wykonuje blok dopóki warunek zwraca sukces, `do` i `done` ograniczają ciało pętli. `break` opuszcza pętlę, `continue` przechodzi do następnej iteracji. `$(())` oblicza wartość arytmetyczną (zapis `$((...))`), `((...))` wykonuje wyrażenie arytmetyczne, operatory `+ - * / %` dodają, odejmują, mnożą, dzielą całkowicie i dają resztę. `expr` jest zewnętrznym narzędziem historycznym. `diff file1 file2` porównuje pliki tekstowe; status 0 oznacza brak różnic, 1 różnice, większy błąd.

## Laboratoria

- [LNX-06-L1 — Basic Scripting](../labs/lnx-06-l1.md)
- [LNX-06-L2 — Compression and Backup](../labs/lnx-06-l2.md)
- [LNX-06-L3 — File Integrity Monitoring](../labs/lnx-06-l3.md)
- [LNX-06-L4 — Scripting for Security](../labs/lnx-06-l4.md)
