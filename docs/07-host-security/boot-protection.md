# Montowanie, GRUB, LUKS i bezpieczeństwo startu

[← Indeks działu](index.md) · [Strona główna](../index.md)

Montowanie przyłącza system plików do drzewa katalogów. Nośniki USB i obrazy mogą zawierać dane odczytywalne poza zainstalowanym systemem; zwykłe prawa DAC zależą od systemu, który je egzekwuje. Bootloader GRUB ładuje jądro i konfigurację startową. Ochrona edycji wpisów i konsoli hasłem ogranicza część ataków z fizycznym dostępem. LUKS z dm-crypt szyfruje blokowe urządzenie i chroni dane w spoczynku, gdy nie jest odblokowane. Hasło GRUB nie szyfruje dysku; Secure Boot, ochrona firmware i szyfrowanie pełnią inne role.

```bash
lsblk
mount
umount /mnt/usb
grub-mkpasswd-pbkdf2
sudo update-grub
```

W Debianie konfiguracja generowana jest przez `update-grub` z `/etc/default/grub` i skryptów `/etc/grub.d/`. `grub-mkpasswd-pbkdf2` generuje reprezentację PBKDF2 hasła. Hasz umieszcza się w konfiguracji wraz z `set superusers="student"` i dyrektywą `password_pbkdf2 student <wygenerowany-hash>`. Przed zmianami zrób snapshot i zapewnij drogę odzyskiwania. Sprawdź, czy menu i edycja działają zgodnie z polityką, a zwykły start jest możliwy.

## Laboratoria

- [LNX-07-L1 — Encrypt GRUB & System](../labs/lnx-07-l1.md)
- [LNX-07-L2 — PAM Authentication Features](../labs/lnx-07-l2.md)
- [LNX-07-L3 — Cron Security Vulnerability](../labs/lnx-07-l3.md)
