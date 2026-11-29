# LNX-04-L2 — System Update and Upgrade

[← Laboratoria](index.md) · [Teoria: Networking & System Management](../04-network-system/index.md)

## Cel
Repozytoria, APT, klucz podpisu, snapshot. Historyczny eksperyment z mieszaniem Debiana i Kali; nie wykonuj na zwykłym systemie roboczym.

## Task 1 — Taking a Snapshot
Machine → Take Snapshot → `Fresh Debian Install` → opis opcjonalny → OK.

## Task 2 — Adding Kali Linux Apps
1. Wejdź na root i odśwież indeksy. Spróbuj zainstalować gitleaks; w historycznym Debianie oczekiwano braku pakietu.

```bash
su -
apt update
apt install gitleaks
nano /etc/apt/sources.list.d/kali.list
```

2. Dodaj historyczny wpis:

```text
deb https://http.kali.org/kali kali-rolling main non-free contrib
```

3. Zapisz, wykonaj `apt update`. W środowisku kursowym błąd braku klucza publicznego. W home root pobierz klucz i zaimportuj (polecenia historyczne).

```bash
apt update
cd
wget 'https://archive.kali.org/archive-key.asc'
apt-key add archive-key.asc
apt update
apt install gitleaks -y
```

Po poprawnym imporcie oczekiwano `OK`; ewentualne restarty usług zatwierdzał instruktor. Dziś wersje pakietów i kluczy mogą być inne. Nie wyłączaj weryfikacji podpisów, nie mieszaj dystrybucji na hostach produkcyjnych.

## Task 3 — Revert to the Snapshot
X → Power off the machine → Restore current snapshot → OK. Uruchom i potwierdź powrót do Fresh Debian Install. Nie zostawiaj obcego repozytorium w Debianie. `apt-key` jest historycznym narzędziem; do nowej konfiguracji należy użyć dokumentacji danej dystrybucji i dedykowanego keyringu.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
