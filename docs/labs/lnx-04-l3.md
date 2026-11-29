# LNX-04-L3 — Install and Configure Apache

[← Laboratoria](index.md) · [Teoria: Networking & System Management](../04-network-system/index.md)

## Cel
Instalacja Apache2, weryfikacja portu 80/8080 i konfiguracji.

## Task — Install and Configure Apache2
1. Z terminala przejdź na root. Sprawdź usługi i porty; przed instalacją port 80 powinien być wolny.

```bash
su -
service --status-all
netstat -l
apt install apache2 -y
service apache2 start
service apache2 status
service --status-all
netstat -l
```

2. Firefox → `http://127.0.0.1/` → oczekiwany Apache2 Debian Default Page. Zamknij przeglądarkę.
3. Otwórz konfigurację portów, zmień `Listen 80` na `Listen 8080`, zapisz.

```bash
nano /etc/apache2/ports.conf
service apache2 restart
service apache2 status
lsof -i | grep apache2
```

4. Otwórz `http://127.0.0.1/` — nie działa na 80; `http://127.0.0.1:8080/` — działa na nowym porcie. Jeżeli nie działa, sprawdź także `<VirtualHost *:...>` i `apache2ctl configtest`.
5. Przywróć `Listen 80`, restartuj i zweryfikuj CLI lub przeglądarką.

## Wynik
Demon działa, port zgadza się z konfiguracją. `lsof -i` może pokazać nazwy usług zamiast numerów, użyj dodatkowo `-P`.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
