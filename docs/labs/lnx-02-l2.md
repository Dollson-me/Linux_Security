# LNX-02-L2 — Moving Files in the File System

[← Laboratoria](index.md) · [Teoria: CLI Fundamentals](../02-cli/index.md)

## Cel
15–20 min, terminal w Debianie. Utworzenie, kopiowanie i przenoszenie katalogów oraz plików.

## Zadanie
1. Utwórz nowy katalog.
2. Wejdź do niego i utwórz cztery katalogi dir1–dir4.
3. Wejdź do dir3 i utwórz dwa pliki tekstowe.
4. Skopiuj pliki i katalogi do różnych lokalizacji.
5. Przenieś pliki i katalogi do innych lokalizacji.

## Rozwiązanie przykładowe (nazwy plików uzupełnione)
```bash
mkdir practice
cd practice
mkdir dir1 dir2 dir3 dir4
cd dir3
touch file1.txt file2.txt
ls -l
cp file1.txt ../dir1/
cp -r ../dir1 ../dir4/
mv file2.txt ../dir2/
cd ..
ls -R
```

`cp` pozostawia oryginał, `mv` przenosi wpis lub zmienia nazwę. Przy kopiowaniu katalogów potrzebne `-r`. Sprawdź, że dir3 nadal zawiera file1, dir2 zawiera file2, a dir4 kopię dir1. Nazwy i dokładne ścieżki z terminalowych ekranów rozwiązania nie są potwierdzone w całości; powyżej nie przedstawiono ich jako dosłownej transkrypcji.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
