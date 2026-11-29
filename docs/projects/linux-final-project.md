# Linux Fundamentals — Final Project

[← Projekty](index.md) · [Komendy](../reference/commands.md)

Projekt wykonano na Kali Linux, a część klientów działała w Windows i na urządzeniu mobilnym. Obejmuje 12 części praktycznych i 9 pytań teoretycznych. Poniżej rozdzielono obserwowane wyniki od dodatkowych procedur weryfikacyjnych; nie każda komenda ze zrzutów została potwierdzona.

## Part 1 — Basic Commands

Praca w `/home/luke/Desktop`, katalogi `fol1`, `fol2`, `fol3`, pliki `plik1`, `plik2`, `plik3`. Nawigacja, tworzenie, kopiowanie i przenoszenie. Na potwierdzonym ekranie terminala w `fol2`:

```bash
cd fol2/
ls
mv plik1 plik2 plik3 /home/luke/Desktop/fol1/
ls
cd ..
cd fol1/
ls
rm *
ls
```

Wynik: przed `mv` w fol2 są trzy pliki; po przeniesieniu fol2 jest pusty. W fol1 znajdują się trzy pliki; zsh pyta o potwierdzenie usunięcia wszystkich trzech, następnie katalog jest pusty. Nie wykonuj `rm *` w innym katalogu. `cd /` przechodzi do korzenia, `cd ..` do rodzica, `cd .` nie zmienia lokalizacji, `cd ~` do home, `cd -` do poprzedniego katalogu. Sama `/` jest korzeniem, nie poleceniem.

## Part 2 — The Find Command

Oryginalny zapis: `Sudo touch /(directory)/test_plik`. To zapis z placeholderem, nie działająca komenda: Linux rozróżnia wielkość liter, a `(directory)` należy zastąpić konkretnym katalogiem. W projekcie pliki testowe znajdują się m.in. w `/media`, `/usr/sbin`, `/usr/bin`, `/usr/lib`, `/usr`, `/home`, `/dev`, `/run`, `/var`, `/srv`, `/mnt`, `/boot`, `/tmp`, `/etc`, `/opt`, `/root`.

```bash
sudo find / -name test_plik
```

Wynik obejmuje wymienione pliki oraz `find: '/run/user/1000/gvfs': Permission denied`. Odmowa przy GVFS może wystąpić nawet dla root; nie jest dowodem błędu składni. Do nowych testów użyj własnego katalogu, nie twórz plików w katalogach systemowych.

```bash
cd /
ls -d [0-9][0-9][0-9]*
cd /
ls | grep -E '^[0-9]{3}'
ls -la | grep -E '^[0-9]{3}'
find . -maxdepth 1 -type f -name '[0-9][0-9][0-9]*'
```

Pierwsze polecenie daje `No such file or directory`, gdy brak dopasowań. `ls -la` wypisuje przed nazwą prawa i metadane, więc wzorzec z `^` nie sprawdza pierwszych znaków nazwy. `find -maxdepth 1 -type f` obejmuje zwykłe pliki w aktualnym katalogu, nie katalogi. Dodatkowy poprawiony przykład dla obu typów: `find . -maxdepth 1 -name '[0-9][0-9][0-9]*'`.

## Part 3 — User & Group Management

Projekt pokazuje konta `mordini`, `mordziaty` oraz `new_mordini`, katalogi domowe, wpisy passwd i członkostwo w sudo. Wpisy obserwowane: `luke` UID/GID 1000, shell zsh; `mordini` UID/GID 1001, shell bash; `mordziaty` UID/GID 1002, shell sh.

```bash
cd home/
cd /home
ls
su mordini
mkdir biznes_dir
sudo mkdir biznes_dir
```

Pierwsze `cd home/` z `/home/luke` kończy się błędem nieistniejącej ścieżki; `cd /home` działa. `mkdir biznes_dir` w `/home` jako mordini daje Permission denied, a `sudo mkdir biznes_dir` — `mordini is not in the sudoers file`. To oczekiwane ograniczenia. Z uprawnionej sesji root projekt następnie wykonuje:

```bash
useradd -m new_mordini && usermod -aG sudo new_mordini
ls
usermod -aG sudo mordini
```

`-m` tworzy home, `-aG` dopisuje grupę sudo. Sprawdź `id mordini` w nowej sesji. Nadanie sudo powinno wynikać z uprawnień użytkownika, nie być domyślną naprawą błędu mkdir. Jeśli celem jest prywatny folder, właściwy katalog to home użytkownika.

## Part 4 — Permissions

W `fol3` utworzono `file1.txt` i `file2.txt`. Oryginalna nieudana i poprawiona próba:

