# Konta, hasła i grupy

[← Indeks działu](index.md) · [Strona główna](../index.md)

Linux przypisuje kontom UID, grupom GID. `/etc/passwd` ma pola `login:x:UID:GID:GECOS:home:shell`. Wartość `x` wskazuje na oddzielną bazę shadow. `/etc/shadow` zawiera chronione skróty haseł oraz parametry starzenia i blokady, `/etc/group` zawiera nazwę grupy, GID i członków dodatkowych, `/etc/gshadow` chronione informacje o grupach. Konto usługowe może mieć shell `/usr/sbin/nologin`. `/etc/skel` jest szablonem nowego home.

```bash
adduser tempuser
useradd tempuser
passwd
deluser tempuser
userdel tempuser
groupadd devs
groupdel devs
groups
id
usermod -aG adm piotr
usermod -a -G sudo piotr
gpasswd -d piotr adm
for i in {5..7}; do deluser tempuser$i;done
```

`adduser` jest przyjaznym narzędziem wyższego poziomu w Debianie, `useradd` programem niższego poziomu; tworzenie home i shell zależą od ustawień. `passwd` zmienia hasło zgodnie z polityką PAM. `deluser`/`userdel` usuwają konto (opcje usunięcia home zależą od polecenia). `usermod -G` ustawia grupy dodatkowe, `-a` zachowuje dotychczasowe członkostwa. Zmiany grup są widoczne w nowej sesji. `adm` w Debianie może dawać odczyt logów. Kontrola uprawnień przez grupy jest łatwiejsza w utrzymaniu niż osobne reguły dla każdego użytkownika.

Polityka haseł może ograniczać długość, jakość i ponowne użycie; root może być zwolniony z części kontroli, zależnie od konfiguracji. Hasło należy haszować z unikalną solą i funkcją przeznaczoną do haseł; hasz nie jest szyfrowaniem. Szczegóły: [PAM](../07-host-security/pam.md).

## Laboratoria

- [LNX-03-L1 — Advanced Piping](../labs/lnx-03-l1.md)
- [LNX-03-L2 — Creating Users](../labs/lnx-03-l2.md)
- [LNX-03-L3 — Group Management](../labs/lnx-03-l3.md)
- [LNX-03-L4 — The Power of SUID](../labs/lnx-03-l4.md)
