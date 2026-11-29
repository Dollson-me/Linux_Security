# Linux Security — Knowledge Base

Samodzielna wiki techniczna: Linux, CLI, konta i uprawnienia, sieć, usługi, Bash, hardening, laboratoria i projekt. Polecenia historyczne oraz poprawki są rozróżniane. Pracuj w izolowanym homelabie.

## Start

- [Indeks wiki](docs/index.md)
- [Learning Path](LEARNING-PATH.md)
- [Wszystkie laboratoria](docs/labs/index.md)
- [Final Project](docs/projects/linux-final-project.md)
- [Command Reference](docs/reference/commands.md)
- [Original Commands](docs/reference/original-commands.md)
- [Glossary](docs/reference/glossary.md)

## Rozdziały

- [01 — Introduction to Linux](docs/01-introduction/index.md)
- [02 — CLI Fundamentals](docs/02-cli/index.md)
- [03 — Users & Permissions](docs/03-users-permissions/index.md)
- [04 — Networking & System Management](docs/04-network-system/index.md)
- [05 — Services & Hardening](docs/05-services-hardening/index.md)
- [06 — Bash Scripting](docs/06-bash/index.md)
- [07 — Host Security](docs/07-host-security/index.md)
- [08 — Network Security](docs/08-network-security/index.md)

## Laboratoria

### Introduction to Linux

- [LNX-01-L1 — Distribution Research](docs/labs/lnx-01-l1.md)
- [LNX-01-L2 — Debian Installation](docs/labs/lnx-01-l2.md)
- [LNX-01-L3 — GNOME DE Installation](docs/labs/lnx-01-l3.md)
- [LNX-01-L4 — Graphical Apps](docs/labs/lnx-01-l4.md)

### CLI Fundamentals

- [LNX-02-L1 — System Information](docs/labs/lnx-02-l1.md)
- [LNX-02-L2 — Moving Files in the File System](docs/labs/lnx-02-l2.md)
- [LNX-02-L3 — Editing Files](docs/labs/lnx-02-l3.md)
- [LNX-02-L4 — Search](docs/labs/lnx-02-l4.md)

### Users & Permissions

- [LNX-03-L1 — Advanced Piping](docs/labs/lnx-03-l1.md)
- [LNX-03-L2 — Creating Users](docs/labs/lnx-03-l2.md)
- [LNX-03-L3 — Group Management](docs/labs/lnx-03-l3.md)
- [LNX-03-L4 — The Power of SUID](docs/labs/lnx-03-l4.md)

### Networking & System Management

- [LNX-04-L1 — Static and Dynamic IP Configuration](docs/labs/lnx-04-l1.md)
- [LNX-04-L2 — System Update and Upgrade](docs/labs/lnx-04-l2.md)
- [LNX-04-L3 — Install and Configure Apache](docs/labs/lnx-04-l3.md)
- [LNX-04-L4 — Service Debugging](docs/labs/lnx-04-l4.md)

### Services & Hardening

- [LNX-05-L1 — Install and Configure SSH](docs/labs/lnx-05-l1.md)
- [LNX-05-L2 — Install and Configure Samba and FTP](docs/labs/lnx-05-l2.md)
- [LNX-05-L3 — Securing Services](docs/labs/lnx-05-l3.md)

### Bash Scripting

- [LNX-06-L1 — Basic Scripting](docs/labs/lnx-06-l1.md)
- [LNX-06-L2 — Compression and Backup](docs/labs/lnx-06-l2.md)
- [LNX-06-L3 — File Integrity Monitoring](docs/labs/lnx-06-l3.md)
- [LNX-06-L4 — Scripting for Security](docs/labs/lnx-06-l4.md)

### Host Security

- [LNX-07-L1 — Encrypt GRUB & System](docs/labs/lnx-07-l1.md)
- [LNX-07-L2 — PAM Authentication Features](docs/labs/lnx-07-l2.md)
- [LNX-07-L3 — Cron Security Vulnerability](docs/labs/lnx-07-l3.md)

### Network Security

- [LNX-08-L1 — Configure a Whitelist](docs/labs/lnx-08-l1.md)
- [LNX-08-L2 — Summary Exercise](docs/labs/lnx-08-l2.md)
- [LNX-08-L3 — Configure ModSecurity](docs/labs/lnx-08-l3.md)
- [LNX-08-L4 — SSL Encryption](docs/labs/lnx-08-l4.md)

## Programy i narzędzia

