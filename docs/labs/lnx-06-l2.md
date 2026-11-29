# LNX-06-L2 — Compression and Backup

[← Laboratoria](index.md) · [Teoria: Bash Scripting](../06-bash/index.md)

## Cel
20–30 min. Compression and Backup. Oryginalny scenariusz opisuje wykonanie dziennej kopii katalogu domowego po uzyskaniu dostępu do komputera CEO; badana umiejętność to archiwizacja i automatyzacja. Procedura poniżej dotyczy kopii własnego katalogu, nie zbierania danych innej osoby.

## Zadanie
1. Utwórz `backupScript.sh`; shebang `#!/bin/bash`.
2. Zdefiniuj `backup_files` (źródło), `dest` (cel, w labie `/tmp`), `now` (czas), `currentDate`, `hostname` i `archive_file` z datą i nazwą hosta.
3. Wypisz źródło, cel, początek i czas startu; użyj tar z kompresją; wypisz koniec i czas.
4. `chmod +x backupScript.sh`, `./backupScript.sh`, sprawdź `.tgz`; ekstra: `tar -zxvf filename.tgz`.

## Oryginalny skrypt administracyjny z zajęć (usunięte numery wierszy edytora)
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

## Uwagi
Kod zajęciowy nie używa rozszerzenia `.tgz`, nie sprawdza statusu tar, nazwy są takie same w ramach jednego dnia i zmienne nie są cytowane. Do własnego backupu cytuj ścieżki, zachowuj prawa, weryfikuj archiwum `tar -tzf` i używaj chronionego miejsca. Pełnej procedury kopiowania cudzych katalogów po przejęciu hosta nie odtwarzam.

## Weryfikacja i powiązania

- Wykonuj czynności na własnej maszynie szkoleniowej; sprawdzaj rzeczywiste wyniki przed kolejnym krokiem.
- [Indeks poleceń](../reference/commands.md) · [Środowisko i zasady pracy](../01-introduction/installation.md)
