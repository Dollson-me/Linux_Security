# LNX-07-L3 — Cron Security Vulnerability

[← Laboratoria](index.md) · [Teoria: Host Security](../07-host-security/index.md)

## Cel
20–30 min. Cron Security Vulnerability. Oryginalna misja: skonfigurować cykliczne zadanie i wykorzystać błędne uprawnienia skryptu, by ominąć ochronę pliku.

## Task 1 — Create a Crontab Task
W oryginalnym scenariuszu skrypt `/tmp/greeting.sh` jest okresowo wykonywany; nieprawidłowa własność/prawa pozwalają innej tożsamości modyfikować treść. `crontab -e` edytuje harmonogram, `crontab -l` go wyświetla. Wykonanie przez cron można potwierdzić nieszkodliwym komunikatem, np. z notatek:

```bash
#!/bin/bash
me=$(whoami)
echo "It works as $me" > /tmp/crontabout.txt
```

## Task 2 — Bypass Document Protection
Oryginalne zadanie tworzy chroniony plik `Secret`, a następnie bada, czy błędnie skonfigurowane zadanie może wykonać operacje z uprawnieniami innego użytkownika. Nie podaję sekwencji nadpisania uprzywilejowanego skryptu i obejścia ochrony pliku. Wynik: konfiguracja cron może być źródłem eskalacji, jeśli niższe uprawnienia pozwalają zmienić kod wykonywany przez wyższe.


1. Use the command echo "super secret" > /home/[user]/Secret to create a file
named "Secret" in your home directory, with "super secret" written inside the
file.

2. Use the command chmod 600 /home/user/Secret to grant read and write
permissions only to the file's owner.

3. Use the command Is -1 /home/[user]/ to verify the file's permissions.

4. Use the command su- [user] to switch to another non-root user (consider the
user from the previous lab).

5. Use the command cat /home/[user]/Secret to try to read the contents of the file
"Secret". Note that the user does not have the correct permissions.

6. Use the command nano /tmp/greeting.sh to open the greeting.sh script.

7. At the bottom of the script, add the command chmod 777 /home/[user]/Secret.

Save and exit the file.
8. Wait 60 seconds for the crontab łask to take effect.

9. Try to display the contents of the "Secret" file again using the command cat
/home/[user]/Secret, and note that you have the required permissions.


Conclusion: A Crontab job can be useful, but also very dangerous if not
configured properly


## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
