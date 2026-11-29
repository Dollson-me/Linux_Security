# LNX-07-L2 — PAM Authentication Features

[← Laboratoria](index.md) · [Teoria: Host Security](../07-host-security/index.md)

## Cel
20–30 min. PAM, polityka jakości i historii haseł, SSH allowlist. Debian, Windows, PuTTY, snapshot.

## Task 1 — Library Installation
VM Bridged Adapter (własna izolowana sieć). Odśwież adres, root, zainstaluj biblioteki:

```bash
dhclient -r
dhclient
su -
apt update
apt install cracklib-runtime -y
apt install libpam-pwquality -y
```

## Task 2 — Password Complexity
1. `nano /etc/pam.d/common-password`, Ctrl+W → `pam_pwquality`, po `retry=3` dodaj zapis z ćwiczenia:

```text
minlen=8 ucredit=4 lcredit=4 dcredit=3 reject_username
```

2. Zapisz, `reboot`, zaloguj się, `su -`. `adduser [name]` i test hasła `Aa123456`. Oczekiwane ostrzeżenie; root może pominąć niektóre kontrole. W instrukcji Ctrl+Z zawiesza tworzenie; usuń częściowo utworzone konto `deluser [user]` dopiero po upewnieniu się, że proces zakończono. Powtórz z testowym `AAAAaaaa123`.
3. Uwaga: dodatnie credits nie narzucają liczby znaków; opis kursowy „maximum amount” jest mylący. Dla wymaganego minimum stosuje się ujemne credits. Wynik zależy od wersji i konfiguracji modułu.

## Task 3 — Disable Reuse of the 10 Oldest Passwords
1. Otwórz common-password, znajdź `pam_unix.so`, dopisz `remember=10`. Zapisz.
2. Usuń i utwórz testowe konto (w rozwiązaniu `jorge`). Ustaw fikcyjne hasło `ASDFzxcv123`, `su - jorge`, `passwd` → `POIUqwer12`, potem spróbuj powtórzyć pierwsze.
3. Oczekiwany błąd odmowy; w rozwiązaniu pojawia się też test `ASDFzxcv123delAa`, `BAD PASSWORD: The password is just rotated old one`, `passwd: Authentication token manipulation error`, `passwd: password unchanged`. Powrót przez `exit`.
4. `/etc/security/opasswd` przechowuje historyczne hasze. Nie publikuj ich; ten plik musi pozostać chroniony. W nowych wersjach stosuj pam_pwhistory odpowiednio do stosu PAM.

## Task 4 — Restrict PAM SSH Authentication
```bash
apt install ssh
echo "[user]" > /etc/ssh/sshd.allow
nano /etc/pam.d/sshd
```

Podstaw konto dopuszczane (w rozwiązaniu `john`); po `@include common-auth` dodaj:

```text
auth required pam_listfile.so item=user sense=allow file=/etc/ssh/sshd.allow onerr=fail
```

Zapisz. Uruchom SSH i odczytaj IP.

```bash
service ssh start
ip a
```

Windows VM w tej samej sieci → PuTTY → IP Debiana, port 22 (jeśli nie cofnięto zmiany w LNX-05-L3, 4567). Próba kontem spoza listy: Access denied. Próba kontem `john` z listy: dostęp. Zachowaj konsolę przy modyfikacji PAM. Plik allowlist powinien być własnością administratora.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
