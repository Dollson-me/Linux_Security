# Archiwizacja, kompresja i backup

[← Indeks działu](index.md) · [Strona główna](../index.md)

Archiwizacja łączy pliki i metadane w jeden kontener; kompresja redukuje rozmiar danych. `tar` tworzy i rozpakowuje archiwa tar, `gzip` kompresuje strumień/pliki do `.gz`, `gunzip` odwraca kompresję, `zcat` rozpakowuje strumień na stdout. `-c` tworzy archiwum, `-x` rozpakowuje, `-t` listuje, `-r` dopisuje, `-z` używa gzip, `-v` wypisuje szczegóły, `-f` wymaga nazwy archiwum, `-C` zmienia katalog. `-c` i `-r` są konkurencyjnymi trybami operacji.

```bash
tar -czvf backup.tar.gz Documents/
tar -tzvf backup.tar.gz
tar -zxvf filename.tgz
gzip pliki.tar
zcat pliki.tar.gz
```

Do backupu potrzebne są: wybór katalogu, miejsce docelowe, nazwa (data/hostname), obsługa statusu, weryfikacja przywrócenia oraz rotacja. Nie zapisuj poufnych kopii w ogólnodostępnym `/tmp`; w ćwiczeniu jest to lokalizacja demonstracyjna. `zcat` nie listuje archiwum tar w przyjaznej formie — użyj `tar -tzf`. Gzip jest formatem opartym na DEFLATE, a nie nazwą algorytmu szyfrowania.

## Laboratoria

- [LNX-06-L1 — Basic Scripting](../labs/lnx-06-l1.md)
- [LNX-06-L2 — Compression and Backup](../labs/lnx-06-l2.md)
- [LNX-06-L3 — File Integrity Monitoring](../labs/lnx-06-l3.md)
- [LNX-06-L4 — Scripting for Security](../labs/lnx-06-l4.md)
