# Linux Security — Knowledge Base

Wiedza: Linux, CLI, konta i uprawnienia, sieć, usługi, Bash, hardening.

## Learning Path

- [Learning Path](LEARNING-PATH.md)

## Knowledge Base

- [01 — Introduction to Linux](docs/01-introduction/index.md)
- [02 — CLI Fundamentals](docs/02-cli/index.md)
- [03 — Users & Permissions](docs/03-users-permissions/index.md)
- [04 — Networking & System Management](docs/04-network-system/index.md)
- [05 — Services & Hardening](docs/05-services-hardening/index.md)
- [06 — Bash Scripting](docs/06-bash/index.md)
- [07 — Host Security](docs/07-host-security/index.md)
- [08 — Network Security](docs/08-network-security/index.md)

## [Laboratories](docs/labs/index.md)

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


## Final Project

[Final Project](docs/projects/linux-final-project.md)

## References

- [Command Reference](docs/reference/commands.md)
- [Original Commands](docs/reference/original-commands.md)
- [Glossary](docs/reference/glossary.md)
- [Protocols & Ports](docs/05-services-hardening/common-services.md)
- [Tools & Software](docs/reference/tools.md)
- [Resources](docs/reference/resources.md)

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

