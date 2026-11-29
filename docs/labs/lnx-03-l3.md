# LNX-03-L3 — Group Management

[← Laboratoria](index.md) · [Teoria: Users & Permissions](../03-users-permissions/index.md)

## Cel
15–20 min; Debian, grupy i dostęp do logów oraz skryptu.

## Task 1 — Modify Groups to Enable or Restrict Access to Files
1. Root przez `su -`; wyświetl `/var/log`, odczytaj grupę pliku auth.log (zwykle `adm`).
2. Sprawdź grupy zwykłego użytkownika, wróć do niego i spróbuj odczytać auth.log. Oczekiwany brak dostępu, jeśli nie jest członkiem grupy.
3. Z root dodaj użytkownika do adm, sprawdź grupy, rozpocznij nową sesję i powtórz odczyt. Wróć do root.

```bash
su -
ls -l /var/log
groups <user>
exit
nano /var/log/auth.log
su -
usermod -a -G adm <user>
groups <user>
su - <user>
nano /var/log/auth.log
exit
```

4. Utwórz `/scripts` i plik `/scripts/tux.sh`:

```bash
mkdir /scripts
nano /scripts/tux.sh
```

```bash
#!/bin/bash
echo "developers only"
```

5. Nadaj wykonanie wszystkim, utwórz grupę devs, zmień właściciela i grupę rekurencyjnie, sprawdź wynik. Jako zwykły user uruchom skrypt.

```bash
chmod 777 /scripts/tux.sh
groupadd devs
chown -R root:devs /scripts
ls -l /scripts/
exit
sh /scripts/tux.sh
```

6. Root ogranicza prawa katalogu i pliku do właściciela i devs. Sprawdź i wykonaj ponowny test jako user, który nie jest w devs.

```bash
su -
chmod -R 770 /scripts/
ls -ld /scripts
ls -l /scripts/
exit
sh /scripts/tux.sh
```

## Wynik
Po zmianie na 770 osoba spoza devs nie ma dostępu. Przy nowszym Debianie bez rsyslog auth.log może być zastąpiony przez journal. `chmod 777` jest tutaj celową demonstracją, nie końcowym ustawieniem bezpieczeństwa.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
