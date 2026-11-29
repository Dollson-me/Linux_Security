# Apache, Nginx i diagnostyka usług

[← Indeks działu](index.md) · [Strona główna](../index.md)

Daemon to proces działający w tle. Apache HTTP Server i Nginx obsługują HTTP; Nginx może również pracować jako reverse proxy. Zwykły HTTP korzysta standardowo z TCP 80, HTTPS z TCP 443. TCP 8080 często jest alternatywnym portem HTTP, a numer portu sam nie włącza TLS. Dwa serwery nie mogą jednocześnie nasłuchiwać na tym samym adresie i porcie bez specjalnej konfiguracji.

```bash
apt install apache2 -y
systemctl status apache2
service apache2 start
service --status-all
sudo vim ports.conf
sudo systemctl restart apache2
apt install nginx -y
systemctl status nginx.service
lsof -i :80
lsof -i :8080
netstat -l
sudo netstat -tulpn
ss -lntup
```

`service` jest interfejsem zarządzania usługami, `systemctl` steruje jednostkami systemd: `start`, `stop`, `restart`, `status`, `enable` (autostart), `disable`. `journalctl -u apache2` czyta dziennik jednostki. `ps`, `top`, `htop` pokazują procesy; `dmesg` zdarzenia jądra; `lsof` otwarte pliki i gniazda; Logwatch analizuje logi. `netstat -tulpn`: TCP, UDP, listening, PID/program, numery zamiast nazw.

Apache: `/etc/apache2/apache2.conf`, `/etc/apache2/ports.conf`, `sites-available/`, `sites-enabled/`, `mods-enabled/`, `conf-available/`, `/var/www/html/index.html`. Nginx: `/etc/nginx/sites-enabled/default`. Zmiana `Listen 80` na `Listen 8080` wymaga zgodności virtual hostów oraz restartu lub reloadu. Sprawdź stronę `http://127.0.0.1:8080/` i aktywny socket.

## Laboratoria

- [LNX-04-L1 — Static and Dynamic IP Configuration](../labs/lnx-04-l1.md)
- [LNX-04-L2 — System Update and Upgrade](../labs/lnx-04-l2.md)
- [LNX-04-L3 — Install and Configure Apache](../labs/lnx-04-l3.md)
- [LNX-04-L4 — Service Debugging](../labs/lnx-04-l4.md)
