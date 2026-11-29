# LNX-08-L4 — SSL Encryption

[← Laboratoria](index.md) · [Teoria: Network Security](../08-network-security/index.md)

## Cel
20–25 min. SSL Encryption — samopodpisany certyfikat, Apache TLS, nagłówki i redirect HTTP→HTTPS.

## Task 1 — Generate an SSL Key and Configure Apache to use HTTPS Communication
1. `su -`. Wygeneruj certyfikat i klucz RSA 2048 bitów, ważność 365 dni. Wypełnij pola; w zadaniu Common Name Debian, w uwadze localhost. Użyj nazwy zgodnej z testem, współcześnie także SAN.

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache_selfsigned.crt
nano /etc/apache2/conf-available/ssl.conf
```

2. Wprowadź konfigurację z ćwiczenia (zachowano historyczne dyrektywy):

```apache
SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
SSLHonorCipherOrder On
# Disable preloading HSTS for now.
# Header always set Strict-Transport-Security "maxage=63072000;includeSubDomains; #preload"
Header always set X-Frame-Options DENY
Header always set X-Content-Type-Options nosniff
# Requires Apache >= 2.4
SSLCompression off
SSLUseStapling on
SSLStaplingCache "shmcb:logs/stapling-cache(150000)"
# Requires Apache >= 2.4.11
SSLSessionTickets Off
```

3. `nano /etc/apache2/sites-available/default-ssl.conf`, pod ServerAdmin dodaj `ServerName Debian`; ustaw:

```apache
SSLCertificateFile /etc/ssl/certs/apache_selfsigned.crt
SSLCertificateKeyFile /etc/ssl/private/apache-selfsigned.key
```

4. `nano /etc/apache2/sites-available/000-default.conf`, w VirtualHost dodaj `Redirect "/" https://Debian/`.
5. Aktywuj moduły, site i konfigurację, sprawdź składnię, restart:

```bash
a2enmod ssl && a2enmod headers
a2ensite default-ssl
a2enconf ssl
apache2ctl configtest
systemctl restart apache2
```

6. Firefox na Debianie → `https://Debian`. Certyfikat samopodpisany nie jest w zaufanych CA, więc lab przewiduje Advanced → Accept the Risk and Continue tylko po sprawdzeniu certyfikatu własnej VM. Sprawdź połączenie HTTPS i przekierowanie. Opcjonalnie obejrzyj ruch Wireshark (metadane TLS zamiast czytelnego HTTP).

## Rozbieżności techniczne
PadRiseup używa `apache_selfsigned.key`, zadanie `apache-selfsigned.key`; ścieżka musi być identyczna z rzeczywistą nazwą. OCSP stapling dla samopodpisanego certyfikatu może powodować ostrzeżenia. Nie włączaj HSTS preload dla testowej domeny. Przed wdrożeniem produkcyjnym skonfiguruj certyfikat z zaufanym łańcuchem i właściwym SAN.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
