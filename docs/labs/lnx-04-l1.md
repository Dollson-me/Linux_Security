# LNX-04-L1 — Static and Dynamic IP Configuration

[← Laboratoria](index.md) · [Teoria: Networking & System Management](../04-network-system/index.md)

## Cel
Ustawienie adresu statycznego i powrót do DHCP, Debian/VirtualBox. Zrób backup plików lub snapshot, pracuj z konsoli VM.

## Task — Make an IP Address Static
1. `su -`, odczytaj nazwę NIC, obecny adres i bramę.

```bash
su -
ip address
ip route
```

2. Utwórz `/etc/network/interfaces.d/enp0s3` i otwórz w Nano.

```bash
touch /etc/network/interfaces.d/enp0s3
nano /etc/network/interfaces.d/enp0s3
```

3. Wpisz:

```ini
auto [Nic name]
iface [NIC name] inet static
address [another IP address from the same subnet]
netmask 255.255.255.0
gateway [the default gateway]
```

Wybierz wolny IP w tej samej podsieci. Przykład z notatek: 10.0.2.168/24, brama 10.0.2.2. Zapisz i wyjdź.
4. Zatrzymaj networking, zrestartuj network-manager, uruchom networking.

```bash
/etc/init.d/networking stop
/etc/init.d/network-manager restart
/etc/init.d/networking start
ip address
ping 8.8.8.8
```

5. Oczekiwany nowy adres i odpowiedź ping; Ctrl+C kończy ping.
6. Przywróć DHCP usuwając utworzony plik i powtarzając cykl usług, restart.

```bash
rm /etc/network/interfaces.d/enp0s3
/etc/init.d/networking stop
/etc/init.d/network-manager restart
/etc/init.d/networking start
systemctl reboot
```

7. Po restarcie ponownie `ip address` oraz `ping 8.8.8.8`.

## Troubleshooting
Współczesny NetworkManager może nie używać ifupdown; sprawdź faktycznego zarządcę interfejsu. Nie wybieraj adresu zajętego przez inną maszynę. Jeśli ping działa, a nazwy nie, zweryfikuj DNS.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
