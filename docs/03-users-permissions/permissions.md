# Uprawnienia, własność, SUID i SGID

[← Indeks działu](index.md) · [Strona główna](../index.md)

DAC (Discretionary Access Control) sprawdza właściciela, grupę i innych użytkowników. `r=4`, `w=2`, `x=1` sumują się w każdej z trzech cyfr trybu. Dla pliku `r` pozwala czytać, `w` modyfikować treść, `x` uruchamiać. Dla katalogu `r` listuje nazwy, `w` pozwala tworzyć/usuwać wpisy, `x` umożliwia przechodzenie przez katalog i dostęp do znanych nazw. Usunięcie pliku zależy przede wszystkim od uprawnień katalogu nadrzędnego.

| Tryb | Właściciel | Grupa | Inni |
|---|---|---|---|
| 640 | rw- | r-- | --- |
| 644 | rw- | r-- | r-- |
| 755 | rwx | r-x | r-x |
| 770 | rwx | rwx | --- |
| 777 | rwx | rwx | rwx |

```bash
chmod 640 /var/log/boot.log
chmod 644 /var/log/boot.log
chown root:adm /var/log/boot.log
chown root:root /var/log/boot.log
chown jane:jane file.txt
chmod 777 file.txt
chmod 755 plik.txt
chmod 777 folder
ls -la /usr/bin/passwd
```

`chmod u+w,go-w plik` dodaje zapis właścicielowi i usuwa zapis grupie oraz innym. `chown` zmienia właściciela/grupę, `-R` działa rekurencyjnie. `umask` ogranicza tryby nowo tworzonych obiektów. `SUID` (4 w dodatkowej cyfrze) ustawia przy uruchomieniu pliku wykonywalnego efektywny UID właściciela; `SGID` (2) efektywny GID lub dziedziczenie grupy w katalogu. Sticky bit (1) ogranicza usuwanie wpisów w katalogu współdzielonym. SUID jest potrzebny np. programowi `passwd`, ale przyznany uniwersalnym narzędziom do plików może naruszyć separację kont. Należy audytować nieoczekiwane bity SUID/SGID, a nie nadawać ich przypadkowym programom.

`sudo` realizuje kontrolowane wykonanie operacji z uprawnieniami innego użytkownika. `visudo` blokuje plik przed równoczesną edycją i sprawdza składnię. Reguła `root ALL=(ALL:ALL) ALL` oznacza użytkownika root, hosty, użytkowników/grupy docelowe i dozwolone polecenia. `su` przełącza tożsamość; `su -` rozpoczyna powłokę logowania. `PATH` jest uporządkowaną listą katalogów wyszukiwania poleceń. Nie dodawaj zapisywalnych przez nieuprzywilejowanych użytkowników katalogów do PATH procesów uprzywilejowanych.

```bash
export PATH=/usr/sbin:$PATH
echo $PATH
env
visudo
sudo whoami
sudo su
```

## Laboratoria

- [LNX-03-L1 — Advanced Piping](../labs/lnx-03-l1.md)
- [LNX-03-L2 — Creating Users](../labs/lnx-03-l2.md)
- [LNX-03-L3 — Group Management](../labs/lnx-03-l3.md)
- [LNX-03-L4 — The Power of SUID](../labs/lnx-03-l4.md)
