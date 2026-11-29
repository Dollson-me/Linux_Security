# Pakiety, repozytoria i aktualizacje

[← Indeks działu](index.md) · [Strona główna](../index.md)

APT zarządza pakietami DEB w Debianie i systemach pochodnych. `apt update` aktualizuje indeksy, `apt upgrade` instaluje dostępne aktualizacje zgodnie z polityką rozwiązywania zależności, `apt install` instaluje, `apt remove` usuwa pakiet, `apt purge` także zarządzane pliki konfiguracyjne. `-y` automatycznie potwierdza pytania. Źródła repozytoriów definiują `/etc/apt/sources.list` i `/etc/apt/sources.list.d/`; pobrane indeksy są w `/var/lib/apt/lists/`, a nie w samym sources.list. Red Hat używa RPM i YUM/DNF.

```bash
apt update
apt upgrade
apt update && apt upgrade
apt install htop
apt install firefox
apt install gedit
apt install gitleaks
```

APT weryfikuje podpisy metadanych repozytoriów. Nie należy mieszać repozytoriów Kali rolling z Debianem na systemie produkcyjnym: może to spowodować podmianę pakietów i konflikty wersji. Historyczny `apt-key` jest wycofywany; współczesne konfiguracje używają kluczy przypisanych konkretnym repozytoriom (`signed-by`). W labie celowo wykonuje się eksperyment na snapshotowanej maszynie, a następnie przywraca stan.

## Laboratoria

- [LNX-04-L1 — Static and Dynamic IP Configuration](../labs/lnx-04-l1.md)
- [LNX-04-L2 — System Update and Upgrade](../labs/lnx-04-l2.md)
- [LNX-04-L3 — Install and Configure Apache](../labs/lnx-04-l3.md)
- [LNX-04-L4 — Service Debugging](../labs/lnx-04-l4.md)
