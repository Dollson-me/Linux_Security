# LNX-06-L1 — Basic Scripting

[← Laboratoria](index.md) · [Teoria: Bash Scripting](../06-bash/index.md)

## Cel
15–20 min. Basic Scripting — użycie ICMP w uprawnionym rozpoznaniu własnej podsieci; Bash, terminal Debian.

## Zadanie
1. `su - root`, `ip a` — odczytaj prefiks. Przykład 10.0.2.15/24, sieć 10.0.2.0/24, 254 zwykłe adresy hostów.
2. `nano pingsweep.sh`, rozpocznij shebangiem.
3. Zbuduj pętlę `for` z ping; plik `liveHosts` ma zostać utworzony/wyczyszczony, następnie dopisuj dopasowania `bytes from`.
4. Materiał określa zakres 1..255; końcówka .255 przy /24 to broadcast, w poprawionym rozwiązaniu zastosuj 1..254.
5. Zapisz, `chmod +x pingsweep.sh`, `./pingsweep.sh`. Porównaj terminal z plikiem. Instrukcja mówi Ctrl+Z (to zawieszenie, nie zakończenie).

## Polecenie z zajęć
```bash
ping -c 1 192.168.1.69 | grep "bytes from" |cut -f 4 -d " " | sed 's/://g'
chmod +x ping_sweep.sh
./ping_sweep.sh
```

## Przykład wykonawczy (rekonstrukcja, tylko odizolowana sieć testowa)
```bash
#!/bin/bash
: > liveHosts
for i in {1..254}; do
    ping -c 1 -W 1 "10.0.2.$i" | grep 'bytes from' | tee -a liveHosts
done
```

`-c 1` wysyła jeden request, `-W 1` ogranicza czas oczekiwania (Linux); wynik zależy od routingu i filtracji ICMP. Nie skanuj cudzej sieci. Oryginalnego kodu z każdego zrzutu nie potwierdzono; podany kod to jawna rekonstrukcja celu.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
