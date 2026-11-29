# LNX-08-L2 — Summary Exercise

[← Laboratoria](index.md) · [Teoria: Network Security](../08-network-security/index.md)

## Cel
60–75 min. Summary Exercise — Bash, filtrowanie logów i blokowanie adresów generujących 404.

## Task 1 — Prepare the Lab
Debian, root, katalog z przygotowanym logiem `access.log` (dane ćwiczeniowe). Upewnij się, że log jest w formacie Apache, pole 1 to IP i pole 9 status. Plik danych nie jest odrębnym załącznikiem; nie zgaduj jego zawartości.

## Task 2 — Create the Script
1. Utwórz `IPCheck.sh`, shebang, ścieżka `badIP` w `/var/log/`.
2. Jeśli log `badIP` nie istnieje, utwórz go.
3. AWK wybiera IP i status, grep wybiera 404, cut IP, uniq -c licznik, przekierowanie do `/tmp/hosts`.
4. `while` czyta każdy wiersz. Wyodrębnij liczbę i adres IP osobno. Warunek w kroku 8 mówi „greater than or equal to three”, podczas gdy opis misji mówi „more than three”. Zapisz datę i IP w `/var/log/badIP`, wypisz informację; reguła INPUT ma odrzucać źródłowy adres /32.
5. Zakończ `fi` i pętlę, nadaj wykonanie.

```bash
cat logs | awk '{print $1" " $9}' | grep 404 | cut -d " " -f 1 | uniq -c > ips
cat ips | cut -d " " -f 1
```

Powyżej zapis z zajęć; `uniq` liczy tylko sąsiadujące rekordy, a zwykłe `cut` źle obsługuje wiodące spacje z `uniq -c`.

## Rozwiązanie dodatkowe — poprawiony wariant analizy przed blokadą
```bash
#!/bin/bash
log=${1:-access.log}
awk '$9 == 404 {print $1}' "$log" | sort | uniq -c > /tmp/hosts
while read -r count ip; do
    if [ "$count" -ge 3 ]; then
        printf '%s %s %s\n' "$(date -Is)" "$ip" "$count"
    fi
done < /tmp/hosts
```

W oryginalnym celu wykryte IP blokuje iptables. Przed dodaniem reguł sprawdź prawidłowość adresów, prawdziwe źródło ruchu i false positives. Przykładowa ręczna reguła dla testowego adresu dokumentacyjnego: `iptables -A INPUT -s 192.0.2.10/32 -j DROP`. Nie stosuj automatycznej blokady niesprawdzonych danych z logu na systemie produkcyjnym.

## Task 3 — Run the Script and Check the Results
Oryginalna nazwa skryptu `IPCheck.sh`: `chmod +x IPCheck.sh`, `./IPCheck.sh`; odczytaj `/var/log/badIP` i `iptables -L`. W poprawionym wariancie sprawdź wypisane kandydatury przed ręczną blokadą. Jeśli nie ma wyników, osobno przetestuj awk, liczniki, warunek i ścieżki plików. Dokładne IP z pakietu danych i oryginalny pełny skrypt nie są potwierdzone.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
