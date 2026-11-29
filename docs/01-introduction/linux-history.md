# Linux, UNIX i architektura systemu

[← Indeks działu](index.md) · [Strona główna](../index.md)

Linux to jądro systemu operacyjnego, rozwijane od 1991 r. przez Linusa Torvaldsa i społeczność. W potocznym języku nazwą Linux określa się też rodzinę kompletnych systemów (dystrybucji), które łączą jądro z bibliotekami, narzędziami systemowymi, menedżerem pakietów i opcjonalnym środowiskiem graficznym. Linux jest uniksopodobny; nie jest kopią kodu historycznego UNIX-a. Jądro jest dystrybuowane na licencji GPLv2.

## Warstwy

```mermaid
flowchart TD
  A[Aplikacje] --> S[Shell i biblioteki użytkowe]
  A --> K[Wywołania systemowe]
  S --> K
  K --> L[Jądro Linux]
  L --> H[Sprzęt i urządzenia]
```

Jądro pośredniczy między procesami a sprzętem. Zarządza sterownikami, pamięcią fizyczną i wirtualną, przydziałem czasu CPU, procesami, wywołaniami systemowymi i kontrolą dostępu. Rozdzielenie przestrzeni użytkownika i jądra zapobiega dowolnemu bezpośredniemu dostępowi aplikacji do pamięci innych procesów. Diagram jest modelem logicznym; shell nie jest osobnym sprzętowym pierścieniem ochrony.

Jądro monolityczne (Linux) realizuje większość podstawowych usług w przestrzeni jądra, z możliwością ładowania modułów. Mikrojądro (np. Minix, QNX) przenosi wiele usług do procesów użytkowych. W komputerach stacjonarnych, serwerach, IoT, Androidzie, sprzęcie sieciowym i superkomputerach Linux wykorzystuje tę samą rodzinę jądra, lecz odmienne konfiguracje i aplikacje.

| Obszar | Linux | Windows |
|---|---|---|
| Kod systemu | Otwarte jądro, różne licencje komponentów | W większości zamknięty kod |
| Dystrybucja | Wiele niezależnych dystrybucji | Rodzina wersji Microsoft |
| Konfiguracja | Rozbudowana, CLI i GUI | GUI, PowerShell, CMD, zarządzanie centralne |
| Opłaty | Wiele bezpłatnych dystrybucji; możliwe płatne wsparcie | Zwykle licencja komercyjna |

Netfilter jest podsystemem jądra odpowiedzialnym m.in. za filtrowanie ruchu i NAT; iptables jest jednym z jego interfejsów administracyjnych.

## Laboratoria

- [LNX-01-L1 — Distribution Research](../labs/lnx-01-l1.md)
- [LNX-01-L2 — Debian Installation](../labs/lnx-01-l2.md)
- [LNX-01-L3 — GNOME DE Installation](../labs/lnx-01-l3.md)
- [LNX-01-L4 — Graphical Apps](../labs/lnx-01-l4.md)
