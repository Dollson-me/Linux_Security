# Samba i SMB

[← Indeks działu](index.md) · [Strona główna](../index.md)

Samba implementuje SMB/CIFS w systemach uniksopodobnych. Umożliwia udostępnianie zasobów klientom Windows, Linux i macOS. Współczesny SMB używa TCP 445, starsze NetBIOS UDP 137–138 i TCP 139; SMB 3 obsługuje szyfrowanie, podpisywanie i inne mechanizmy zależne od negocjowanych ustawień. `smbd` świadczy usługę plikową; `/etc/samba/smb.conf` przechowuje konfigurację. SAM w Windows to Security Account Manager, nie Samba.

```bash
sudo apt install samba
smbpasswd -a <user>
service smbd restart
service smbd status
```

Przykład szkoleniowej konfiguracji udziału:

```ini
[Files]
comment = my files
path = /home/<your user>
browsable = yes
read only = no
guest ok = yes
```

Ustawienie `guest ok = no` wymusza uwierzytelnienie udziału, `read only = yes` blokuje zapis przez SMB. Prawa systemu plików wciąż obowiązują. W Windows Explorer ścieżka UNC ma postać `\\<IP>\Files`. `net use` pokazuje połączenia; usunięcie sesji pomaga powtórzyć test uwierzytelniania. Uwaga: otwarty udział home jest demonstracją ryzyka, nie wzorcem produkcyjnym.

## Laboratoria

- [LNX-05-L1 — Install and Configure SSH](../labs/lnx-05-l1.md)
- [LNX-05-L2 — Install and Configure Samba and FTP](../labs/lnx-05-l2.md)
- [LNX-05-L3 — Securing Services](../labs/lnx-05-l3.md)