```bash
cd Desktop/
ls
cd fol3/
touch file1.txt file2.txt
chmod -R u+w,go-w
chmod -R u+w,go-w .
```

Pierwszy chmod: `chmod: missing operand after 'u+w,go-w'`. Drugi zawiera argument `.` (bieżący katalog). `-R` działa na cały podkatalog; `u+w` dodaje zapis właścicielowi, `go-w` odbiera grupie i pozostałym. Nie zmienia automatycznie pozostałych bitów. Zweryfikuj `ls -l` i `stat`; gdy zmiana dotyczy tylko dwóch plików, przekaż ich nazwy zamiast `-R .`.

## Part 5 — Alias

Zrzuty pokazują edycję konfiguracji Bash, przejście `su - mordini` i `nano ~/.bashrc`. Alias upraszcza wywołanie poleceń, nie zwiększa praw. Użytkownik `luke` ma zsh, a `mordini` bash, dlatego właściwy plik startowy zależy od powłoki.

```bash
su - mordini
nano ~/.bashrc
```

Dodatkowy przykład: `alias ll='ls -la'`, `source ~/.bashrc`, `type ll`. Nie potwierdzono dokładnej treści wszystkich aliasów ze zrzutów, więc nie przypisuję tego przykładu projektowi jako rzeczywistego wpisu.

## Part 6 — System Update and APT Usage

Projekt pokazuje Kali rolling, odświeżanie pakietów, edycję `/etc/apt/sources.list`, instalację CMatrix i wypis programu w terminalu. Oryginalna konfiguracja widoczna na zrzucie zawiera `deb http://http.kali.org/kali kali-rolling main contrib non-free non-free-firmware`.

```bash
sudo nano /etc/apt/sources.list
apt update
apt upgrade
apt install cmatrix
cmatrix
```

Weryfikacja: sprawdź stan pakietu i kod wyjścia, przerwij CMatrix Ctrl+C. To lista operacji zrekonstruowana z widocznych etapów; nie zweryfikowano każdego argumentu z obrazów.

## Part 7 — Ifconfig and Address Settings

Na zrzucie końcowym aktywny interfejs to `eth0`, IPv4 192.168.1.148, maska 255.255.255.0, broadcast 192.168.1.255, loopback 127.0.0.1. W projekcie edytowano plik o nazwie `enp0s3`, choć wyświetlany interfejs to `eth0`.

```bash
sudo vim enp0s3
ifconfig | grep -E 'inet |netmask ' > ip.log
cat ip.log
ifconfig
```

Wynik `ip.log`: linia `inet 192.168.1.148 netmask 255.255.255.0 broadcast 192.168.1.255` i linia `inet 127.0.0.1 netmask 255.0.0.0`. Samo `vim enp0s3` w `/home/luke` nie dowodzi konfiguracji interfejsu; potrzebna jest właściwa ścieżka i narzędzie faktycznie zarządzające siecią. Dodatkowa weryfikacja `ip a`, `ip route`.

## Part 8 — Remote Control and Telnet Services

Projekt pokazuje zdalny terminal i transfer/operacje na plikach. Telnet nie szyfruje sesji; jego domyślny port TCP 23. Używaj wyłącznie izolowanej VM i fikcyjnego konta. Nie potwierdzono dokładnych komend instalacji i wszystkich wyników z małych zrzutów terminala. Dodatkowa kontrola na własnym serwerze: `ss -lntp` i porównanie dostępności portu z klienta. Produkcyjnie SSH.

## Part 9 — SSH Connection

Projekt pokazuje PuTTY (port 22), połączenie z hostem Kali `192.168.1.148`, ostrzeżenie o kluczu hosta, także klient graficzny z transferem plików oraz aplikację mobilną. Celem jest zdalne logowanie z różnego urządzenia i bezpieczna komunikacja. Dodatkowe polecenia weryfikacyjne, nie dosłowny zapis ekranu:

```bash
sudo apt install openssh-server
sudo systemctl status ssh
ssh luke@192.168.1.148
```

Weryfikuj fingerprint hosta, użyj testowego konta, a po zalogowaniu `whoami` i `pwd`. `sshd_config` należy modyfikować tylko w razie potrzeby dostosowania polityki; nie jest to konieczny warunek każdego uruchomienia SSH.

## Part 10 — Apache Webserver

Na ekranie widać `/var/www/html`, edycję `index.html` oraz stronę Apache2 Debian Default Page. Sam ekran domyślnej strony potwierdza odpowiedź serwera, nie dowodzi zmiany treści ani TLS. Dodatkowe kroki kontroli:

```bash
cd /var/www/html
ls
sudo systemctl status apache2
curl -I http://localhost/
```

