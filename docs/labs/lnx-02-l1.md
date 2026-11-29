# LNX-02-L1 — System Information

[← Laboratoria](index.md) · [Teoria: CLI Fundamentals](../02-cli/index.md)

## Cel
10–15 min, Debian z terminalem. Pozyskiwanie informacji o systemie, sesjach i procesach.

## Zadanie i rozwiązanie
1. Otwórz terminal i manual uname. Odczytaj opcje.
2. Sprawdź nazwę systemu, wydanie jądra i pełną informację.
3. Sprawdź aktualnego użytkownika i sesje.
4. Sprawdź katalog roboczy.
5. Wyświetl listę procesów i ich PID.

```bash
man uname
uname -s
uname -r
uname -a
whoami
who
pwd
ps
ps -aux
```

## Oczekiwany wynik
`uname -s` zwykle Linux; `uname -r` wersja jądra zależna od VM; `uname -a` zawiera m.in. nazwę, hostname i architekturę. `whoami` pokazuje efektywnego użytkownika, `who` zalogowane sesje, `pwd` ścieżkę, `ps` procesy. W `ps` odczytaj PID, TTY, TIME i CMD. Uwaga: dla BSD-style opcji używaj `ps aux`; zapis `ps -aux` zachowany jako przykład kursowy.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
