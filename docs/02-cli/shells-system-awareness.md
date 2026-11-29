# Shell, składnia i informacje o systemie

[← Indeks działu](index.md) · [Strona główna](../index.md)

Powłoka (shell) jest interpreterem poleceń i często językiem skryptowym. `sh` (Bourne shell), Bash (Bourne Again Shell), csh (składnia inspirowana C) i zsh (rozszerzenia, autouzupełnianie, korekta pisowni) różnią się składnią i funkcjami. Terminal może być lokalny, graficzny lub zdalny. Polecenia wbudowane, takie jak `cd`, nie wymagają wyszukiwania programu w PATH; zewnętrzne programy są znajdowane w katalogach PATH.

```bash
whoami
who
pwd
uname
uname -s
uname -r
uname -a
ps
ps -aux
man uname
man ls
cd --help
whatis ls
whereis pwd
which find
```

`whoami` zwraca nazwę efektywnego użytkownika, `who` sesje, `pwd` katalog roboczy. `uname -s` nazwę jądra, `-r` jego wydanie, `-a` zestaw informacji systemowych. `ps` wyświetla migawkę procesów z PID; `ps -aux` jest zapisem z ćwiczenia, standardowy styl BSD to `ps aux`. `man` otwiera manual, `--help` często wypisuje pomoc, `whatis` krótki opis, `whereis` lokalizacje binarek/źródeł/manuali, `which` ścieżkę programu z PATH. W przypadku builtinów pomocne jest `type`. Dokumentacja pakietów znajduje się m.in. w `/usr/share/doc`, strony manuali zwykle w `/usr/share/man`.

## Laboratoria

- [LNX-02-L1 — System Information](../labs/lnx-02-l1.md)
- [LNX-02-L2 — Moving Files in the File System](../labs/lnx-02-l2.md)
- [LNX-02-L3 — Editing Files](../labs/lnx-02-l3.md)
- [LNX-02-L4 — Search](../labs/lnx-02-l4.md)