## Part 11 — VSFTPD

Projekt pokazuje konfigurację VSFTPD, klient FTP w Windows i przechwycony ruch w Wireshark. Obserwacja: zwykły FTP przesyła login i hasło bez szyfrowania; dlatego zalecane SFTP lub FTPS (w opisie projektu literówka FPTS). Zachowano wniosek, nie dane logowania widoczne na obrazie. Dodatkowa kontrola: `systemctl status vsftpd` i test transferu własnego pliku zgodnie z [LNX-05-L2](../labs/lnx-05-l2.md). Nie ujawniaj rzeczywistych poświadczeń ani przechwyconej sesji.

## Part 12 — Gzip

Potwierdzone polecenia z terminala:

```bash
gunzip -k /usr/share/info/screen.info-5.gz
sudo su
gunzip -k /usr/share/info/screen.info-5.gz
touch plik1.txt plik2.txt plik3.txt plik4.txt
tar -cvr pliki.tar plik1.txt plik2.txt plik3.txt plik4.txt
tar -cvr pliki.tar plik1.txt plik2.txt plik3.txt plik4.txt
tar -rvf pliki.tar plik1.txt plik2.txt plik3.txt plik4.txt
gzip pliki.tar
zcat pliki.tar.gz
```

Wyniki: zwykły użytkownik otrzymuje `Permission denied` przy gunzip w `/usr/share/info/`; po przejściu na root operacja nie pokazuje tego błędu. `-k` zachowuje wejściowy plik. Dwie próby `tar -cvr` kończą się błędem `You may not specify more than one '-Acdtrux', '--delete' or '--test-label' option`. Przy `tar -rvf` wypisano cztery pliki. `gzip` tworzy `.gz`; `zcat` wypisuje surową strukturę tar z nagłówkami `ustar`, a nie czytelną listę.

### Poprawna procedura od początku (dodatkowy wariant)

```bash
mkdir -p ~/linux-tar-test
cd ~/linux-tar-test
touch plik1.txt plik2.txt plik3.txt plik4.txt
tar -cvf pliki.tar plik1.txt plik2.txt plik3.txt plik4.txt
gzip pliki.tar
tar -tzvf pliki.tar.gz
mkdir -p restored
tar -xzvf pliki.tar.gz -C restored
ls -l restored
```

Nie łącz trybów `-c` i `-r`; `-f` oznacza nazwę archiwum. Można również wykonać `tar -czvf pliki.tar.gz ...` w jednym kroku. Do bezpiecznej dekompresji pliku dokumentacji bez roota skopiuj go do własnego katalogu, zamiast zapisywać do `/usr/share/info`.

## Part 13 — Questions

### 1. Do czego służą /etc, /mnt, /bin?
`/etc` przechowuje konfigurację systemu i usług, m.in. fstab, passwd, group, shadow, network/interfaces, ssh i apache2, skrypty `/etc/init.d` i konfigurację systemd. `/mnt` to konwencjonalny punkt ręcznego montowania np. nośnika lub udziału; `/media` służy często nośnikom wymiennym. `/bin` historycznie podstawowe programy (cp, mv, rm, ls, bash, cat, echo, grep, sh, mount, umount, ps, kill); w systemach merged-/usr może być symlinkiem. `/sbin` tradycyjnie narzędzia administracyjne, nie oznacza, że tylko root może uruchomić każdy program.

### 2. Encoding, hashing, symmetric/asymmetric encryption
- Kodowanie: zmiana reprezentacji, odwracalna przez dekodowanie; interoperacyjność, transport i przechowywanie; Base64, ASCII, Unicode, URL encoding. Nie służy do poufności.
- Hashing: jednokierunkowa funkcja skrótu o określonej długości; MD5, SHA-1, SHA-256, SHA-3. Integralność, podpisy, specjalizowane funkcje do haseł. Skrót nie jest gwarantowanie unikalny (kolizje), a słabe hasła można odgadywać przez porównywanie.
- Symmetric encryption: jeden wspólny sekret do szyfrowania i odszyfrowywania, wydajne dla dużych danych; AES, historycznie DES/3DES. Chroni transmisję, pliki i dyski, wymaga bezpiecznej dystrybucji klucza.
- Asymmetric cryptography: para publiczny/prywatny; RSA, ECC oraz DSA (wyłącznie podpis). Umożliwia m.in. uwierzytelnienie i wymianę kluczy; konkretne funkcje zależą od algorytmu, nie każdy szyfruje. Zastosowania: podpisy, PGP, TLS/SSH. Nie jest bezwarunkowo bezpieczniejsza od symetrycznej; oba mechanizmy zwykle współpracują.

