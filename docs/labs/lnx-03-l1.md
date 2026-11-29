# LNX-03-L1 — Advanced Piping

[← Laboratoria](index.md) · [Teoria: Users & Permissions](../03-users-permissions/index.md)

## Cel
Piping i filtrowanie: dokumentacja GNOME, rozmiary plików, log pakietów.

## Task 1 — Use Pipe to Explore Files
1. Wyszukaj pliki `.page` i policz znalezione ścieżki.
2. Wypisz katalogi języków pomocy i ich liczbę.

```bash
find /usr/share/help/ -name *.page
find /usr/share/help/ -name *.page | wc -l
ls /usr/share/help | wc -l
ls /usr/share/help/
```

3. Przełącz się na root, wypisz wszystkie pliki z rozmiarami. Przefiltruj piątą kolumnę z jednostką M i wybierz największą liczbę (założenie labu: brak plików ≥1 GB). Wróć do użytkownika.

```bash
su
ls -lhR /
ls -lhR / | awk '{print $5}' | grep M | sort -n | tail -n 1
exit
```

4. Znajdź pakiety GNOME i zdarzenia instalacji; wyświetl tylko pole nazwy.

```bash
cat /var/log/dpkg.log | grep gnome
cat /var/log/dpkg.log | grep "status installed"
cat /var/log/dpkg.log | grep "status installed" | awk '{print $5}'
```

## Odpowiedzi i uwagi
Liczba i wielkość zależą od instalacji. `wc -l` w potoku z find liczy ścieżki, nie sumę wierszy w plikach. Filtr na `M` pomija G/K, więc metoda nie jest ogólnym wyszukiwaniem największego pliku. AWK wymaga cytowania programu, `sort -h` rozpoznaje jednostki; `du` lub `find -printf` dają inne możliwości. Z logów wybierz właściwą pozycję `status installed`; log może obejmować więcej pakietów niż tylko GNOME.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
