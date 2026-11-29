# LNX-01-L4 — Graphical Apps

[← Laboratoria](index.md) · [Teoria: Introduction to Linux](../01-introduction/index.md)

## Cel i środowisko
15–20 min w instrukcji (slajd 20–30 min). VirtualBox, Debian z GNOME, porównanie GUI z Windows.

## Task 1 — Guest Addition
1. Terminal → `su root`, hasło szkoleniowe root.
2. Zainstaluj nagłówki jądra i build-essential, potwierdzając Y.

```bash
su root
apt install linux-headers-$(uname -r)
apt install build-essential
```

3. Zamknij terminal; Devices → Insert Guest Additions CD Image → Cancel na pytanie o automatyczne uruchomienie.
4. Files → `VBox_GAs_6.1.10` (wariant nazwy nośnika zależy od wersji). Skopiuj wszystkie pliki i katalogi.
5. Documents → nowy folder `Guest Addition` → wklej pliki. Prawy przycisk na pustym miejscu → Open in Terminal.
6. Wykonaj:

```bash
su root
chmod +x VBoxLinuxAdditions.run
sh ./VBoxLinuxAdditions.run
systemctl reboot
```

7. Zaloguj się zwykłym użytkownikiem. Rozszerz okno VirtualBox i sprawdź dopasowanie rozdzielczości.

## Task 2 — Common Programs
Activities → dziewięć kropek. Otwórz Firefox ESR, porównaj menu z Firefox w Windows. Znajdź LibreOffice: Writer ↔ Word, Impress ↔ PowerPoint, Calc ↔ Excel. Odszukaj edytor tekstu (odpowiednik Notepad) i Settings; osobne narzędzie Tweaks odpowiada za dodatkową personalizację. Settings → Background → Background i wybierz nową tapetę. Porównaj interfejsy i możliwości aplikacji.

## Uwaga techniczna
W VMware użyj open-vm-tools / open-vm-tools-desktop, a nie VirtualBox Guest Additions. Jeśli nagłówki nie pasują, sprawdź `uname -r` i repozytorium. Instalacja starego ISO może wymagać archiwalnych repozytoriów.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
