# Linux Local PE, GRUB i zabezpieczenie bootowania

Linux local privilege escalation dotyczy nieautoryzowanego zwiększenia uprawnień w lokalnym systemie. Regular user ma prawa wynikające z UID/GID, ACL i polityk. Root ma UID 0 i szerokie prawa administracyjne. `sudo` uruchamia dozwolone polecenia z inną tożsamością na podstawie polityki, nie nadaje każdemu użytkownikowi pełnych praw.

## Rozruch

Firmware BIOS/UEFI inicjalizuje sprzęt, bootloader GRUB ładuje jądro i initramfs, kernel komunikuje się ze sprzętem i montuje root filesystem, proces init/systemd uruchamia usługi i umożliwia logowanie. W tradycyjnym SysV init stosowano runlevels; systemd używa targetów. MBR jest historycznym sektorem startowym, UEFI może korzystać z ESP. Dostęp do edycji parametrów GRUB i możliwość uruchomienia alternatywnego systemu zwiększają ryzyko nieautoryzowanego dostępu do nieszyfrowanych danych.

Ochrona: hasło firmware, kontrola bootowania z USB, Secure Boot, pełne szyfrowanie dysku (LUKS), hasło edycji GRUB, kontrola fizyczna. GRUB umożliwia PBKDF2 dla haseł; konfiguracja generatora w `/etc/grub.d/` jest następnie przetwarzana do `grub.cfg`. `40_custom` jest miejscem na własne wpisy w typowych instalacjach. Nie należy ręcznie edytować generowanego pliku bez znajomości dystrybucji. Przed zmianami zrób snapshot i kopię konfiguracji; utrata hasła może utrudnić odzyskiwanie.

```bash
lsblk -f
findmnt /
cat /proc/cmdline
systemctl get-default
sudo -l
```

`lsblk -f` pokazuje typy systemów plików, `findmnt` źródło montowania, `cat /proc/cmdline` aktualne parametry bootowania, `systemctl get-default` domyślny target. `grub-mkpasswd-pbkdf2` generuje hash hasła, `grub-mkconfig` generuje konfigurację, w Debianie/Kali `update-grub` jest wrapperem. Zweryfikuj politykę na kopii VM i sprawdź, czy zwykłe bootowanie działa, ale edycja wymaga autoryzacji.
