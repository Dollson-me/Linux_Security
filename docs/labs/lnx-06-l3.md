# LNX-06-L3 — File Integrity Monitoring

[← Laboratoria](index.md) · [Teoria: Bash Scripting](../06-bash/index.md)

## Cel
30–40 min; Apache i Debian. Wykrywanie zmian plików w `/var/www/html`.

## Task — Write a Script to Check File Integrity
1. Sprawdź, czy `/var/www/html` zawiera pliki (utwórz testowe, jeśli pusto).
2. Utwórz `/root/WebsiteIntegrity.sh`. Shebang, zmienna `files` z `/var/www/html/*`, `varPath` z `/var/log/wwwHash`, ścieżka poprzedniej wersji `/tmp/wwwHash`.
3. Jeśli istnieje poprzednia lista, skopiuj ją do porównania. Utwórz/wyzeruj bieżącą listę.
4. W pętli pomijaj katalogi, oblicz MD5 plików i dopisz hasze.
5. Porównaj starą i nową listę, wypisz zmianę oraz różnice. Zapisz, nadaj wykonanie i uruchom. Pierwsze uruchomienie tworzy baseline; brak poprzedniej listy może wyglądać jak zmiana.

```bash
chmod +x WebsiteIntegrity.sh
./WebsiteIntegrity.sh
```

6. Zmień jeden plik, uruchom ponownie. Sprawdź, czy skrypt identyfikuje zmieniony plik.

## Rozwiązanie z zajęć (wariant pojedynczego pliku)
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

## Dodatkowe rozwiązanie wieloplikowe (rekonstrukcja)
```bash
#!/bin/bash
files=/var/www/html
varPath=/var/log/wwwHash
oldPath=/tmp/wwwHash
if [ -f "$varPath" ]; then
    cp "$varPath" "$oldPath"
fi
: > "$varPath"
for file in "$files"/*; do
    if [ -f "$file" ]; then
        md5sum "$file" >> "$varPath"
    fi
done
if [ -f "$oldPath" ]; then
    diff "$oldPath" "$varPath"
else
    echo 'Baseline created'
fi
```

## Wyniki i ograniczenia
Oryginalny wariant pojedynczego pliku zakłada istnienie zaufanej kopii hasha. `cmp` zwraca też status błędu; nie każda wartość !=0 oznacza zmianę. Dla rzeczywistego FIM chroń baseline, używaj SHA-256 i odróżniaj usunięcia, dodania, błędy I/O i modyfikacje.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
