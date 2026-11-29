# Command Reference

[← Referencje](index.md)

[Oryginalne zapisy poleceń i skryptów zajęciowych](original-commands.md) zachowują parametry i błędy. Poniższy indeks ułatwia znalezienie znaczenia i zastosowania. Przykłady z `<...>` są schematami wymagającymi podstawienia; nie wklejaj ich bez zmian do powłoki.

| Polecenie | Znaczenie / opcje | Teoria |
|---|---|---|
| `whoami`, `who`, `pwd`, `uname -s/-r/-a`, `ps` | Użytkownik, sesje, katalog, system, procesy | [Shell](../02-cli/shells-system-awareness.md) |
| `man`, `whatis`, `which`, `whereis` | Manual, krótki opis, ścieżki binarek i dokumentacji | [Shell](../02-cli/shells-system-awareness.md) |
| `cd`, `ls -l/-a/-h/-R` | Nawigacja i metadane | [Pliki](../02-cli/file-system-structure.md) |
| `touch`, `mkdir`, `cp -r`, `mv`, `rm -r/-f`, `rmdir` | Operacje na plikach/katalogach | [Operacje](../02-cli/files-directories.md) |
| `cat`, `echo`, `nano`, `vi`, `gedit` | Odczyt, zapis, edycja | [Strumienie](../02-cli/data-streams-editors.md) |
| `find -name/-type/-maxdepth`, `locate`, `grep -i/-v/-c/-l/-n/-r/-w`, `history` | Wyszukiwanie i historia | [Search](../02-cli/find-locate.md) |
| `awk -F`, `sed`, `head -n`, `tail -n`, `sort`, `cut -f/-d`, `uniq -c`, `wc -l`, `more`, `less` | Przetwarzanie tekstu | [Potoki](../03-users-permissions/piping-redirection.md) |
| `adduser`, `useradd`, `passwd`, `deluser`, `userdel`, `groupadd`, `groupdel`, `usermod -aG`, `groups`, `id`, `gpasswd -d` | Konta i grupy | [Użytkownicy](../03-users-permissions/users.md) |
| `chmod`, `chown -R`, `umask`, `visudo`, `su -`, `sudo`, `env`, `export` | Prawa i środowisko | [Permissions](../03-users-permissions/permissions.md) |
| `ping -c`, `traceroute`, `ifconfig`, `ip a`, `ip route`, `dhclient -r`, `nslookup` | Sieć | [Networking](../04-network-system/network-configuration.md) |
| `apt update/upgrade/install/purge`, `apt-key`, `wget` | Pakiety i repozytoria | [APT](../04-network-system/apt-packages.md) |
| `systemctl`, `service`, `journalctl`, `dmesg`, `lsof -i`, `netstat -tulpn`, `ss`, `top`, `htop` | Usługi i procesy | [Serwery](../04-network-system/apache.md) |
| `ssh -p`, `scp -P/-p/-r/-v/-S/-l`, `sftp` | Bezpieczny terminal i pliki | [SSH](../05-services-hardening/ssh-scp.md) |
| `ftp`, `put`, `get`, `lcd`, `delete`, `bye`, `smbpasswd -a`, `net use` | FTP i SMB | [FTP](../05-services-hardening/ftp.md), [Samba](../05-services-hardening/samba.md) |
| `read`, `echo`, `date`, `sleep`, `bash -n`, `diff` | Skrypty | [Bash](../06-bash/bash-introduction.md) |
| `tar -c/-x/-t/-r/-z/-v/-f`, `gzip`, `gunzip -k`, `zcat` | Archiwa | [Backup](../06-bash/archives-backups.md) |
| `md5sum`, `sha256sum`, `cmp --silent`, `crontab -e/-l` | Integralność i harmonogram | [FIM](../06-bash/file-integrity.md) |
| `mount`, `umount`, `lsblk`, `grub-mkpasswd-pbkdf2`, `update-grub` | Dyski i boot | [Boot](../07-host-security/boot-protection.md) |
| `iptables -A/-L/-F/-D`, `firewall-cmd`, `fail2ban-client` | Firewall i blokady | [iptables](../08-network-security/iptables.md), [Fail2Ban](../08-network-security/fail2ban.md) |
| `curl -v`, `nc`, `apache2ctl configtest`, `a2enmod`, `a2ensite`, `a2enconf`, `openssl req` | WWW, WAF, TLS | [Apache](../08-network-security/secure-apache.md), [TLS](../08-network-security/ssl-tls.md) |

## Błędy w zapisie poleceń i pojęć — notatnik Komendy Linux

| Zapis historyczny | Objaśnienie techniczne |
|---|---|
| `wc-l` | `wc -l` |
| `gerp [słowo do wyszukania][plik w którym szukamy]` | `grep WZORZEC PLIK` |
| `awk '(print $6 $8)'` | `awk '{print $6, $8}'` — pola w rekordzie, nie linie |
| `cat access_log \| awk` | Brak programu AWK; np. `awk '{print $1}' access_log` |
| `at sorted_local_users.txt \| grep -v root` | `cat sorted_local_users.txt \| grep -v root` |
| `scp root@10.10.10.12:/home/johnd/file.txt/root` | Brak osobnego argumentu docelowego; `scp root@10.10.10.12:/home/johnd/file.txt /root/` (jeśli masz właściwe prawa) |
| `ipconfig - nowsze` | `ipconfig` to Windows; w Linuxie `ip` |
| `ip route add via dev` | Niekompletna składnia; `ip route add SIEĆ via BRAMA dev INTERFEJS` |
| `vim /etc/network/interfaces.` | Rzeczywista ścieżka `/etc/network/interfaces`, bez kropki |
| `APACHE na porcie 88 szyfrowany` | Domyślnie HTTP 80, HTTPS 443; sam port nie szyfruje |
| `servicectl <service_name> - enable services` | `systemctl enable <service_name>` |
| `service <service_name> status === journalctl` | Status jednostki i dziennik to różne operacje |
| `//` | Operator po porażce to `\|\|` |
| `-eg` | `-eq` |
| `<>` | Porównanie napisów `<` i `>` w odpowiednim kontekście `[[ ... ]]`; nie operator `<>` |
| `elif ... trzeba zakończyć else` | `else` opcjonalne, całość kończy `fi` |
| `do - blok ... pętli if` | `do` dotyczy pętli; `if` używa `then` |
| `$? - przechowuje nasz ostatni błąd` | Status ostatniego polecenia, również 0 przy sukcesie |
