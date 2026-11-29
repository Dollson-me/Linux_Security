# LNX-01-L3 — GNOME DE Installation

[← Laboratoria](index.md) · [Teoria: Introduction to Linux](../01-introduction/index.md)

## Cel
20–30 min; Debian z LNX-01-L2 i Internet. Instalacja GNOME i net-tools, poznanie GUI i ustawień terminala.

## Task 1 — Gnome and Net-Tools Installation
1. Uruchom Debiana, zaloguj się jako root.
2. Odśwież indeksy i zainstaluj metapakiet GNOME; odpowiedz `y` i Enter. Operacja może trwać 10–30 minut w zależności od łącza.
3. Zainstaluj zestaw sieciowy.
4. Uruchom ponownie system.

```bash
apt update
apt install gnome
apt install net-tools
systemctl reboot
```

## Task 2 — GUI Orientation
1. Na ekranie logowania wybierz użytkownika, wpisz hasło i Sign In.
2. Activities lub klawisz Win/Super → wyszukaj Files.
3. Ustal katalog początkowy: home użytkownika, np. `/home/johnd`, ponieważ jest to katalog jego osobistych plików.
4. Other Locations → Computer. Obejrzyj `/bin`, `/boot`, `/etc`, `/home`, `/mnt`, `/proc`, `/root`, `/sys`, `/tmp`. Niektóre pozycje są dowiązaniami.

## Task 3 — Terminal Customization
1. Activities → Terminal.
2. Edit → Preferences → Color → dark mode; zamknij okno X.
3. Sprawdź GUI, menedżer plików i ciemny terminal.

## Wynik
Po restarcie logowanie graficzne działa. W razie problemu z zależnościami sprawdź `apt update` oraz dostępne miejsce na dysku.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
