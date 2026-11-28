# Ethical Hacking — Knowledge Base

> Samodzielna baza wiedzy technicznej, przeznaczona do nauki cyberbezpieczeństwa i autoryzowanych testów w izolowanych środowiskach. Definicje, technologie, komendy, procedury, detekcja, naprawa i raportowanie.

## Nawigacja

1. [Introduction to Ethical Hacking](01-introduction/index.md)
2. [Network Scanning](02-network-scanning/index.md)
3. [On-Path Attacks](03-on-path/index.md)
4. [Brute-Force](04-brute-force/index.md)
5. [Social Engineering](05-social-engineering/index.md)
6. [Infrastructure Attacks](06-infrastructure/index.md)
7. [Windows Privilege Escalation](07-windows-privilege-escalation/index.md)
8. [Linux Privilege Escalation](08-linux-privilege-escalation/index.md)
9. [Web Application Security Fundamentals](09-web-fundamentals/index.md)
10. [XSS & File Inclusion](10-xss-file-inclusion/index.md)
11. [SQL Injection](11-sql-injection/index.md)
12. [Penetration Testing](12-penetration-testing/index.md)

- [Laboratoria i short practices](labs/index.md)
- [Final Project](projects/final-project.md)
- [Learning Path](learning-path.md)
- [Indeks poleceń](reference/commands.md)
- [Protokoły i porty](reference/ports.md)
- [Słownik](reference/glossary.md)

## Zakres i zasady

Laboratoria zachowują oryginalne cele i nazwy. Dostępne informacje i polecenia są oddzielone od dodatkowych przykładów; brak pełnej instrukcji lub rozwiązania jest jawnie oznaczony. Pracuj wyłącznie w zatwierdzonym, izolowanym środowisku. Starsze systemy i narzędzia mają charakter historyczny.

## Programy, biblioteki i technologie

- **Systemy i laboratoria:** Kali Linux; Debian; Windows 7; Windows Recovery; Hiren’s BootCD; VirtualBox; VMware (alternatywa); Metasploitable; pfSense; Protectli; Canvas/Hackampus; bWAPP; XAMPP.
- **Recon i analiza sieci:** Cisco Talos; Check Point Threat Map; Fortinet Threat Map; Nmap; NSE/Lua; Vulscan; Netdiscover; Hping3; Masscan; Zenmap; Sparta; Wireshark; Netcat (nc); Telnet; Scapy; Shodan.
- **On-path i TLS:** dsniff; arpspoof; Bettercap; Ettercap; XArp; iptables; SSLStrip; testssl.sh; OpenSSL; DNSSEC; HSTS.
- **Hasła i skróty:** John the Ripper; John Jumbo; rar2john; zip2john; pdf2john; Hashcat; oclHashcat; GPUHASH.me; Free Password Hash Cracker; Crunch; CUPP; CeWL; Hydra; Medusa; Ncrack; RockYou; Fail2Ban; cap2hashcat; CUDA; OpenCL.
- **Social Engineering:** HTTrack; SEToolkit; HiddenEye; ngrok; Sherlock; Sendmail; Bitly; WinRAR; Digispark; Arduino; Character Map; SpoofCard; KakaDo; Facebrok (historyczny przykład); BadUSB.
- **Infrastruktura i uprawnienia:** CVE Details; CVE/MITRE; Exploit DB; SearchSploit; GHDB; Metasploit Framework; msfconsole; msfvenom; Meterpreter; BloodHound; SharpHound; Neo4j; Mimikatz; PsExec; AnyDesk; Regedit; BitLocker; net.exe; bcdedit; GRUB; gcc; g++; sudo; unshadow; FTP/TFTP/SCP; wget; curl.
- **Web i aplikacje:** Apache HTTP Server; Nginx; IIS; PHP; ASP.NET; JSP; CGI; HTML; CSS; JavaScript; jQuery; AJAX; Angular; React; Vue; Backbone.js; Node.js; Fiddler; Burp Suite; OWASP ZAP; XSS Hunter; Firefox; Chrome; MySQL; MariaDB; Oracle Database; PostgreSQL; MongoDB; Redis; Cassandra; SQLMap.
- **Skanery i raportowanie:** Nikto; Acunetix; Netsparker; Vega; WhatWeb; Wappalyzer; WPScan; CMS Explorer; DirBuster; dirb; BuiltWith; OWASP Top 10; OWASP WSTG; CVSS; MDN; Securitum; The Hacker News.

