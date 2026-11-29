# SELinux, AppArmor i eskalacja uprawnień

[← Indeks działu](index.md) · [Strona główna](../index.md)

DAC pozwala właścicielowi zarządzać dostępem do obiektów. MAC (Mandatory Access Control) narzuca politykę systemową niezależną od klasycznych praw pliku. SELinux używa etykiet/kontekstów i reguł typu enforcement; tryby enforcing, permissive (loguje naruszenia), disabled. AppArmor ogranicza zachowanie programów profilami opartymi m.in. na ścieżkach; enforce blokuje, complain rejestruje naruszenia. Oba wykorzystują Linux Security Modules. Mechanizmy są uzupełnieniem, nie zamiennikiem sudo, DAC ani aktualizacji.

Privilege escalation to uzyskanie większych uprawnień niż przyznane na początku. Wertykalna eskalacja zwiększa poziom uprawnień, horyzontalna uzyskuje dostęp do zasobów innej tożsamości o podobnym poziomie. Typowe obszary audytu: konfiguracja sudo, pliki SUID/SGID, niebezpieczny PATH, zapisywalne przez innych skrypty uruchamiane przez root, luki jądra, niechroniony bootloader i błędne prawa usług. LinEnum jest skryptem enumeracji lokalnego systemu wykorzystywanym podczas audytu. Należy rozróżniać wynik enumeracji od dowodu wykorzystania podatności.

Pspy is a command-line tool that collects information about processes without the need
for root permissions. The information it gathers includes commands run by other users,
cron jobs, and more. The tool sets up inotify watchers that trigger procfs scans the
moment a process accesses the/usr folder.

Cron: skrypt uruchamiany przez root i modyfikowalny przez nieuprzywilejowaną osobę może wykonać nieautoryzowaną czynność z UID 0. Naprawa: przenieść skrypt do chronionego katalogu, nadać odpowiedniego właściciela, usunąć zbędny zapis, używać pełnych ścieżek i minimalnych uprawnień. `fs.protected_regular=1` ogranicza niektóre otwarcia plików w sticky katalogach współdzielonych, nie zastępuje prawidłowej własności.


```bash
sudo sysctl fs.protected_regular=1
getenforce
aa-status
```

## Laboratoria

- [LNX-07-L1 — Encrypt GRUB & System](../labs/lnx-07-l1.md)
- [LNX-07-L2 — PAM Authentication Features](../labs/lnx-07-l2.md)
- [LNX-07-L3 — Cron Security Vulnerability](../labs/lnx-07-l3.md)
