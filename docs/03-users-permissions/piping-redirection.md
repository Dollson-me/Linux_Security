# Piping, AWK, grep i narzędzia tekstowe

[← Indeks działu](index.md) · [Strona główna](../index.md)

Potok umożliwia przetwarzanie dużych zbiorów tekstu bez plików pośrednich. AWK rozpoznaje rekordy i pola: `$0` to cały wiersz, `$1` pierwsze pole, `$9` dziewiąte; `-F ':'` ustawia separator. Sed przetwarza strumień, np. `s/stare/nowe/g` zastępuje wszystkie dopasowania w każdym wierszu. `head` i `tail` domyślnie po 10 wierszy, `-n` zmienia liczbę. `sort` sortuje wiersze, `-n` liczbowo, `-h` wielkości, `uniq -c` zlicza sąsiadujące identyczne wiersze. `cut -f 1 -d ':'` wybiera pierwsze pole rozdzielone dwukropkiem. `wc -l` liczy znaki nowej linii. `more`/`less` stronicują tekst; w less `/` wyszukuje, `n`/`N` przechodzi między dopasowaniami, `q` wychodzi.

```bash
cat /etc/passwd | head -n3 | tail -n 1
cat /etc/passwd | cut -f 1 -d ':' > users
more /var/log/dpkg.log
less /var/log/dpkg.log
cat local_users.txt | sort > sorted_local_users.txt
cat sorted_local_users.txt | grep -v root
find /usr/share/help/ -name *.page | wc -l
cat /var/log/dpkg.log | grep gnome
cat /var/log/dpkg.log | grep "status installed"
cat /var/log/dpkg.log | grep "status installed" | awk '{print $5}'
cat passwd | sed 's/piotr/marek/g'
```

Potok `find | wc -l` liczy znalezione ścieżki, nie linie zawarte w plikach. `uniq` wymaga grupowania identycznych wierszy, jeżeli mają być liczone globalnie. AWK operuje na polach, nie na numerach wierszy. Plik `dpkg.log` może być rotowany; brak wyniku nie dowodzi, że program nigdy nie został zainstalowany.

## Laboratoria

- [LNX-03-L1 — Advanced Piping](../labs/lnx-03-l1.md)
- [LNX-03-L2 — Creating Users](../labs/lnx-03-l2.md)
- [LNX-03-L3 — Group Management](../labs/lnx-03-l3.md)
- [LNX-03-L4 — The Power of SUID](../labs/lnx-03-l4.md)
