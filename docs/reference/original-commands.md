# Original Command Reference

[← Referencje](index.md)

Polecenia zajęciowe zachowują zapis tekstowy, w tym powtórzenia, literówki, niekompletne składnie, linki Markdown i historyczne opcje. Nie są jednym skryptem do wykonania. Ścieżki konfiguracyjne pokazane bez polecenia są nazwami plików.

## Instalacja i CLI

[Objaśnienia](../01-introduction/installation.md)

```text
Systemctl poweroff
apt update
chmod +x VBoxLinuxAdditions.run
sh ./VBoxLinuxAdditions.run
apt install htop
apt update
apt install Linux-headers-$(uname-r)
apt install gedit
```

## Tekst, filtry i potoki

[Objaśnienia](../03-users-permissions/piping-redirection.md)

```text
find / -name *.sh 2>/dev/null
grep -in Fire /var/log/dpkg.log --color
cat /etc/passwd | head -n3 | tail -n 1
cat /etc/passwd | cut -f 1 -d ':' > users
more /var/log/dpkg.log
less /var/log/dpkg.log
cat local_users.txt | sort > sorted_local_users.txt
cat sorted_local_users.txt | grep -v root
```

## Użytkownicy, grupy, sudo i PATH

[Objaśnienia](../03-users-permissions/permissions.md)

```text
export PATH=/usr/sbin:$PATH
vim /etc/quality/pwquality.conf
for i in {5..7}; do deluser tempuser$i;done
chown root:adm /var/log/boot.log
usermod -aG adm piotr
export PATH=/usr/sbin:$PATH
usermod -aG adm piotr
chmod 640 /var/log/boot.log
chmod 644 /var/log/boot.log
chown root:root /var/log/boot.log
gpasswd
gpasswd
gpasswd -d piotr adm
ls -la /usr/bin/passwd
env
/home/[nazwa uzytkownika]/.bashrc
visudo
apt purge sudo
apt install sudo
sudo whoami
usermod -a -G sudo piotr
groups
export PATH=/usr/sbin:$PATH
sudo su
apt install firefox
```

## Sieć i APT

[Objaśnienia](../04-network-system/network-configuration.md)

```text
/etc/init.d/networking stop
/etc/init.d/networking start
sudo ip addr del 10.0.2.15/24 dev enp0s3
sudo apt install net-tools
sudo apt update
sudo apt upgrade
deb [https://http.kali.org/kali](https://http.kali.org/kali) kali-rolling main non-free contrib
wget [https://archive.kali.org/archive-key.asc](https://archive.kali.org/archive-key.asc)
sudo apt-key add archive-key.asc
sudo rm kali.list
sudo apt update
```

## Serwery WWW

[Objaśnienia](../04-network-system/apache.md)

```text
sudo apt install apache2
systemctl status apache2
sudo vim ports.conf
sudo systemctl restart apache2
sudo apt install nginx
sudo netstat -tulpn
```

## SSH, SCP, Samba, FTP

[Objaśnienia](../05-services-hardening/ssh-scp.md)

```text
cat /etc/ssh/ssh_config
sudo apt install openssh-server
sudo netstat -tulpn
echo "testowy plik" > plikzubuntu.txt
scp ./plikzubuntu.txt [username]@[ip debiana]:/home/[user]/Desktop
sudo apt install samba
systemctl restart samba
net use
net use  \\192.168.1.68\tempuser /d
sudo apt install vsftpd
/etc/vsftpd.conf
systemctl restart vsftpd.service
ftp 192.168.1.68
put pliktubuntu.txt
delete plikzubuntu.txt
fail2ban
systemctl restart sshd
ssh Piotr@192.168.1.68 -p 4843
/etc/vsftpd.conf
listen_port=201
apt update && apt upgrade
```

## Bash i backup

[Objaśnienia](../06-bash/archives-backups.md)

```text
ping -c 1 192.168.1.69 | grep "bytes from" |cut -f 4 -d " " | sed 's/://g'
chmod +x ping_sweep.sh
./ping_sweep.sh
date '+%Y-%m-%d'
date '+%d-%m-%Y'
{ date '+%Y-%m-%d' }
chmod +x backup.sh
chmod +x backup.sh
```

## GRUB i PAM

[Objaśnienia](../07-host-security/pam.md)

```text
00_header
/etc/grub.d/00_header
set superusers="admin"
password_pbkdf2 admin
sudo update-grub
sudo apt install cracklib-runtime
sudo apt install libpam-pwquality
sudo apt update
sudo vim /etc/pam.d/common-password
echo "piotr" > /etc/ssh/sshd.allow
vim /etc./pam.d./sshd
vim /etc/pam.d/sshd
systemctl start ssh
sudo systemctl restart ssh
```

## Cron i bezpieczeństwo hosta

