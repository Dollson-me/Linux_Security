# LNX-05-L3 — Securing Services

[← Laboratoria](index.md) · [Teoria: Services & Hardening](../05-services-hardening/index.md)

## Cel
40–50 min. Hardening SSH, FTP, Samba; Debian i Windows; PuTTY, FileZilla 3.50.0.

## Task 1 — SSH Hardening
1. W Windows VM zainstaluj Guest Additions według przewodnika. Ustaw wspólną sieć. Uruchom SSH na Debianie.

```bash
su -
service ssh start
service ssh status
ip a
```

2. Skopiuj PuTTY do Windows, otwórz, wpisz IP Debiana i port 22, SSH → Open. Zweryfikuj fingerprint hosta (historyczny kreator Yes). Zaloguj się i zakończ sesję.
3. Otwórz `nano /etc/ssh/sshd_config`. Ctrl+W → Port, odkomentuj i zmień na `Port 4567`. Zapisz.

```bash
service ssh restart
service ssh status
```

4. Połącz się przez PuTTY na 4567. Sprawdź ograniczenie prób na własnym koncie testowym: sześć nieudanych prób daje komunikat odmowy/rozłączenia. Ponownie edytuj sshd_config, ustaw `MaxAuthTries 3`, zapisz, restart i status. Sprawdź, że próg jest niższy.
5. Wróć do domyślnego 22 (komentarz `#Port 22` lub jawna wartość); restart. Zanim zamkniesz istniejącą sesję, sprawdź konfigurację `sshd -t` i nowe połączenie.

## Task 2 — FTP Hardening
1. Skopiuj instalator FileZilla do Windows; Yes → I Agree → Anyone who uses this computer (all users) → Next → komponenty → katalog → Start Menu → Start FileZilla now → Finish.
2. Na Debianie:

```bash
service vsftpd start
service vsftpd status
```

3. FileZilla: Host (IP Debiana), Username, Password, Port pusty → Quickconnect. W starym kreatorze wybierano Save passwords i OK przy ostrzeżeniu Insecure FTP connection; tylko fikcyjne konto labu. Lewa strona to Windows, prawa Debian.
4. `nano /etc/vsftpd.conf`; odszukaj `listen_port=21`, zmień/dodaj `listen_port=201`. Restartuj i sprawdź.

```bash
service vsftpd restart
service vsftpd status
```

5. Połącz się z portem 201; potem usuń `listen_port=201` i przywróć 21 z restartem. Zmiana portu nie szyfruje FTP.

## Task 3 — Samba Hardening
1. W `/etc/samba/smb.conf` ustaw `guest ok = no`, zapisz.

```bash
service smbd restart
service smbd status
```

2. Windows Explorer `\\[Debian IP]\Files`, podaj poświadczenia. Utwórz `Hello` w udziale — zapis działa przy `read only = no`.
3. Zmień `read only = yes`, restart i status smbd. Spróbuj utworzyć kolejny folder: oczekiwany brak praw. W razie ponownego użycia poprzedniej sesji SMB odłącz połączenie i połącz się na nowo.

## Dodatkowa uwaga
Cel wspomina backup smb.conf, jednak powyższe kroki koncentrują się na konfiguracji. Przed edycją warto wykonać kopię, np. `cp /etc/samba/smb.conf /etc/samba/smb.conf.bak` (dodatkowy przykład).

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
