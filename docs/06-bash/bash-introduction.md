# Bash: skrypty, zmienne i wejście/wyjście

[← Indeks działu](index.md) · [Strona główna](../index.md)

Bash jest powłoką i językiem skryptowym. Shebang `#!/bin/bash` informuje system, jakiego interpretera użyć przy uruchomieniu pliku. Zmienna powstaje przez `nazwa=wartość` bez spacji przy `=`. `$nazwa` lub `${nazwa}` pobiera wartość, `$(polecenie)` podstawia wyjście polecenia, `read` odczytuje wejście. Pojedyncze cudzysłowy blokują rozwijanie zmiennych, podwójne pozwalają na nie i chronią przed podziałem na słowa. `$0` to nazwa skryptu, `$1` itd. argumenty, `$#` liczba argumentów, `$@` wszystkie argumenty, `$?` status poprzedniego polecenia (0 zwykle oznacza sukces).

```bash
#!/bin/bash
read -r name
echo "Hello $name"
```

```bash
chmod +x backup.sh
./backup.sh
date '+%Y-%m-%d'
date '+%d-%m-%Y'
ip a;whoami
apt update && apt upgrade
```

`;` rozdziela polecenia niezależnie od statusu, `&&` uruchamia drugie po sukcesie, `||` po niepowodzeniu. Wartości środowiskowe eksportuje się przez `export`; aliasy są skrótami w powłoce, np. w `.bashrc`, lecz Bash i Zsh mają różne pliki startowe. `bash -n plik.sh` sprawdza składnię bez wykonywania. `Ctrl+C` przerywa, `Ctrl+Z` zawiesza zadanie (nie kończy go).

## Laboratoria

- [LNX-06-L1 — Basic Scripting](../labs/lnx-06-l1.md)
- [LNX-06-L2 — Compression and Backup](../labs/lnx-06-l2.md)
- [LNX-06-L3 — File Integrity Monitoring](../labs/lnx-06-l3.md)
- [LNX-06-L4 — Scripting for Security](../labs/lnx-06-l4.md)
