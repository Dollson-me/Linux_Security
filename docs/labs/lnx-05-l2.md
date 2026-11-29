# LNX-05-L2 — Install and Configure Samba and FTP

[← Laboratoria](index.md) · [Teoria: Services & Hardening](../05-services-hardening/index.md)

## Cel
Samba i FTP: konfiguracja serwera Debian, klient Windows, transfer plików. Ustawienia celowo liberalne wyłącznie w odizolowanym labie.

## Task 1 — Samba Setup
```bash
su -
apt install samba -y
nano /etc/samba/smb.conf
```

Na końcu dodaj udział, podstawiając użytkownika:

```ini
[Files]
comment = my files
path = /home/<your user>
browsable = yes
read only = no
guest ok = yes
```

Zapisz, utwórz konto Samba i sprawdź usługę.

```bash
smbpasswd -a <user>
service smbd restart
service smbd status
```

## Task 2 — Connect to the Share
Windows VM → Settings → Network → Bridged Adapter (lub izolowana wspólna sieć). W Debianie `ip a`. Windows CMD `ping <Debian IP>`, Explorer: `\\<IP>\Files`. Jeśli potrzebna instalacja Windows 10, materiał wskazuje pierwsze trzy procedury osobnego przewodnika, którego nie załączono. Dostęp zależy też od polityki klienta SMB i praw UNIX.

## Task 3 — Install the FTP Server
```bash
apt install ftp -y
apt install vsftpd -y
nano /etc/vsftpd.conf
```

Odszukaj przez Ctrl+W i odkomentuj/dodaj:

```ini
write_enable=YES
chroot_local_user=YES
allow_writeable_chroot=YES
```

W assignment następnie nadawany jest zapis wszystkim w home testowego użytkownika (ustawienie ryzykowne, zachowaj izolację, po ćwiczeniu cofnij).

```bash
chmod a+w /home/<your user>
ls -l /home/
service vsftpd restart
service vsftpd status
```

## Task 4 — Connect to the FTP Server
Windows CMD:

```cmd
echo "Hello World" > ftpTransfer.txt
dir
ftp <Debian IP>
```

Po zalogowaniu kontem testowym:

```text
put ftpTransfer.txt
```

Debian: `ls -l /home/[user]`. Oczekiwany plik w home. Nie używaj rzeczywistych danych logowania, FTP nie szyfruje. Docelowo oddziel katalog zapisu, usuń zbędne prawa i użyj SFTP/FTPS.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
