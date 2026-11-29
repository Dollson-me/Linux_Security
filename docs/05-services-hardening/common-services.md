# Usługi i protokoły

[← Indeks działu](index.md) · [Strona główna](../index.md)

| Usługa | Porty domyślne | Funkcja |
|---|---|---|
| SSH/SCP/SFTP | TCP 22 | Szyfrowana administracja i transfer |
| Telnet | TCP 23 | Nieszyfrowany terminal zdalny |
| FTP | TCP 21 sterowanie, TCP 20 w trybie aktywnym | Transfer plików; w trybie pasywnym oddzielne porty danych |
| HTTP/HTTPS | TCP 80/443 | WWW, HTTPS chronione TLS |
| DNS (`named`) | UDP/TCP 53 | Rozwiązywanie nazw |
| SMTP (`sendmail`) | TCP 25 | Przesyłanie poczty |
| NTP (`ntpd`) | UDP 123 | Synchronizacja czasu |
| SMB/Samba | TCP 445, historycznie 137–139 dla NetBIOS | Udostępnianie plików i drukarek |

Serwer nasłuchuje na adresie i porcie, klient inicjuje połączenie. Stan usługi, otwarty port i działanie aplikacji to trzy różne kontrole. Hardening polega na ograniczeniu powierzchni ataku, silnym uwierzytelnianiu, usunięciu zbędnych usług, aktualizacjach, monitorowaniu i zasadzie least privilege.

## Laboratoria

- [LNX-05-L1 — Install and Configure SSH](../labs/lnx-05-l1.md)
- [LNX-05-L2 — Install and Configure Samba and FTP](../labs/lnx-05-l2.md)
- [LNX-05-L3 — Securing Services](../labs/lnx-05-l3.md)
