# Indeks poleceń i konfiguracji

Polecenia służą własnemu środowisku laboratoryjnemu. Przed uruchomieniem sprawdź ścieżki, uprawnienia i zakres.

## Środowisko testowe: Kali, Windows i izolacja

[Opis i kontekst](../01-introduction/lab-environment.md)

```bash
ip -br addr
ip route
ping -c 3 192.168.56.20
```

```powershell
ipconfig /all
Get-NetIPConfiguration
```

## Network scanning, Nmap i TCP

[Opis i kontekst](../02-network-scanning/nmap.md)

```bash
nmap -h
nmap -sT -sV -p 22,80,443 127.0.0.1
nmap -sT -p 80,443 -oX scan.xml 127.0.0.1
```

```bash
nmap --script-help http-title
nmap -sT -p 8000 --script http-title 127.0.0.1
```

## Netdiscover, Hping3, Masscan, Zenmap i bannery

[Opis i kontekst](../02-network-scanning/tools.md)

```bash
# Terminal 1: kontrolowany serwer lokalny
python3 -m http.server 8000 --bind 127.0.0.1
# Terminal 2
curl -I http://127.0.0.1:8000/
```

## On-path, ARP poisoning, DNS poisoning i port stealing

[Opis i kontekst](../03-on-path/arp-dns.md)

```bash
ip neigh show
arp -a
cat /proc/sys/net/ipv4/ip_forward
```

```cmd
arp -a
```

```bash
cat /etc/hosts
getent hosts localhost
nslookup localhost
```

## SSL stripping, HTTPS, HSTS i analiza TLS

[Opis i kontekst](../03-on-path/tls.md)

```bash
curl -I http://127.0.0.1:8000/
openssl version
```

## Hasła, funkcje skrótu i typy ataków

[Opis i kontekst](../04-brute-force/password-hashes.md)

```bash
printf '%s' 'hello' | md5sum
printf '%s' 'hello' | sha1sum
printf '%s' 'hello' | sha256sum
printf '%s' 'hello' | sha512sum
```

## John the Ripper, Hashcat i narzędzia do oceny haseł

[Opis i kontekst](../04-brute-force/tools.md)

```bash
john --help
hashcat --help
hashcat -I
```

## Social Engineering — techniki i przeciwdziałanie

[Opis i kontekst](../05-social-engineering/social-engineering.md)

```powershell
Get-Item .\sample.zip | Select-Object Name,Extension,Length
Get-FileHash .\sample.zip -Algorithm SHA256
```

## CVE, SearchSploit i Metasploit Framework

[Opis i kontekst](../06-infrastructure/vulnerabilities.md)

```bash
searchsploit --help
searchsploit openssh
searchsploit -u
```

## Post-exploitation, ukrywanie kont i słabe ACL usług

[Opis i kontekst](../07-windows-privilege-escalation/post-exploitation.md)

```powershell
Get-CimInstance Win32_Service | Select-Object Name,StartName,PathName,State
Get-LocalUser
Get-LocalGroupMember -Group 'Administrators'
```

```cmd
sc.exe qc Spooler
sc.exe sdshow Spooler
icacls C:\Windows\System32\spoolsv.exe
```

## Windows — uprawnienia, boot, konta i Winlogon

[Opis i kontekst](../07-windows-privilege-escalation/windows-privileges.md)

```cmd
whoami
whoami /groups
net user
net localgroup
net localgroup administrators
net user %USERNAME%
```

```powershell
Get-AuthenticodeSignature "$env:windir\System32\sethc.exe"
Get-FileHash "$env:windir\System32\utilman.exe" -Algorithm SHA256
Get-BitLockerVolume
```

## Linux Local PE, GRUB i zabezpieczenie bootowania

[Opis i kontekst](../08-linux-privilege-escalation/boot.md)

```bash
lsblk -f
findmnt /
cat /proc/cmdline
systemctl get-default
sudo -l
```

## Linux Remote PE, race condition i Dirty COW

[Opis i kontekst](../08-linux-privilege-escalation/kernel.md)

```bash
uname -a
uname -r
cat /etc/os-release
id
```

## Linux — /etc/passwd, shadow, ACL i uprawnienia

[Opis i kontekst](../08-linux-privilege-escalation/permissions.md)

```bash
id
ls -l
stat /etc/passwd
stat /etc/shadow
getent passwd "$USER"
```

