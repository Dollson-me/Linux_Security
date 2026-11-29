# TLS, certyfikaty i bezpieczny transfer

[← Indeks działu](index.md) · [Strona główna](../index.md)

SSL (Secure Sockets Layer) to historyczna rodzina protokołów; TLS jest jej następcą. HTTPS to HTTP wewnątrz TLS. Certyfikat X.509 wiąże tożsamość z kluczem publicznym, podpis CA zapewnia weryfikację łańcucha zaufania, SAN określa nazwy hosta. Samopodpisany certyfikat w labie umożliwia szyfrowanie, lecz nie jest automatycznie zaufany. Nie ignoruj ostrzeżeń certyfikatów poza kontrolowanym środowiskiem.

Kodowanie (Base64, ASCII, Unicode, URL encoding) zmienia reprezentację, nie chroni tajności. Hashing (MD5, SHA-1, SHA-256, SHA-3) daje skrót; kolizje są możliwe, nie odwraca się go jak szyfru. Symmetric encryption (AES, historycznie DES/3DES) używa wspólnego sekretu. Asymmetric cryptography wykorzystuje parę kluczy do podpisów, wymiany kluczy lub szyfrowania zależnie od algorytmu (RSA, ECC; DSA tylko podpis). TLS stosuje kombinację mechanizmów asymetrycznych i symetrycznych. DES, 3DES, SSLv2/v3 oraz stare TLS nie nadają się do nowej konfiguracji.

```bash
sudo a2enmod ssl
sudo a2enmod headers
sudo a2ensite default-ssl
sudo vim /etc/apache2/sites-available/default-ssl.conf
```

```apache
SSLCertificateFile /etc/ssl/certs/apache_selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache_selfsigned.key
Redirect "/" "https://Debian/"
```

HSTS (Strict-Transport-Security) instruuje przeglądarkę, by używała HTTPS; `X-Frame-Options DENY` ogranicza osadzanie w ramkach, `X-Content-Type-Options nosniff` ogranicza zgadywanie MIME. OCSP stapling pozwala dołączyć status certyfikatu, jeżeli istnieje odpowiednia infrastruktura CA. SFTP różni się od FTPS i działa przez SSH, nie wymaga osobnego FTP ani portów danych FTP.

## Laboratoria

- [LNX-08-L1 — Configure a Whitelist](../labs/lnx-08-l1.md)
- [LNX-08-L2 — Summary Exercise](../labs/lnx-08-l2.md)
- [LNX-08-L3 — Configure ModSecurity](../labs/lnx-08-l3.md)
- [LNX-08-L4 — SSL Encryption](../labs/lnx-08-l4.md)
