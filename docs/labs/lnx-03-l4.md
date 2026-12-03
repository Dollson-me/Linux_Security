# LNX-03-L4 — The Power of SUID

[← Laboratoria](index.md) · [Teoria: Users & Permissions](../03-users-permissions/index.md)

## Cel
### Lab Task 1: Setting a Binary with SUID

Set a binary with SUID to allow simple user access to classified data.
1. Log in to Debian with your user and open the terminal.

2. Create a file named "secret.txt” on your desktop with the command touch
Desktop/secret.txt. Verify that the file was created with the command Is
Desktop.

3. Try to copy the content of the shadow file to secret.txt with the command
cp /etc/shadow ~/Desktop/secret.txt. Note the permission error.

4. Print the content of secret.txt with the command cat Desktop/secret.txt and
note that it is Still empty.

5. Print the permissions of the shadow file with the command
ls -l /etc/ | grep shadow.
Why did you get a permission denied message?

6. Switch to the user root with the command su —

7. Print the permissions of the cp binary with the command
ls -l /usr/bin | grep -w ”cp”
Note that it does not use SUID.

8. Set a SUID on the cp binary to allow its execution with root permissions.
Use the command chmod u+S /usr/bin/cp.
Verify that it was activated.

9. Return to your user with the command exit.

10. Try to copy the content of shadow to secret.txt again. Note that this time the
command was successful and the content was copied.

11. Return the binary permissions to their former stałe by switching to the root
user and running the command chmod 755 /usr/bin/cp.

12. How does SUID affect Linux OS security?

### Lab Task 2: Sudo

1. Switch to the root user with the command su -

2. Execute the command apt update

3. Execute the command apt install sudo -y

4. Use the command visudo to open and edit the soduers file.

5. Scroll to the bottom of the file and add your user in the following format:

<user> ALL=(ALL:ALL)ALL

Add it below the root configuration.
Save the file and Close it.

6. To verify that your user now has the ability to work with root permissions, return
to the user and run the command sudo cat /etc/shadow. Provide the password
when prompted

Oczekiwany wynik: `root`. Uwaga: to szeroka reguła szkoleniowa; produkcyjnie stosuje się minimalny zakres. Oryginalny test końcowy dotyczył odczytu shadow; nie jest to niezbędne do weryfikacji UID.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
