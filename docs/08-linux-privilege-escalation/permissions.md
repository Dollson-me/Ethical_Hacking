# Linux — /etc/passwd, shadow, ACL i uprawnienia

## Pliki tożsamości

`/etc/passwd` przechowuje publicznie odczytywalne informacje o kontach. Format: login:placeholder:UID:GID:GECOS:home:shell. Placeholder `x` zwykle wskazuje na `/etc/shadow`. Wpis z UID 0 ma szczególne znaczenie niezależnie od nazwy. `/etc/shadow` zawiera identyfikator użytkownika, pole hasła (hash, blokada lub inna wartość), ostatnią zmianę, min/max wiek, ostrzeżenie, okres nieaktywności, datę wygaśnięcia i pole zarezerwowane. Zwykle jest dostępny tylko dla roota i odpowiednich mechanizmów. Nie publikuj jego zawartości.

`/bin/sh` to powłoka zgodna z systemem, `/bin/bash` rozszerzona powłoka, `/bin/false` kończy się niepowodzeniem, `/usr/sbin/nologin` blokuje interaktywne logowanie. `/etc/group` zawiera grupy. `unshadow` łączy dane passwd/shadow w formacie dla John the Ripper podczas autoryzowanego audytu offline. Nie pozyskuj danych z obcych hostów.

## Model uprawnień

```bash
id
ls -l
stat /etc/passwd
stat /etc/shadow
getent passwd "$USER"
```

Pierwszy znak `ls -l`: `-` zwykły plik, `d` katalog, `l` symlink; także `b` blokowe, `c` znakowe, `p` FIFO, `s` socket. Kolejne trzy trójki praw: owner, group, others. `r` = 4, `w` = 2, `x` = 1. Na katalogu r listuje nazwy, w pozwala modyfikować wpisy (z uwzględnieniem x), x umożliwia przejście/wyszukiwanie.

| Wartość | Prawa |
|---:|---|
| 0 | --- |
| 1 | --x |
| 2 | -w- |
| 3 | -wx |
| 4 | r-- |
| 5 | r-x |
| 6 | rw- |
| 7 | rwx |

`chmod` modyfikuje tryb numeryczny lub symboliczny (`u`, `g`, `o`, `a`, `+`, `-`, `=`), `chown` właściciela/grupę, `chgrp` grupę. SUID zmienia efektywny UID programu podczas wykonania (jeśli dozwolone), SGID analogicznie grupę; na katalogu SGID wpływa na dziedziczenie grupy. Sticky bit na współdzielonym katalogu ogranicza usuwanie wpisów. Ustawienia sudo, SUID i uprawnienia zapisu do katalogów używanych przez usługi to ważne obszary audytu.

```bash
mkdir -p "$HOME/eh-permissions-lab"
touch "$HOME/eh-permissions-lab/demo.txt"
chmod 640 "$HOME/eh-permissions-lab/demo.txt"
ls -l "$HOME/eh-permissions-lab/demo.txt"
chmod u+x "$HOME/eh-permissions-lab/demo.txt"
getfacl "$HOME/eh-permissions-lab/demo.txt"
```

Oczekiwane prawa początkowe `-rw-r-----`, po dodaniu x właścicielowi `-rwxr-----`. `getfacl` może wymagać pakietu acl. Uzupełnienie: capabilities pozwalają rozdzielić część praw roota; `getcap` sprawdza je. Audytuj efektywne prawa, nie tylko numery trybu.
