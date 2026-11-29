# LNX-08-L1 — Configure a Whitelist

[← Laboratoria](index.md) · [Teoria: Network Security](../08-network-security/index.md)

## Cel
20–25 min. Iptables: blokada SSH, allowlista klienta; Debian, Windows, PuTTY.

## Task 1 — Block SSH Connection Using Iptables
1. Debian: root, `service ssh status`; jeśli nieaktywny, `service ssh start`. Zweryfikuj sieć (oryginalnie bridge). PuTTY w Windows → IP, SSH, Open → weryfikacja klucza → testowy użytkownik `johnd`.
2. Debian: `netstat | grep ssh`, sprawdź IP klienta i ESTABLISHED. W razie braku netstat: `apt install net-tools`.
3. Zamknij PuTTY, z konsoli VM ustaw regułę dla portu 22. Ponowna próba: Connection timed out.

```bash
iptables -A INPUT -p tcp --dport 22 -j DROP
iptables -L
```

4. W izolowanym labie z pustą początkową konfiguracją ćwiczenie czyści INPUT poleceniem `iptables -F INPUT`. Uwaga: na prawdziwym hoście to usuwa wszystkie reguły w łańcuchu, dlatego nie stosuj poza snapshotem; cofnij konkretną dodaną regułę.

## Task 2 — Allow List a Client IP for SSH Connection
1. W Windows `ipconfig` → odczytaj IP.
2. Dodaj allowlist przed DROP. Podstaw IP klienta, sprawdź kolejność.

```bash
iptables -A INPUT -p tcp --dport 22 --source <client IP> -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -j DROP
iptables -L
```

3. PuTTY z dozwolonego klienta powinno połączyć się, inny klient nie. Jeżeli wcześniejszy DROP pozostał w tabeli, dopisany ACCEPT nie zadziała. Sprawdź też port 4567, jeśli zachowano zmianę z wcześniejszego ćwiczenia. Polecenia nie obejmują IPv6.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
