# Haszowanie, integralność i cron

[← Indeks działu](index.md) · [Strona główna](../index.md)

Hash to wynik funkcji skrótu o ustalonej długości. Służy do wykrywania zmian i porównywania danych; nie gwarantuje unikalności (kolizje), nie jest szyfrowaniem. MD5 daje 128 bitów, SHA-256 256 bitów; MD5 nie nadaje się do kryptograficznego dowodzenia odporności na celowe kolizje. File Integrity Monitoring (FIM) porównuje obecną wersję z zaufanym baseline. Baseline musi być chroniony przed zmianą przez badanego użytkownika. `cmp --silent` zwraca status zgodności; `diff` pokazuje różnice. Wykrycie zmiany nie oznacza automatycznie ataku.

```bash
md5sum file.txt
sha256sum file.txt
cmp --silent file1 file2
diff file1 file2
crontab -e
crontab -l
```

Cron uruchamia zadania cykliczne zgodnie z crontab. Pola czasu: minuta (0–59), godzina (0–23), dzień miesiąca (1–31), miesiąc (1–12), dzień tygodnia (0–7, niedziela 0/7), polecenie. `*` każda wartość, `,` lista, `-` zakres, `*/5` krok. Użytkownikowa tabela nie ma pola loginu; `/etc/crontab` i `/etc/cron.d/` mają dodatkową kolumnę użytkownika. Przykład `*/5 * * * * /home/user/check.sh`. Należy używać absolutnych ścieżek, kontrolować uprawnienia skryptów i sprawdzać logi. Pętla wykonywana przez root nie powinna zależeć od pliku zapisywalnego przez innych.

## Laboratoria

- [LNX-06-L1 — Basic Scripting](../labs/lnx-06-l1.md)
- [LNX-06-L2 — Compression and Backup](../labs/lnx-06-l2.md)
- [LNX-06-L3 — File Integrity Monitoring](../labs/lnx-06-l3.md)
- [LNX-06-L4 — Scripting for Security](../labs/lnx-06-l4.md)
