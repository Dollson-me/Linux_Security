# LNX-01-L2 — Debian Installation

[← Laboratoria](index.md) · [Teoria: Introduction to Linux](../01-introduction/index.md)

## Cel i środowisko
40–45 min. Oracle VirtualBox, ISO `debian-10.3.0-amd64-netinst.iso`. Umiejętność podstawowej pracy CLI. Instalacja bez GUI.

## Zadanie — instalacja (34 kroki)
1. Uruchom VirtualBox i utwórz nową VM.
2. Nazwa `Debian`, typ Linux, wersja Debian (64-bit), Next.
3. RAM 4096 MB (2048 MB przy ograniczonych zasobach), nie więcej niż połowa pamięci hosta.
4. Create a virtual hard disk now → Create.
5. Wybierz VDI.
6. Dynamically allocated.
7. 64 GB → Create. Minimalny Debian mieści się na 8 GB, lecz kolejne ćwiczenia wymagają przestrzeni.
8. Uruchom VM dwuklikiem.
9. Wskaż ISO Debiana jako startup disk i Start. Alternatywnie Settings → Storage → Controller: IDE → napęd optyczny → plik ISO.
10. Wybierz `Install`, nie `Graphical install`.
11. English.
12. United States (w rozwiązaniu wskazano rzeczywistą lokalizację dla synchronizacji czasu i mirrorów).
13. American English.
14. Hostname `debian`.
15. Domain name pozostaw pusty.
16. Ustaw i potwierdź hasło root (w zadaniu szkoleniowym `toor`).
17. Podaj pełne imię nowego użytkownika.
18. Podaj login.
19. Ustaw i potwierdź hasło użytkownika (w zadaniu proponowane `toor`).
20. Wybierz strefę czasową.
21. Guided – use entire disk; dotyczy wyłącznie wirtualnego dysku.
22. Wybierz jedyny dostępny dysk.
23. All files in one partition.
24. Finish partitioning and write changes to disk → Yes.
25. Po skopiowaniu plików na pytanie o kolejny CD/DVD odpowiedz No.
26. Wybierz lokalizację i mirror `deb.debian.org`.
27. HTTP proxy: None/puste.
28. Package usage survey według preferencji.
29. W Software selection usuń zaznaczenie Debian desktop environment spacją.
30. Install the GRUB boot loader to the master boot record? Yes.
31. Wybierz `/dev/sda` (`ata-VBOX_HARDDISK_[Drive ID]`).
32. Continue, poczekaj na restart.
33. Na czarnym ekranie login zaloguj się zwykłym kontem, nie root.
34. Wyłącz system:

```bash
systemctl poweroff
```

## Rozwiązanie — wariant instruktorski
Pobierz VirtualBox 6.0.14 i ISO z debian.org → Getting Debian → Download an installation image → amd64. Ustaw nazwę, lokalizację, Linux i Debian (64-bit), 4096 MB, VDI dynamiczny, 64 GB. Instruktor używa konta `johnd` (John Doe), hasła `Aa123546!` i testowego hasła root `Pa$$w0rd` (wariant różny od assignment). Nie używaj tych haseł poza odizolowaną VM. W rozwiązaniu partycje ext4 i swap są tworzone przez instalator. Wybierz główne archiwum, odznacz GUI, zainstaluj GRUB, uruchom, zaloguj się, wykonaj snapshot.

## Wynik
System startuje i przyjmuje login zwykłego użytkownika. Przy błędach bootowania sprawdź dysk startowy i GRUB. Przy braku pakietów zweryfikuj Internet, mirror i wiek wydania.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
