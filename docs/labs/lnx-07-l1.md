# LNX-07-L1 — Encrypt GRUB & System

[← Laboratoria](index.md) · [Teoria: Host Security](../07-host-security/index.md)

## Cel
30–40 min. Encrypt GRUB & System. Fizyczny dostęp i zabezpieczenie bootloadera, Debian, VirtualBox.

## Task 1 — Password-Protect Your Bootloader
1. Menu VM → Snapshots → Take → nazwa → OK.
2. Oryginalna pierwsza próba bada nieautoryzowany dostęp do chronionych informacji w fazie startu systemu przez konsolę GRUB. Nie odtwarzam operacyjnej sekwencji odczytu skrótów haseł z pominięciem kontroli dostępu. Wynik edukacyjny: brak ochrony fizycznej/bootloadera może naruszyć kontrolę dostępu systemu.
3. Uruchom normalnie VM, zaloguj się, przejdź na root. Wygeneruj PBKDF2 i zapisz wynik w pliku `Grub_Pass` w chronionym katalogu. Otwórz drugą zakładkę terminala i plik konfiguracji.

```bash
su -
grub-mkpasswd-pbkdf2
nano Grub_Pass
nano /etc/grub.d/00_header
```

4. Na końcu skryptu konfiguracyjnego dopisz blok, podstaw użytkownika `student` oraz wygenerowany hash.

```bash
cat <<EOF
set superusers="[user]"
password_pbkdf2 [user] [paste the generated code copied above here]
EOF
```

5. Zapisz i wygeneruj konfigurację:

```bash
update-grub
reboot
```

6. Sprawdź, czy próba otwarcia konsoli/edycji menu wymaga użytkownika i hasła oraz czy system nadal uruchamia się zgodnie z oczekiwaniami.

## Task 2 — VM Restoration
Zamknij VM → menu → Snapshots → poprzedni stan → Restore → odznacz Create a snapshot of the current machine state → Restore → uruchom i sprawdź powrót do konfiguracji sprzed labu.

## Uwaga techniczna
Tytuł mówi Encrypt, ale hasło GRUB nie jest szyfrowaniem danych. Do ochrony przed odczytem dysku poza systemem stosuje się np. LUKS i odpowiednią kontrolę firmware.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
