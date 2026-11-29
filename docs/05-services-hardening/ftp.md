# FTP, VSFTPD, FTPS i SFTP

[← Indeks działu](index.md) · [Strona główna](../index.md)

FTP korzysta z połączenia sterującego oraz oddzielnego kanału danych. Zwykły FTP przesyła komendy USER/PASS i dane bez szyfrowania; dlatego nie używa się go dla rzeczywistych poświadczeń. FTPS chroni FTP przez TLS, SFTP jest innym protokołem działającym wewnątrz SSH. VSFTPD to demon FTP. Konfiguracja: `/etc/vsftpd.conf`.

```bash
sudo apt install vsftpd
systemctl restart vsftpd.service
ftp 192.168.1.68
```

W kliencie FTP: `get` pobiera, `put` wysyła, `delete` usuwa plik po stronie serwera, `append` dopisuje, `cd` zmienia katalog zdalny, `cdup` przechodzi wyżej, `lcd` lokalny, `close` zamyka połączenie, `bye` kończy klienta. FileZilla pokazuje lokalne pliki po lewej i zdalne po prawej. Dyrektywy: `write_enable=YES` zezwala na komendy zapisu, `chroot_local_user=YES` ogranicza lokalnych użytkowników do katalogu chroot, `allow_writeable_chroot=YES` wyłącza kontrolę zapisywalnego korzenia chroot (ryzykowne), `listen_port=201` zmienia port. Nie udostępniaj całego zapisywalnego home; stosuj oddzielny katalog upload i izolację.

## Laboratoria

- [LNX-05-L1 — Install and Configure SSH](../labs/lnx-05-l1.md)
- [LNX-05-L2 — Install and Configure Samba and FTP](../labs/lnx-05-l2.md)
- [LNX-05-L3 — Securing Services](../labs/lnx-05-l3.md)