## Odnośniki kursowe — publiczne

- <https://basewin.pl/7.pl+en.html>
- <https://threatmap.checkpoint.com>
- <https://www.digitalocean.com/blog>
- <https://threatmap.fortiguard.com>
- <https://www.stationx.net/nmap-cheat-sheet/>
- <https://linux.die.net/man/1/nmap>
- <https://nmap.org/book/man-nse.html>
- <https://github.com/scipag/vulscan>
- <https://www.pfsense.org/download/>
- <https://eu.protectli.com>
- <https://github.com/drwetter/testssl.sh>
- <https://github.com/drwetter/testssl.sh.git>
- <https://hashcat.net/cap2hashcat/>
- <https://www.hackingarticles.in/windows-privilege-escalation-weak-services-permission/>
- <https://github.com/sherlock-project/sherlock>
- <https://github.com/sherlock-project/sherlock.git>
- <https://ngrok.com>
- <https://www.offsec.com/metasploit-unleashed/>
- <https://www.youtube.com/watch?v=f6x0hBerObM>
- <https://github.com/epi052/cve-2018-15473>
- <https://developer.mozilla.org/en-US/>
- <https://owasp.org/>
- <https://sekurak.pl/czlowiek-do-zadan-specjalnych-poszukiwany-do-banku-bgk-dolacz-do-cyberteam/>
- <https://www.apachefriends.org/pl/download.html>
- <https://owasp.org/www-project-web-security-testing-guide/assets/archive/OWASP_Testing_Guide_v4.pdf>
- <https://github.com/sullo/nikto>
- <https://www.zaproxy.org/>
- <https://portswigger.net/burp/communitydownload>
- <https://www.axiomlaw.com/guides/cyber-law>
- <https://securitum.page>
- <https://www.secureworldexpo.com/industry-news/6-live-cyber-attack-maps>
- <https://talosintelligence.com/>
- <https://zerodium.com/program.html#changelog>
- <https://www.youtube.com/watch?v=clyOpSF3E3c>
- <https://rockit.cloud/2020/02/18/the-most-commonly-used-password-in-2020-is/>
- <https://www.shodan.io/explore>
- <https://www.zdnet.com/article/a-quarter-of-major-cmss-use-outdated-md5-as-the-default-password-hashing-scheme/>
- <https://openwall.info/wiki/john/GPU>
- <https://hash.co.uk/>
- <https://github.com/jmk-foofus/medusa>
- <https://bitly.com/>
- <http://www.iptrackeronline.com/email-header-analysis.php>
- <https://www.youtube.com/watch?v=PWWN3Rq4gzw>
- <https://github.com/trustedsec/social-engineer-toolkit>
- <https://github.com/DarkSecDevelopers/HiddenEye.git>
- <https://www.cvedetails.com/>
- <https://www.exploit-db.com/>
- <https://cve.mitre.org/>
- <https://github.com/BloodHoundAD/SharpHound3>
- <https://www.microsoft.com/en-gb/accessibility/windows>
- <https://www.w3schools.com/>
- <https://httpd.apache.org/docs/>
- <https://www.thehackernews.com/>


## Dodatkowe oficjalne materiały

- <https://www.kali.org/>
- <https://www.virtualbox.org/>
- <https://nmap.org/>
- <https://www.wireshark.org/>
- <https://www.openwall.com/john/>
- <https://hashcat.net/hashcat/>
- <https://www.metasploit.com/>
- <https://portswigger.net/web-security>
- <https://owasp.org/www-project-web-security-testing-guide/>
- <https://www.php.net/>
- <https://mariadb.com/kb/en/>
- <https://www.openssl.org/>
- <https://www.first.org/cvss/>
- <https://www.cve.org/>
