# LNX-05-L1 — Install and Configure SSH

[← Laboratoria](index.md) · [Teoria: Services & Hardening](../05-services-hardening/index.md)

## Cel
Instalacja SSH, konfiguracja sieci i przesłanie pliku z Ubuntu do Debiana. VirtualBox, Debian, Ubuntu 20.04.

## Task 1 — Install SSH and Work with SSH and SCP
```bash
su -
apt update
apt install ssh -y
service ssh start
service ssh status
```

Oczekiwany status aktywny.

## Task 2 — Debian Network Configuration
Devices → Network → Network Settings… → Bridged Adapter → OK. W labie przywróć DHCP (plik statyczny usuwaj tylko jeśli powstał w LNX-04-L1).

```bash
rm /etc/network/interfaces.d/enp0s3
dhclient -r
dhclient
ip a
```

Sprawdź poprawny adres lokalny. Jeżeli pracujesz na publicznej lub współdzielonej sieci, odizoluj VM zamiast używać bridge.

## Task 3 — Ubuntu Installation
Utwórz VM Ubuntu 20.04 według przewodnika instalacji. W kroku 15 wybierz Try Ubuntu, nie Install Ubuntu (środowisko live). Pełny osobny przewodnik Ubuntu nie jest załączony do zestawu.

## Task 4 — File Creation and Transfer
Na Ubuntu terminal:

```bash
echo "test text" > testFile
scp testFile <user>@<ip address>:~/
```

Wstaw login i IP Debiana; zweryfikuj klucz hosta i podaj testowe hasło. Na Debianie przejdź do home, `ls`, następnie `cat testFile` — oczekiwane `test text`.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
