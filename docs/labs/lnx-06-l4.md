# LNX-06-L4 — Scripting for Security

[← Laboratoria](index.md) · [Teoria: Bash Scripting](../06-bash/index.md)

## Cel
30–40 min. Wykrywanie nowego portu nasłuchującego w trwającym incydencie; Bash, netstat, cron, Debian.

## Task 1 — Write a Script that Checks for Listening Ports
1. Przełącz się do root, `nano CheckPortListen.sh`.
2. Zdefiniuj `logFile=/var/log/openPorts`.
3. Jeżeli plik nie istnieje, utwórz listę TCP i TCP6 z netstat. Ustal dwie zmienne skrótów: baseline i obecna lista; filtruj kolumny oraz wypisz stan.
4. Porównaj hasze. Przy zmianie wypisz listę portów.

```bash
chmod +x CheckPortListen.sh
./CheckPortListen.sh
```

5. Otwórz drugi terminal, utwórz lokalny listener testowy przez `nc` (`-l` listen, `-v` verbose); w notatkach `nc -nlvp 9001`. W izolowanej VM nie udostępniaj portu na zewnątrz. Ponownie uruchom `./CheckPortListen.sh`, oczekiwany komunikat zmiany. Zakończ listener.

## Przykładowy wariant skryptu (rekonstrukcja)
```bash
#!/bin/bash
logFile=/var/log/openPorts
current=$(netstat -lnt | awk '$1 == "tcp" || $1 == "tcp6" {print $1, $4}' | sort -u)
if [ ! -f "$logFile" ]; then
    printf '%s\n' "$current" > "$logFile"
    echo 'Baseline created'
fi
oldHash=$(md5sum < "$logFile")
newHash=$(printf '%s\n' "$current" | md5sum)
if [ "$oldHash" != "$newHash" ]; then
    echo 'Listening ports changed'
    printf '%s\n' "$current"
else
    echo 'No change'
fi
```

## Task 2 (Extra) — Combine Crontab with the Script
```bash
apt update
apt install cron
crontab -e
```

Wybierz Nano. Ustaw wykonywanie co 5 minut; dodatkowy przykład wpisu `*/5 * * * * /root/CheckPortListen.sh`. Sprawdź `crontab -l`. Nie aktualizuj automatycznie baseline bez zatwierdzenia zmian. Zmienne środowiskowe, ścieżka i uprawnienia cron różnią się od sesji interaktywnej.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
