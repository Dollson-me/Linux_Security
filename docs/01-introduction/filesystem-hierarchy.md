# Hierarchia systemu plików

[← Indeks działu](index.md) · [Strona główna](../index.md)

W Linuxie drzewo plików ma jeden korzeń `/`. Ścieżki bezwzględne zaczynają się od `/`; względne są interpretowane od aktualnego katalogu. Zazwyczaj nazwy są case-sensitive, np. `MAIL`, `Mail`, `mail` i `mAiL` to różne nazwy. Znak `/` rozdziela segmenty ścieżki, NUL nie może wystąpić w nazwie.

| Katalog | Funkcja |
|---|---|
| `/root`, `/home/<user>` | Katalog domowy root i użytkowników |
| `/boot` | Jądro, initramfs, pliki bootloadera |
| `/etc` | Konfiguracja systemu, użytkowników i usług |
| `/bin`, `/sbin` | Podstawowe programy i narzędzia administracyjne |
| `/usr/bin`, `/usr/sbin`, `/usr/local/bin`, `/usr/local/sbin` | Programy dystrybucji i lokalne instalacje |
| `/lib`, `/usr/lib` | Biblioteki i moduły, zależnie od dystrybucji |
| `/dev` | Pliki urządzeń |
| `/proc`, `/sys` | Wirtualne systemy plików z informacją o procesach, jądrze i urządzeniach |
| `/mnt`, `/media` | Punkty montowania ręcznego i nośników wymiennych |
| `/var`, `/var/log`, `/var/www`, `/srv` | Dane zmienne, logi, dane usług |
| `/tmp` | Pliki tymczasowe; nie przechowywać trwale istotnych danych |

W dystrybucjach z merged-/usr `/bin` i `/sbin` mogą być dowiązaniami do odpowiednich katalogów pod `/usr`. Zasada „wszystko jest plikiem” odnosi się do wielu interfejsów systemowych, nie oznacza dosłownie, że każdy obiekt jądra jest zwykłym plikiem.

## Laboratoria

- [LNX-01-L1 — Distribution Research](../labs/lnx-01-l1.md)
- [LNX-01-L2 — Debian Installation](../labs/lnx-01-l2.md)
- [LNX-01-L3 — GNOME DE Installation](../labs/lnx-01-l3.md)
- [LNX-01-L4 — Graphical Apps](../labs/lnx-01-l4.md)
