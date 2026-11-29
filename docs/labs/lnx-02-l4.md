# LNX-02-L4 — Search

[← Laboratoria](index.md) · [Teoria: CLI Fundamentals](../02-cli/index.md)

## Cel
Wyszukiwanie zawartości i plików, zrozumienie historii poleceń.

## Task 1 — Search Content
1. Otwórz terminal, odszukaj log dpkg. Zwróć uwagę na błędy odmowy dostępu, a następnie przekieruj stderr.

```bash
find /var/ -name dpkg.log
find /var/ -name dpkg.log 2>/dev/null
```

2. Wyszukaj Firefox i odczytaj wiersz ze statusem `installed`, ustal datę i godzinę.

```bash
grep firefox /var/log/dpkg.log
```

3. Wyszukaj skrypty `.sh` w /bin i wystąpienia dokładnego słowa password w home.

```bash
find /bin/ -name *.sh 2>/dev/null
grep -rw password . --color
```

`-r` rekurencja, `-w` całe słowo, `--color` wyróżnienie. Uwaga: przy `find` bezpieczniej cytować wzorzec `'*.sh'`, a `/bin` może być symlinkiem.

## Task 2 — View Command History
Porównaj wynik polecenia `history` oraz `cat .bash_history` w powłoce Bash. Historia bieżącej sesji i plik na dysku mogą się różnić. Celem dalszej części ćwiczenia jest sprawdzenie usuwania historii i rozróżnienie stanu w pamięci od stanu na dysku. 

```bash
echo > .bash_history
history -c
```


## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
