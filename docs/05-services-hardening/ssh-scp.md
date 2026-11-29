# OpenSSH, SCP i SFTP

[← Indeks działu](index.md) · [Strona główna](../index.md)

SSH (Secure Shell) zapewnia poufność i integralność połączenia, uwierzytelnia hosta i użytkownika oraz przenosi terminal, komendy i kanały danych. Negocjacja kryptograficzna ustanawia klucze sesyjne; szyfrowanie symetryczne chroni ruch, a podpis hosta pozwala wykrywać podmianę serwera, jeśli klucz jest prawidłowo weryfikowany. `sshd` to serwer, `ssh` klient. `/etc/ssh/sshd_config` konfiguruje serwer, `/etc/ssh/ssh_config` klienta.

```bash
apt install ssh -y
sudo apt install openssh-server
service ssh start
service ssh status
ssh Piotr@192.168.1.68 -p 4843
scp file.txt root@10.10.10.12:/home/johnd
scp ./plikzubuntu.txt [username]@[ip debiana]:/home/[user]/Desktop
```

SCP kopiuje pliki między hostami; `-P` port (w ssh małe `-p`), `-p` zachowuje czasy modyfikacji/dostępu i tryb, `-r` katalogi rekurencyjnie, `-v` szczegółowy log, `-S` wybiera program połączenia, `-l` limit transferu w Kbit/s. SFTP jest protokołem plikowym przez SSH, a nowoczesny OpenSSH scp domyślnie używa SFTP. PuTTY, MobaXterm i klienci mobilni zapewniają graficzny dostęp. Klucz hosta należy zweryfikować przed zaakceptowaniem. Zmiana `Port` i `MaxAuthTries` w `sshd_config` wpływa odpowiednio na port i maksymalną liczbę prób w połączeniu; sama zmiana portu nie zastępuje mocnego uwierzytelnienia.

```bash
sudo sshd -t
sudo systemctl restart ssh
```

## Laboratoria

- [LNX-05-L1 — Install and Configure SSH](../labs/lnx-05-l1.md)
- [LNX-05-L2 — Install and Configure Samba and FTP](../labs/lnx-05-l2.md)
- [LNX-05-L3 — Securing Services](../labs/lnx-05-l3.md)
