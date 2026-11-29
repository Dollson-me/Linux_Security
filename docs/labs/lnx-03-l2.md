# LNX-03-L2 — Creating Users

[← Laboratoria](index.md) · [Teoria: Users & Permissions](../03-users-permissions/index.md)

## Cel
15–20 min; utworzenie użytkownika i szablonu home, zmiana polityki hasła.

## Task — Modify Password Length and Create and Modify New Users
1. `su` → administrator. Otwórz `/etc/pam.d/common-password` (w instrukcji skrótowo jako ścieżka; użyj edytora).
2. W linii `password [success=1 default=ignore] pam_unix.so obscure sha512` dopisz `minlen=8`. Zapisz Ctrl+O → Enter, zamknij Ctrl+X.
3. Odpowiedź: `/etc/skel` jest źródłem domyślnych plików nowego home.
4. Utwórz szablon i konto jane; w fazie testowej podaj krótkie hasło. Root może zaakceptować mimo ostrzeżenia.

```bash
su
nano /etc/pam.d/common-password
mkdir /etc/skel/template
adduser jane
su - jane
ls
passwd
exit
```

5. W home jane powinien być `template`. Spróbuj zmienić hasło na `123` jako jane: oczekiwane odrzucenie słabego hasła. Podaj silniejsze i wróć przez `exit`.

## Uwaga techniczna
Opcje modułu PAM zależą od wersji. Do właściwej kontroli jakości użyj pam_pwquality (LNX-07-L2). Dalsze operacje na koncie ze zrzutów rozwiązania nie zostały potwierdzone w całości.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