```bash
mkdir -p "$HOME/eh-permissions-lab"
touch "$HOME/eh-permissions-lab/demo.txt"
chmod 640 "$HOME/eh-permissions-lab/demo.txt"
ls -l "$HOME/eh-permissions-lab/demo.txt"
chmod u+x "$HOME/eh-permissions-lab/demo.txt"
getfacl "$HOME/eh-permissions-lab/demo.txt"
```

## Apache2, TLS, certyfikaty i bezpieczna konfiguracja

[Opis i kontekst](../09-web-fundamentals/apache-tls.md)

```bash
sudo apt install apache2
sudo systemctl start apache2
sudo apache2ctl configtest
sudo systemctl status apache2
ls /etc/apache2/conf-available/
```

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 7   -keyout lab.key -out lab.crt -subj '/CN=localhost'   -addext 'subjectAltName=DNS:localhost,IP:127.0.0.1'
chmod 600 lab.key
openssl x509 -in lab.crt -noout -subject -issuer -dates
```

## HTTP — wiadomości, metody, wersje, kody i nagłówki

[Opis i kontekst](../09-web-fundamentals/http.md)

```bash
curl -i http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/
curl -i -X OPTIONS http://127.0.0.1:8000/
```

## Bazy danych, SQL, MySQL i MariaDB

[Opis i kontekst](../11-sql-injection/database.md)

```bash
sudo apt install mariadb-server mariadb-client
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo mariadb
```

```sql
CREATE DATABASE IF NOT EXISTS eh_lab;
USE eh_lab;
CREATE TABLE attackers(id INT PRIMARY KEY, username VARCHAR(15), password VARCHAR(15), country VARCHAR(15), iq INT);
CREATE TABLE defenders(id INT PRIMARY KEY, username VARCHAR(15), password VARCHAR(15), country VARCHAR(15), iq INT);
INSERT INTO attackers(id, username, password, country, iq) VALUES (1234, 'John', 'password1', 'PL', 100);
INSERT INTO defenders(id, username, password, country, iq) VALUES (12345, 'Johny', 'password1990', 'UK', 120);
SELECT * FROM attackers ORDER BY id DESC;
SELECT * FROM attackers UNION SELECT * FROM defenders;
SHOW TABLES;
DESCRIBE attackers;
SHOW COLUMNS FROM attackers;
```

## SQL — operatory, funkcje, filtrowanie i metadane

[Opis i kontekst](../11-sql-injection/queries.md)

```sql
SELECT username, country FROM attackers WHERE iq >= 100 ORDER BY username ASC;
SELECT country, COUNT(*) AS n FROM attackers GROUP BY country HAVING COUNT(*) >= 1;
SELECT DISTINCT country FROM defenders;
SELECT username FROM attackers WHERE username LIKE 'J%';
SELECT username FROM attackers WHERE id IN (1234, 12345);
SELECT username FROM attackers WHERE iq BETWEEN 90 AND 120;
SELECT username FROM attackers LIMIT 1 OFFSET 0;
SELECT username FROM attackers UNION ALL SELECT username FROM defenders;
```

```sql
SELECT table_name FROM information_schema.tables WHERE table_schema = 'eh_lab';
SELECT column_name, data_type FROM information_schema.columns
WHERE table_schema = 'eh_lab' AND table_name = 'attackers';
SELECT DATABASE(), VERSION(), CURRENT_USER();
SELECT CONCAT('Hello', ' ', 'World'), SUBSTRING('Python', 1, 3);
```

## Vulnerability assessment i automatyczne skanery

[Opis i kontekst](../12-penetration-testing/scanners.md)

```bash
nikto -Help
curl -I http://127.0.0.1:8000/
```

## EH-02-L1 — Investigate the Network

[Oryginalny cel i polecenia](../labs/eh-02-l1.md)

```bash
nmap -h
nmap -sV 127.0.0.1
nmap --script-help http-enum
```

## EH-09-L1 — Personal HTTP Server

[Opis i kontekst](../labs/eh-09-l1.md)

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -I http://127.0.0.1:8000/
```

## Ethical Hacking Final Project — przebieg i wyniki

[Opis i kontekst](../projects/final-project.md)

```bash
printf '%s' 'Find me in the network!' | base64
printf '%s' 'RmluZCBtZSBpbiB0aGUgbmV0d29yayE=' | base64 -d
```

## Polecenia zachowane 

- [Skanowanie i filtr Wireshark](../labs/eh-02-l1.md)
- [Odzyskiwanie dostępu do własnego archiwum](../projects/final-project.md)
- [Oryginalna składnia SQL i eksport danych](../labs/eh-11-l1.md)
- [Konfiguracja Apache](../labs/eh-09-l1.md)
- [Net.exe](../labs/eh-sp-net.md)
