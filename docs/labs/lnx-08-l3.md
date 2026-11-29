# LNX-08-L3 — Configure ModSecurity

[← Laboratoria](index.md) · [Teoria: Network Security](../08-network-security/index.md)

## Cel
30–35 min. Configure ModSecurity for Apache2, ograniczenie informacji w bannerze, instalacja WAF i CRS.

## Task 1 — Configure ModSecurity for Apache2
1. Debian → `su -`, `systemctl status apache2` (jeśli nieaktywny `systemctl start apache2`).
2. Otwórz `/etc/apache2/conf-available/security.conf` przez Nano, znajdź i ustaw:

```apache
ServerTokens Prod
ServerSignature Off
```

3. `service apache2 restart`. Połącz się Netcat z 127.0.0.1 na 8080 (lub 80, jeśli pozostał domyślny), Enter dwa razy. Nagłówek `Server: Apache`, brak szczegółowego podpisu. Historyczny test może zależeć od wersji HTTP; dodatkowo `curl -v http://localhost`.

```bash
nc 127.0.0.1 8080
nc 127.0.0.1 80
apt install libapache2-mod-security2 -y
/etc/init.d/apache2 force-reload
mv /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf
mv /usr/share/modsecurity-crs /usr/share/modsecurity-crs.bk
apt install git -y
git clone https://github.com/SpiderLabs/owasp-modsecurity-crs.git /usr/share/modsecurity-crs
cp /usr/share/modsecurity-crs/crs-setup.conf.example /usr/share/modsecurity-crs/crs-setup.conf
nano /etc/apache2/mods-enabled/security2.conf
```

4. Przed `</IfModule>` dodaj:

```apache
IncludeOptional /usr/share/modsecurity-crs/*.conf
IncludeOptional /usr/share/modsecurity-crs/rules/*.conf
```

5. Zapisz, restart, status:

```bash
systemctl restart apache2
service apache2 status
```

## Weryfikacja i uwagi
Sprawdź `apache2ctl configtest` i logi; samo aktywne Apache nie dowodzi blokowania przez WAF. `SecRuleEngine DetectionOnly` vs `On` decyduje o działaniu. Stary adres repozytorium CRS i układ plików mogą się zmienić; dobierz wersję do silnika. Instrukcja historycznie przenosi katalog dostarczony przez pakiet — zachowaj snapshot i kopię. Współczesny CRS: https://github.com/coreruleset/coreruleset.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