[Objaśnienia](../07-host-security/selinux-apparmor.md)

```text
crontab -e
crontab -e
crontab -l
nc -nlvp 9001
sudo sysctl fs.protected_regular=1
```

## Zapora i logi

[Objaśnienia](../08-network-security/fail2ban.md)

```text
sudo iptables -L -n
sudo iptables -A INPUT -p tcp --dport 22 --source 192.168.1.69 -j ACCEPT
cat logs | awk '{print $1" " $9}' | grep 404 | cut -d " " -f 1 | uniq -c > ips
cat ips | cut -d " " -f 1
```

## Apache, ModSecurity i TLS

[Objaśnienia](../08-network-security/secure-apache.md)

```text
curl -v [http://localhost](http://localhost/)
sudo vim /etc/apache2/conf-available/security.conf
sudo apt install libapache2-mod-security2
/etc/init.d/apache2 force-reload
mv modsecurity.conf-recommended modsecurity.conf
sudo mv modsecurity-crs/ modsecurity-crs_bak
sudo apt install git
git clone [https://github.com/SpiderLabs/owasp-modsecurity-crs](https://github.com/SpiderLabs/owasp-modsecurity-crs)
sudo mv owasp-modsecurity-crs/ modsecurity-crs
sudo mv crs-setup.conf.example crs-setup.conf
cd /etc/apache2/mods-enabled
sudo vim security2.conf
IncludeOptional /usr/share/modsecurity-crs/*.conf
IncludeOptional /usr/share/modsurity-crs/rules/*.conf
IncludeOptional /usr/share/modsecurity-crs/rules/*.conf
sudo vim /etc/apache2/sites-available/default-ssl.conf
SSLCertificateFile      /etc/ssl/certs/apache_selfsigned.crt
SSLCertificateKeyFile   /etc/ssl/private/apache_selfsigned.key
sudo vim /etc/apache2/sites-available/000-default.conf
Redirect "/" "[https://Debian/](https://debian/)"
sudo a2enmod ssl
sudo a2enmod headers
sudo a2ensite default-ssl
```

## Python — odczyt bannera portu

Kod z zajęć; zmieniono jedynie niewidoczne spacje NBSP na spacje ASCII i odstępy między liniami. Testuj wyłącznie własny host laboratoryjny.

```python
import socket
socket.setdefaulttimeout(4)
target = input("Enter the IP address of the target: ")
while True:
    try:
        sock = socket.socket()
        port = input("Enter port to scan: ")
        try:
            val = int(port)
            print(val)
        except:
            print("You have to choose number or exit")
            continue
        finally:
            if "exit" in port:
                break
        sock.connect((target, int(port)))
        ret = (sock.recv(16000).decode()).replace("\n","")
        print("For port: {} Service is: {}".format(port, ret))
        sock.close()
    except:
        print("Port {} is closed".format(port))
```

**Uwagi:** timeout po odebraniu połączenia nie dowodzi zamkniętego portu; część usług nie wysyła bannera bez żądania. `except:` maskuje różne błędy. `exit` w `finally` kończy pętlę.

## Backup z zajęć

[Przebieg i uwagi](../labs/lnx-06-l2.md)

```bash
#!/bin/bash

# To jest skrypt backupujacy katalog /home/piotr/Desktop do katalogu /tmp
#Co chcemy backupowac
backup_path="/home/piotr/Desktop"


# Gdzie chcemy zapisac backup
dest_path="/tmp"


# pozyskanie aktualnej daty
data=$(date '+%d-%m-%Y')

# tworzenie nazwy pliku z backupem
filename=${data}_backup

echo "Rozpoczynamy proces backupu"
sleep 3

tar -czvf $dest_path/$filename $backup_path

echo "Zakonczono tworzenie backupu"
```

## Kontrola integralności

[Przebieg i uwagi](../labs/lnx-06-l3.md)

```bash
#!/bin/bash
#
file=/var/www/html/index.html
hashpath=/tmp/wwwhash
temppath=/tmp/temphash
# Stworz hash tymczasowy pliku index.html
echo "Tworze hash z pliku index.html"
md5sum $file > $temppath
sleep 2
# Sprawdz czy dwa hashe temppath oraz hashpath sa takie same?
#
#
#
echo "Porownuje ze soba oryginalny hash z nowostworzonym"
sleep 2
status="$(cmp --silent $hashpath $temppath; echo $?)"
if [[ $status -ne 0 ]]; then
        echo "Hashe sie nie zgadzaja!"
else
        echo "Hashe sie zgadzaja!" 
fi
```

## Skrypt crona

[Przebieg i uwagi](../labs/lnx-07-l3.md)

```bash
#!/bin/bash
me=$(whoami)
echo "It works as $me" > /tmp/crontabout.txt
```

## Korekty techniczne — nie zastępują zapisów powyżej

