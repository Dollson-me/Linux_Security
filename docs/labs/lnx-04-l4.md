# LNX-04-L4 — Service Debugging

[← Laboratoria](index.md) · [Teoria: Networking & System Management](../04-network-system/index.md)

## Cel
Rozwiąż konflikt portu między Apache i Nginx.

## Zadanie i rozwiązanie
1. Root, uruchom Apache i sprawdź stan. Zainstaluj Nginx.
2. Spróbuj uruchomić Nginx. Sprawdź `systemctl status nginx.service`: błąd nasłuchiwania na porcie 80 zajętym przez Apache.

```bash
su -
service apache2 start
service apache2 status
apt install nginx -y
service nginx start
systemctl status nginx.service
lsof -i :80
nano /etc/nginx/sites-enabled/default
```

3. W bloku `server { ... }` zmień nasłuch z 80 na 8080 (sprawdź też wpis IPv6). Zapisz i uruchom usługę.

```bash
service nginx start
service nginx status
service apache2 status
lsof -i :80
lsof -i :8080
```

4. Apache ma słuchać na 80, Nginx na 8080. Sprawdź oba adresy w przeglądarce. Jeżeli Nginx nadal nie działa, sprawdź `nginx -t`, journal i pozostałe bloki listen. Nie zatrzymuj Apache tylko po to, aby ukryć konflikt — celem jest równoczesna praca obu usług.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
