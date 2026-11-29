# Diagnostyka i konfiguracja sieci

[← Indeks działu](index.md) · [Strona główna](../index.md)

NIC (Network Interface Controller) jest interfejsem sieciowym; adres IPv4 z prefiksem CIDR określa sieć i hosta. `/24` oznacza maskę 255.255.255.0. Default gateway przekazuje ruch do innych sieci. DHCP przydziela adresy, maskę, bramę i często DNS. DNS rozwiązuje nazwy na rekordy, np. A/AAAA. Loopback `lo` oraz `127.0.0.1` oznaczają lokalny host. `ping` używa ICMP Echo Request/Reply i mierzy RTT oraz straty; brak odpowiedzi może oznaczać filtrację ICMP. `traceroute` wykorzystuje ograniczanie TTL/hop limit i odpowiedzi routerów do poznania trasy (nie jest to po prostu ping).

```bash
ping -c 1 192.168.1.69
traceroute 8.8.8.8
ifconfig
ip a
ip address
ip route
route
dhclient -r
dhclient
nslookup
cat /etc/resolv.conf
sudo ip addr del 10.0.2.15/24 dev enp0s3
sudo apt install net-tools
```

`ifconfig`, `route`, `netstat` należą do net-tools, `ip` i `ss` do współczesnego zestawu iproute2. `ipconfig` to polecenie Windows. `/etc/network/interfaces` i `/etc/network/interfaces.d/` są używane przez ifupdown; NetworkManager może zarządzać tym samym lub innym interfejsem. Nie konfiguruj go równocześnie sprzecznymi metodami. Przykład statycznej konfiguracji:

```ini
auto enp0s3
iface enp0s3 inet static
address 10.0.2.168
netmask 255.255.255.0
gateway 10.0.2.2
```

```bash
/etc/init.d/networking stop
/etc/init.d/network-manager restart
/etc/init.d/networking start
```

Zmiany adresu mogą przerwać połączenie zdalne; wykonuj je z konsoli VM. Weryfikuj adres, trasę, DNS i dostępność celu osobno.

## Laboratoria

- [LNX-04-L1 — Static and Dynamic IP Configuration](../labs/lnx-04-l1.md)
- [LNX-04-L2 — System Update and Upgrade](../labs/lnx-04-l2.md)
- [LNX-04-L3 — Install and Configure Apache](../labs/lnx-04-l3.md)
- [LNX-04-L4 — Service Debugging](../labs/lnx-04-l4.md)