### 3. SSH — konfiguracja, inne pliki, zastosowanie, szyfrowanie
`/etc/ssh/sshd_config`: port 22, dopuszczalne metody uwierzytelnienia, użytkownicy/grupy, ustawienia sesji. Nie trzeba zmieniać pliku przy każdym starcie SSH; zmiana portu nie zastępuje mocnego uwierzytelniania. Inne usługi: `/etc/apache2/apache2.conf`, `/etc/apache2/sites-available/`. SSH zapewnia bezpieczny terminal zdalny, wykonywanie poleceń, SCP, SFTP i forwarding. Wymiana kluczy i uwierzytelnianie wykorzystują kryptografię asymetryczną, dane sesji chroni szyfrowanie symetryczne i kontrola integralności.

### 4. Kernel
Rdzeń systemu: scheduler, tworzenie i zakończenie procesów, IPC/synchronizacja, zarządzanie pamięcią fizyczną i wirtualną, swap, system plików i I/O, sterowniki, kontrola dostępu. Linux jest monolityczny z modułami; Minix i QNX są przykładami mikrojąder.

### 5. Komunikacja dwóch VM
Ustaw wspólną sieć w VirtualBox/VMware (Bridged lub Internal Network; odpowiednio skonfiguruj izolację). Każda maszyna ma unikalne IP w zgodnej sieci albo poprawny routing. Ustaw statycznie lub DHCP. Sprawdź `ping 192.168.1.2`. Jeśli brak odpowiedzi, sprawdź adresy, maskę, routing, firewall i czy ICMP nie jest filtrowany. Do SSH serwer na maszynie docelowej i klient na źródłowej; nie potrzeba serwera na obu VM.

### 6. Ping
ICMP Echo Request/Reply, RTT (Round Trip Time), straty, dostępność. Brak odpowiedzi nie oznacza jednoznacznie, że host jest wyłączony. Narzędzie służy do diagnostyki połączeń, nie do sprawdzania dostępności każdego portu.

### 7. Trzy cyfry chmod
Pierwsza owner, druga group, trzecia others. `r=4`, `w=2`, `x=1`.

| Cyfra | Prawa |
|---|---|
| 0 | --- |
| 1 | --x |
| 2 | -w- |
| 3 | -wx |
| 4 | r-- |
| 5 | r-x |
| 6 | rw- |
| 7 | rwx |

```bash
chmod 755 plik.txt
chmod 777 folder
```

755: właściciel rwx, pozostali r-x. 777: wszyscy rwx; zwykle nadmierne prawa. Dla katalogu x oznacza przechodzenie, nie uruchamianie jak pliku.

### 8. Czy można utworzyć folder i Folder?
Tak na typowym case-sensitive systemie plików Linux:

```bash
mkdir folder
mkdir Folder
```

NTFS w Windows zwykle jest obsługiwany case-insensitive, ale istnieje konfiguracja case-sensitive. Także Linux może montować systemy o innych zasadach; nie wszystkie UNIX/FS są zawsze case-sensitive.

### 9. Telnet, SSH, Crontab, FTP, SFTP, gzip/tar, Bash, Apache
- Telnet: interaktywny zdalny terminal TCP/IP; jawne dane i hasła, historyczny, zastąpiony SSH.
- SSH: szyfrowany protokół zdalnego dostępu i transferu, klucze/hasła/MFA zależnie od konfiguracji.
- Crontab: tabela harmonogramu i narzędzie edycji zadań cron; regularna konserwacja, kopie, skrypty.
- FTP: transfer i zarządzanie plikami, osobne kanały sterowania/danych, nieszyfrowany w wersji podstawowej.
- SFTP: protokół transferu przez SSH; poufność i integralność; odrębny od FTPS.
- gzip/tar: gzip kompresuje DEFLATE, tar archiwizuje wiele plików i metadane; `.tar.gz`/`.tgz` łączy oba.
- Bash: powłoka i język skryptowy (zmienne, funkcje, warunki, pętle, automatyzacja); nie jest domyślną powłoką nowego macOS (zsh).
- Apache: modularny Apache HTTP Server (Apache Software Foundation); HTTP/HTTPS, uwierzytelnianie, TLS, rewrite, proxy/load balancing, integracja z dynamicznymi aplikacjami.

## Powiązania
[CLI](../02-cli/index.md) · [Users & Permissions](../03-users-permissions/index.md) · [Networking](../04-network-system/index.md) · [Services](../05-services-hardening/index.md) · [Bash](../06-bash/index.md) · [Host Security](../07-host-security/index.md) · [Network Security](../08-network-security/index.md)
