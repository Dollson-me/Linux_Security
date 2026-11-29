# Użytkownicy, CLI, GUI i terminal

[← Indeks działu](index.md) · [Strona główna](../index.md)

Root (UID 0) jest superużytkownikiem. Konta usługowe realizują zadania demonów, często bez interaktywnej powłoki; zwykły użytkownik ma ograniczone uprawnienia. Użytkownik sudo nie jest odrębnym typem UID: otrzymuje możliwość wykonania określonych operacji zgodnie z polityką sudoers. Informację o kontach zawiera `/etc/passwd`.

CLI (Command Line Interface) przyjmuje polecenia tekstowe; GUI (Graphical User Interface) wykorzystuje okna, przyciski i inne elementy wizualne. Terminal emulator (np. GNOME Terminal) uruchamia powłokę w oknie graficznym. Shell interpretuje polecenia; zdalny terminal można uzyskać przez SSH lub historyczny Telnet. Znaki zachęty `$` i `#` zwyczajowo oznaczają odpowiednio użytkownika zwykłego i root, ale wygląd promptu jest konfigurowalny.

```bash
whoami
pwd
uname -r
ping -c 3 192.168.1.1
```

W ostatnim przykładzie `ping` jest poleceniem, `-c` opcją z wartością 3, a `192.168.1.1` argumentem adresu docelowego. GNOME udostępnia Files, Activities, Terminal, Firefox ESR, LibreOffice, Settings, Tweaks. CLI jest wygodne do powtarzalnej automatyzacji i pracy na serwerach. Wireshark ma odpowiednik CLI TShark, a Firefox wymaga typowo GUI do interaktywnej pracy.

## Laboratoria

- [LNX-01-L1 — Distribution Research](../labs/lnx-01-l1.md)
- [LNX-01-L2 — Debian Installation](../labs/lnx-01-l2.md)
- [LNX-01-L3 — GNOME DE Installation](../labs/lnx-01-l3.md)
- [LNX-01-L4 — Graphical Apps](../labs/lnx-01-l4.md)
