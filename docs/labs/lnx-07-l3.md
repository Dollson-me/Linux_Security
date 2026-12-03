# LNX-07-L3 — Cron Security Vulnerability

[← Laboratoria](index.md) · [Teoria: Host Security](../07-host-security/index.md)

## Cel
20–30 min. Cron Security Vulnerability. Oryginalna misja: skonfigurować cykliczne zadanie i wykorzystać błędne uprawnienia skryptu, by ominąć ochronę pliku.

## Task 1 — Create a Crontab Task
1.Open the terminal.
2.Use the command nano /tmp/greeting.sh to create the script file "greeting.sh" in the /tmp directory.
3. Write the following commands in the file:

```bash
#!/bin/bash
me=$(whoami)
echo "It works as $me" > /tmp/crontabout.txt
```
Save and exit the file.

4.Use the command chmod 777 /tmp/greeting.sh to assign all file permissions to everyone
5.Use the command crontab -e to invoke the crontab editor selector. Type 1 and press Enter to select the nano editor
6. Scroll to the bottom of the file and write the following line:
/tmp/greeting.sh
Save and exit the file.
Note: The five asterisks mean that the script will execute every minute
7. Use the command Is /tmp/ , wait for 60 seconds, and execute the command
again. Note that the file "crontabOutput.txt was created.
8. Print the contents of the file using the command cat /tmp/crontabOutput.txt.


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
