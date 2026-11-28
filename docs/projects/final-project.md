# Ethical Hacking Final Project — przebieg i wyniki

## Środowisko i cel

Projekt łączy odzyskiwanie hasła archiwum testowego, interpretację skrótów, serwer Apache, analizę WWW przez Burp Suite, Base64, inwentaryzację sieci i ocenę podatnych usług Metasploitable. Dalsza część dotyczy oceny dostępu do systemu i połączenia zwrotnego. Poniżej rozdzielono udokumentowane wyniki od niepotwierdzonych wniosków. Pracuj wyłącznie w izolowanym środowisku.

## Task 1 — archiwum RAR

Archiwum `CrackMeIfYouCan.rar` wymagało hasła. Na maszynie Kali katalog roboczy to `/root/Desktop`. Użyto `pwd`, `ls`, `rar2john` i John the Ripper. `rar2john` przygotował `Hash.txt` w formacie RAR5. JtR wykrył RAR5 / PBKDF2-SHA256 (128/128 SSE2 4x), koszt 32768 iteracji, UTF-8. Polecenia odnotowane w projekcie dotyczą własnego archiwum laboratoryjnego:

```bash
pwd
ls
rar2john CrackMeIfYouCan.rar > Hash.txt
cat Hash.txt
john --wordlist=/usr/share/wordlists/rockyou.txt Hash.txt
```

Udokumentowany wynik: `letmein` (wyłącznie historyczne hasło fikcyjnego archiwum). Narzędzie odnotowało ukończenie sesji. W archiwum znajdowały się:

| Plik | Rola |
|---|---|
| `index.php` | Strona PHP, około 22,8 kB. |
| `secret only i would know.txt` | Tekst ze skrótami, 416 B. |
| `style.css` | Arkusz CSS, około 5,3 kB. |

Skróty i hasła nie powinny trafiać do publicznego repo, jeśli nie ma pewności, że są syntetyczne. Nie dołączamy archiwum ani plików z hasłami.

## Task 2 — interpretacja skrótów i HTTP

1. W pliku tekstowym znajdowały się kolejne skróty; narzędzie Free Password Hash Cracker dopasowało wartości m.in. dla MD5, SHA-1, NTLM i SHA-512. Po ułożeniu otrzymano komunikat z nazwą użytkownika i hasłem fikcyjnej aplikacji laboratoryjnej: `the username is xyzxyz and the password is Pa$$w0rd`. Nie był to proces odszyfrowania funkcji hash, ale dopasowania kandydatów.
2. `index.php` i `style.css` przeniesiono do `/var/www/html/`. W katalogu były także `index.html` i `index.nginx-debian.html`. Do inwentaryzacji użyto `ls /var/www/html`.
3. W projekcie zmieniono `/etc/apache2/ports.conf`, wskazując `Listen 8080`. Uwaga techniczna: warto zweryfikować także port VirtualHost oraz to, czy inny proces nie zajmuje portu. Burp listener na zrzucie również ma `127.0.0.1:8080`. Obie usługi na tym samym IP i porcie nie mogą jednocześnie nasłuchiwać; dokumentacja nie wyjaśnia dokładnie rozdzielenia interfejsów.
4. W Mozilla Firefox ustawiono proxy i dodano certyfikat CA Burp. Zrzut HTTP history pokazuje treść HTML. Dodatkowa uwaga: można używać różnych portów, ale nie jest to udokumentowane ustawienie tego projektu.
5. Zakodowany tekst Base64 doprowadził do komunikatu `Find me in the network!`.

```bash
printf '%s' 'Find me in the network!' | base64
printf '%s' 'RmluZCBtZSBpbiB0aGUgbmV0d29yayE=' | base64 -d
```

Base64 jest kodowaniem, a nie szyfrowaniem. W ARP inventory odnotowano `192.168.0.1` i `192.168.0.11`; drugi adres został wyróżniony jako VM Metasploitable. Wskazanie MAC producenta Oracle/PCS Systemtechnik nie jest dowodem wersji systemu.

## Task 3 — sieć i usługi

Własna maszyna Metasploitable była skanowana poleceniem:

```bash
nmap -sS -oX scan.xml 192.168.0.11
```

Historyczny wynik Nmap pokazał 23 otwarte porty TCP i 977 zamkniętych. Zrzut dokumentuje wersję Nmap 7.80 oraz 0,28 s wykonania. Wynik nie jest obietnicą powtarzalnego czasu.

| Port | Usługa według inwentaryzacji |
|---:|---|
| 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | rpcbind |
| 139 | NetBIOS-SSN |
| 445 | microsoft-ds / SMB |
| 512 | exec |
| 513 | login |
| 514 | shell |
| 1099 | rmiregistry |
| 1524 | ingreslock |
| 2049 | NFS |
| 2121 | ccproxy-ftp |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |
| 6000 | X11 |
| 6667 | IRC |
| 8009 | AJP13 |
| 8180 | unknown |

Następnie w `msfconsole` wykonano ćwiczenia z `vsftpd_234_backdoor` oraz `usermap_script`. Zrzuty pokazują sesję shell, `whoami` z wynikiem `root` i identyfikację hosta `metasploitable`. Polecenia identyfikacyjne widoczne na zrzutach: `whoami`, `hostname`, `pwd`, `ls` i `uname -a`. To dowody wysokich uprawnień w celowo podatnej VM; nie oznaczają, że dowolny host FTP lub Samba ma tę samą lukę. Port 3632 zwykle dotyczy distccd; sekcja podpisana „protocol 3632” powtarza jednak zrzut FTP (port 21), więc eksploatacja distccd nie jest udokumentowana tym obrazem. RCE i wynik zdalnej sesji są historycznymi obserwacjami, nie procedurą do atakowania dowolnych usług.

## Task 4 — analiza zdalnego dostępu i walidacja dowodów

W projekcie pojawia się plik `8572.c` z lokalnej bazy Exploit DB i ścieżka `/var/www/html/`. Nie pokazano pełnej treści programu ani kompletnej procedury jego wykorzystania. Po sesji Samba widoczny jest transfer pliku `run` do `/tmp/run` z HTTP 200 OK, długość 50 bajtów. W kolejnych próbach odnotowano `Connection refused` dla połączenia na TCP/4444. Końcowy zrzut potwierdza połączenie z `192.168.0.11:60358` do `192.168.0.15:4444`, po czym `whoami` zwraca `root`, `hostname` zwraca `metasploitable`, a `uname -a` pokazuje Linux 2.6.24-16-server, i686. Sam fakt wcześniejszego `whoami root` oznacza, że nie ma podstaw, aby uznać dalszą część za niezależnie udowodnioną eskalację uprawnień. Nie uruchamiamy kodu nieznanego pochodzenia ani nie rekonstruujemy instrukcji ustanawiania zdalnej powłoki.

## Dodatkowe zalecenia techniczne (nie są zadaniem projektu)

- Ograniczyć ekspozycję portów, usunąć zbędne usługi, zwłaszcza Telnet i niepotrzebne legacy RPC/SMB/FTP.
- Zaktualizować podatne wersje, rozważyć wymianę systemu niewspieranego.
- Wymusić silne hasła, ochronę poświadczeń i bezpieczne protokoły.
- Monitorować logi uwierzytelnienia, nowe procesy, transfery do `/tmp`, nietypowe połączenia zwrotne i aktywność usług.
- Raportować tylko potwierdzone obserwacje; nie utożsamiać skanu portu z potwierdzoną podatnością. Po ćwiczeniu cofnąć snapshot.