| Programy i technologie | Zastosowanie |
|---|---|
| Debian, Ubuntu, RHEL, CentOS, openSUSE | Systemy Linux i porównanie dystrybucji |
| Kali, BlackArch, Parrot, SIFT, Whonix, Tails | Środowiska bezpieczeństwa i prywatności |
| Arch, Fedora, Mint, Slackware, Pop!_OS, Raspberry Pi OS | Pozostałe dystrybucje |
| VirtualBox, Guest Additions, VMware | Wirtualizacja i integracja gościa |
| GNOME, Files, Tweaks, Firefox ESR | Środowisko desktop |
| LibreOffice Writer, Impress, Calc | Dokumenty, prezentacje, arkusze |
| Bash, sh, csh, zsh, Oh My Zsh | Powłoki |
| Nano, Vim, Gedit | Edycja tekstu |
| GNU coreutils, findutils, grep, awk, sed | Operacje na plikach i tekstach |
| APT, dpkg, YUM, Git, Gitleaks | Pakiety, wersjonowanie i kontrola sekretów |
| net-tools, iproute2, ping, traceroute, nslookup, dhclient, NetworkManager | Diagnostyka i konfiguracja sieci |
| systemd, systemctl, service, journalctl, ps, top, htop, lsof, dmesg, Logwatch | Administracja procesami i logami |
| Apache2, Nginx, OwnCloud, Nextcloud | Serwery i usługi |
| OpenSSH, PuTTY, SCP, SFTP, Telnet | Zdalny dostęp |
| VSFTPD, FileZilla, Samba, SMB, net use | Transfer i udostępnianie plików |
| Python socket, Netcat, Wireshark | Testy sieci i analiza ruchu |
| tar, gzip, gunzip, MD5, SHA-256, cron | Archiwizacja, integralność, harmonogram |
| GRUB, LUKS, PAM, cracklib-runtime, libpam-pwquality | Host security |
| SELinux, AppArmor, LinEnum | Polityki MAC i audyt |
| iptables, firewalld, pfSense, Fail2Ban | Firewall i ograniczanie prób |
| ModSecurity, OWASP CRS, OpenSSL, curl | WAF i TLS |
| CMatrix | Demonstracja instalacji pakietu |
| OverTheWire Bandit | Ćwiczenia CLI |

## Linki kursowe i dokumentacja

Adresy historyczne, mogą wymagać aktualizacji; prywatny link do paczki materiałów nie jest publikowany.

- <https://github.com/torvalds/linux>
- <http://debian.uz/debian-cd/10.3.0/amd64/iso-cd/debian-10.3.0-amd64-netinst.iso>
- <https://ubuntu.com/download/desktop>
- <https://www.kali.org/>
- <https://blackarch.org/>
- <https://www.parrotsec.org/>
- <https://www.whonix.org/>
- <https://tails.boum.org/>
- <https://itbiznes.pl/oprogramowanie/nowy-polski-gnome/>
- <https://wiki.ubuntu.com/PolonizacjaUbuntu>
- <https://ohmyz.sh/>
- <https://linux.die.net/man/>
- <https://www.astrouw.edu.pl/~jskowron/pracownia/komendy/>
- <https://pixelozaa.wordpress.com/podstawowe-komendy-linuxa/>
- <https://wiki.debian.org/SourcesList>
- <https://www.openvim.com/>
- <https://www.freecodecamp.org/news/vim-beginners-guide/>
- <https://danielmiessler.com/p/vim/>
- <https://www.linode.com/docs/guides/differences-between-grep-sed-awk/>
- <https://arstechnica.com/gadgets/2021/08/linux-bsd-command-line-101-using-awk-sed-and-grep-in-the-terminal/>
- <https://overthewire.org/wargames/bandit/>
- <https://http.kali.org/kali>
- <https://archive.kali.org/archive-key.asc>
- <https://www.pfsense.org/>
- <http://localhost>
- <http://localhost/>
- <http://localhost/fdsafasdfas>
- <https://github.com/SpiderLabs/owasp-modsecurity-crs>
- <https://github.com/coreruleset/coreruleset>
- <https://Debian/>
- <https://debian/>
- <https://github.com/rebootuser/LinEnum>
- <https://download.virtualbox.org/virtualbox/6.0.14/VirtualBox-6.0.14-133895-Win.exe>
- <https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-10.1.0-amd64-netinst.iso>
- <https://www.debian.org/>
- <https://loremipsum.io>
- <https://en.wikipedia.org/wiki/Debian>
- <https://www.computerhope.com/unix/utar.htm>
- <https://github.com/SpiderLabs/owasp-modsecurity-crs.git>

## Użycie

GitHub renderuje Markdown bez instalacji dodatkowych narzędzi. Opcjonalnie `python -m pip install mkdocs` i `mkdocs serve` w katalogu repo.
