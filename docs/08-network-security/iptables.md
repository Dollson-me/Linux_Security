# Netfilter, iptables i firewalld

[← Indeks działu](index.md) · [Strona główna](../index.md)

Netfilter w jądrze umożliwia filtrowanie pakietów, śledzenie połączeń i NAT. iptables zarządza regułami IPv4 (ip6tables dla IPv6). Tabele: filter (filtrowanie), nat (translacja), mangle (modyfikacja metadanych pakietu); istnieją też raw i security. W tabeli filter łańcuchy INPUT (do hosta), OUTPUT (z hosta), FORWARD (przekazywane). Reguły są sprawdzane kolejno; dopasowanie do kończącego celu rozstrzyga los pakietu. ACCEPT przepuszcza, DROP odrzuca bez odpowiedzi, REJECT odrzuca z odpowiedzią. Gdy nic nie pasuje, działa polityka domyślna wbudowanego łańcucha.

```bash
sudo iptables -L -n
sudo iptables -A INPUT -p tcp --dport 22 --source 192.168.1.69 -j ACCEPT
iptables -L
```

`-A` dopisuje, `-I` wstawia, `-D` usuwa, `-F` czyści reguły, `-L` listuje, `-n` nie rozwiązuje nazw, `-p` protokół, `--dport` port docelowy, `-s`/`--source` źródło, `-d` cel, `-j` akcja. Reguły bieżące mogą nie przetrwać restartu. W nowszym Linuxie iptables może działać przez backend nftables. Firewalld zarządza zaporą przez strefy, usługi i reguły runtime/permanent. `firewall-cmd --get-active-zones`, `--list-all`, `--add-service=ssh`, `--permanent`, `--reload` to typowe operacje; konfiguracja permanentna nie zmienia automatycznie aktywnej do czasu reloadu. pfSense to odrębna platforma firewall/router.

Przed zmianą reguł zachowaj dostęp przez konsolę i kopię konfiguracji. Nie czyść reguł zapory produkcyjnej dla ćwiczenia.

## Laboratoria

- [LNX-08-L1 — Configure a Whitelist](../labs/lnx-08-l1.md)
- [LNX-08-L2 — Summary Exercise](../labs/lnx-08-l2.md)
- [LNX-08-L3 — Configure ModSecurity](../labs/lnx-08-l3.md)
- [LNX-08-L4 — SSL Encryption](../labs/lnx-08-l4.md)
