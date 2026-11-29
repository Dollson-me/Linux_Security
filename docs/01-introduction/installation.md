# Instalacja Linuxa i wirtualizacja

[← Indeks działu](index.md) · [Strona główna](../index.md)

Maszyna wirtualna (VM) uruchamia system gościa na zasobach przydzielonych przez hypervisor. W kursie używany jest Oracle VirtualBox, Debian 10.3 amd64 netinst, 4096 MB RAM (alternatywnie 2048 MB), dysk VDI dynamiczny 64 GB. Plik dynamiczny powiększa się w miarę zapisu, maksymalnie do ustawionej pojemności. ISO podłącza się jako wirtualny nośnik optyczny. Snapshot zapisuje stan VM, umożliwiając powrót po nieudanej konfiguracji; nie zastępuje niezależnego backupu.

Instalator konfiguruje język, kraj, klawiaturę, hostname, domenę, użytkowników, podział dysku, repozytorium i bootloader GRUB. Netinst wymaga dostępu do repozytorium. Instalacja bez DE uczy administracji CLI, a następnie można doinstalować GNOME.

```bash
apt update
apt install gnome
apt install net-tools
systemctl reboot
systemctl poweroff
apt install linux-headers-$(uname -r)
apt install build-essential
chmod +x VBoxLinuxAdditions.run
sh ./VBoxLinuxAdditions.run
```

`linux-headers-$(uname -r)` dopasowuje nagłówki jądra do aktualnie uruchomionej wersji; `build-essential` dostarcza narzędzia kompilacyjne. Guest Additions zapewniają integrację ekranu, myszy i schowka. W ustawieniach sieci: NAT pozwala korzystać z sieci przez hosta, Bridged Adapter dołącza VM do fizycznej sieci, Internal Network łączy VM wewnętrznie. Uwaga techniczna: w VMware odpowiednikiem Guest Additions są VMware Tools/open-vm-tools; nie należy instalować pakietu VirtualBox w gościu VMware. Stare obrazy i hasła szkoleniowe nie powinny trafić do publicznej sieci.

## Laboratoria

- [LNX-01-L1 — Distribution Research](../labs/lnx-01-l1.md)
- [LNX-01-L2 — Debian Installation](../labs/lnx-01-l2.md)
- [LNX-01-L3 — GNOME DE Installation](../labs/lnx-01-l3.md)
- [LNX-01-L4 — Graphical Apps](../labs/lnx-01-l4.md)