| Zapis | Poprawka / interpretacja |
|---|---|
| `Systemctl poweroff` | `systemctl poweroff` — nazwa binarki małą literą |
| `apt install Linux-headers-$(uname-r)` | `apt install linux-headers-$(uname -r)` |
| `vim /etc/quality/pwquality.conf` | Typowa ścieżka `/etc/security/pwquality.conf` |
| `vim /etc./pam.d./sshd` | `vim /etc/pam.d/sshd` |
| `systemctl restart samba` | Dla serwera plików Debiana zwykle `systemctl restart smbd` |
| `put pliktubuntu.txt` / `delete plikzubuntu.txt` | Nazwy muszą się zgadzać z rzeczywistym plikiem |
| `{ date '+%Y-%m-%d' }` | Podstawienie: `$(date '+%Y-%m-%d')`; grupa komend wymaga terminatora |
| `password_pbkdf2 admin` | Wymaga hasha PBKDF2 jako argumentu |
| `IncludeOptional /usr/share/modsurity-crs/rules/*.conf` | `modsecurity-crs`, nie `modsurity-crs` |
| `apache_selfsigned.key` | Nazwa różni się od `apache-selfsigned.key` w LNX-08-L4 |
| Markdownowe linki w poleceniu | Użyj rzeczywistego URL, nie składni `[tekst](URL)` |

## Dodatkowy rejestr przykładów — Komendy Linux

Poniższe zapisy zachowują oryginalną pisownię. Niektóre mają błędy składniowe lub są jedynie schematami; ich korekty są w [Command Reference](commands.md). Są to niezależne przykłady, nie skrypt do uruchomienia jako całość.

### CLI, nawigacja, wyszukiwanie

```text
whoami
pwd
uname
-a
-r
cd
ls
-l
-a
-la
-h
man
--help
whatis
find
whereis
which
2>/dev/null
touch
mkdir
for i in {1..10}; do mkdir folder_$i; done
mkdir folder{11..20}
rm ./pliktekstowy
-r
-rf
rmdir
cp
mv
cat
echo
!!
history
wc-l
gerp [słowo do wyszukania][plik w którym szukamy]
-i
-v
-c
-l
-n
-r
awk '(polecenie awk)' access log
awk '(print $6 $8)'
-F ':'
cat access_log | awk
cat /etc/passwd | head -n 3 | tail -n 1
cat /etc/passwd | cut -f 1 -d ':' > users
cat local_users.txt | sort > sorted_local_users.txt
at sorted_local_users.txt | grep -v root
```

### Konta i administracja

```text
export PATH=/usr/sbin:$PATH
echo $PATH
adduser tempuser
useradd
adduser
deluser
userdel
groupadd
groupdel <group_name>
usermod -aG sudo Ola
chmod 777 file.txt
chown jane:jane file.txt
env
vim /home/luke/.bashrc
visudo
root ALL=(ALL:ALL) ALL
```

### SSH, sieć, APT i usługi

```text
SSH [options]
scp file.txt root@10.10.10.12:/home/johnd
scp root@10.10.10.12:/home/johnd/file.txt/root
traceroute 8.8.8.8
ifconfig
ipconfig
ip a
dhclient
ifconfig <ip_address> netmask
vim /etc/network/interfaces.
route
ip route add via dev
sudo vim enp0s3
auto enp0s3
iface enp0s3 inet static
address 10.0.2.168
netmask 255.255.255.0
gateway 10.0.2.2
sudo ip addr del 10.0.2.15/24 dev enp0s3
nslookup
cat /etc/resolv.conf
netstat -tulpn
ss
lsof
apt update
apt upgrade
service <service_name> start/stop/restart
servicectl <service_name>
service <service_name> status
journalctl
ps
top
htop
/etc/apache2$ sudo vim ports.conf
sudo systemctl restart apache2
logwatch
dmesg
iptables
named
sendmail
ntpd
scp ./plikzubuntu.txt [username]@[ip debiana]:/home/[user]/Desktop
SSH [options]
ftp
append/bye/cd/cdup/close/delete/get/put
smb.conf
/etc/vsftpd.conf
allow_writeable_chroot=YES
ftp> lcd /home/piotr/Desktop
```

### Bash

```text
cat passwd | sed 's/piotr/marek/g'
~/.bashrc
read
echo
echo $WHO_AM_I; echo $list
ip a;whoami
&&
//
=
!=
-lt
-gt
-eg
<>
if
then
else
elif
do
while
$?
$diff file1 file2
```

`$diff` w ostatnim zapisie nie jest prawidłowym poleceniem: jeśli `$` oznacza znak zachęty, polecenie to `diff file1 file2`. `-eg` i `//` są literówkami; poprawki w indeksie. W zapisie ze znakiem `$` po `/etc/apache2` przedstawiono prompt, nie argument `sudo`.
