# Fail2Ban, log monitoring i wykrywanie enumeracji

[← Indeks działu](index.md) · [Strona główna](../index.md)

Fail2Ban analizuje logi według filtrów i wykonuje akcję (np. czasowa blokada IP) po przekroczeniu progu. Jail wiąże filtr, backend, logpath, action, `maxretry`, `findtime` i `bantime`. Konfiguracja lokalna powinna nadpisywać domyślne pliki w `jail.local` lub `jail.d/`. `ignoreip` pozwala zdefiniować wyjątki. Nie wszystkie błędne logowania oznaczają atak, a wspólne IP/NAT może powodować blokady wielu osób.

```bash
apt install fail2ban
fail2ban-client status
fail2ban-client status sshd
systemctl restart sshd
cat logs | awk '{print $1" " $9}' | grep 404 | cut -d " " -f 1 | uniq -c > ips
cat ips | cut -d " " -f 1
```

Apache access log zapisuje m.in. adres klienta, metodę, ścieżkę, status i rozmiar odpowiedzi. W Combined Log Format pole 1 to adres, pole 9 zwykle status. 404 oznacza Not Found; seria 404 może wskazywać enumerację katalogów, ale nie jest dowodem włamania. Logi błędów w `error.log`, uwierzytelniania w `/var/log/auth.log` lub journal, pakietów w `dpkg.log`. Rotacja logów i synchronizacja zegara pomagają w analizie.

Uwaga: `uniq -c` liczy wyłącznie sąsiadujące identyczne IP; `grep 404` może dopasować inne pole. Poprawiona, dodatkowa wersja licząca dokładnie status:

```bash
awk '$9 == 404 {print $1}' logs | sort | uniq -c
```

Blokowanie powinno uwzględniać próg, przedział czasu, zaufane reverse proxy, walidację IP i możliwość cofnięcia. Analizuj wyniki przed wdrożeniem reguł.

## Laboratoria

- [LNX-08-L1 — Configure a Whitelist](../labs/lnx-08-l1.md)
- [LNX-08-L2 — Summary Exercise](../labs/lnx-08-l2.md)
- [LNX-08-L3 — Configure ModSecurity](../labs/lnx-08-l3.md)
- [LNX-08-L4 — SSL Encryption](../labs/lnx-08-l4.md)
