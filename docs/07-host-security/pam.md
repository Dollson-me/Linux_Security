# PAM: uwierzytelnianie i polityki haseł

[← Indeks działu](index.md) · [Strona główna](../index.md)

PAM (Pluggable Authentication Modules) pozwala usługom korzystać ze wspólnej, konfigurowalnej infrastruktury uwierzytelniania. Pliki `/etc/pam.d/<service>` definiują stos modułów. Cztery grupy: `auth` (tożsamość), `account` (czy konto może użyć usługi), `password` (zmiana hasła), `session` (otwarcie/zamknięcie sesji). `required` wymaga sukcesu modułu przy dalszym przejściu stosu, `requisite` kończy przy niepowodzeniu, `sufficient` może zakończyć sukcesem, `optional` ma ograniczony wpływ. Składnia rozszerzona np. `[success=1 default=ignore]` steruje wynikiem i skokiem w stosie.

```bash
sudo apt install cracklib-runtime
sudo apt install libpam-pwquality
sudo vim /etc/pam.d/common-password
```

`pam_unix.so` obsługuje lokalne konta, `pam_pwquality.so` ocenia jakość hasła, `pam_listfile.so` dopuszcza lub odrzuca na podstawie listy. Historyczny przykład konfiguracji: `minlen=8 ucredit=4 lcredit=4 dcredit=3 reject_username`. **Uwaga techniczna:** dodatnie wartości credit są maksymalnym bonusem w ocenie długości, nie wymogiem wystąpienia ani ograniczeniem maksymalnej liczby znaków danej klasy. Wymogi minimalne stosują wartości ujemne. `remember=10` jest historycznym ustawieniem pam_unix; w nowszych konfiguracjach przeznaczony jest pam_pwhistory. Nie wpisuj realnych haseł ani ich skrótów do publicznej dokumentacji.

Przykład allowlisty SSH w PAM:

```text
auth required pam_listfile.so item=user sense=allow file=/etc/ssh/sshd.allow onerr=fail
```

`onerr=fail` odmawia w razie błędu; plik musi być kontrolowany przez administratora. Zachowaj aktywną sesję/konsolę podczas zmian, ponieważ błędny stos PAM może zablokować wszystkie logowania.

## Laboratoria

- [LNX-07-L1 — Encrypt GRUB & System](../labs/lnx-07-l1.md)
- [LNX-07-L2 — PAM Authentication Features](../labs/lnx-07-l2.md)
- [LNX-07-L3 — Cron Security Vulnerability](../labs/lnx-07-l3.md)
