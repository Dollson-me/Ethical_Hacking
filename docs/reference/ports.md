# Protokoły i porty

Porty domyślne nie potwierdzają usługi. Nmap i logi powinny odróżniać protokół transportowy oraz stan połączenia.

| Port | Transport | Typowa usługa |
|---:|---|---|
| 20/21 | TCP | FTP data/control |
| 22 | TCP | SSH / SFTP |
| 23 | TCP | Telnet |
| 25 | TCP | SMTP |
| 53 | UDP/TCP | DNS |
| 67/68 | UDP | DHCP |
| 80 | TCP | HTTP |
| 110 | TCP | POP3 |
| 111 | TCP/UDP | rpcbind |
| 139 | TCP | NetBIOS session |
| 143 | TCP | IMAP |
| 161/162 | UDP (zwykle) | SNMP/traps |
| 443 | TCP/UDP | HTTPS / HTTP/3 |
| 445 | TCP | SMB |
| 512/513/514 | TCP | legacy rexec/rlogin/rsh |
| 1099 | TCP | Java RMI registry |
| 2049 | TCP/UDP | NFS |
| 3306 | TCP | MySQL/MariaDB |
| 3389 | TCP/UDP | RDP |
| 3632 | TCP | distccd |
| 4444 | TCP | Przykładowy port aplikacji testowych, nie przypisuje sam w sobie C2 |
| 5432 | TCP | PostgreSQL |
| 5900 | TCP | VNC |
| 6000 | TCP | X11 |
| 6667 | TCP | IRC |
| 7474/7687 | TCP | Neo4j HTTP/Bolt (typowe historyczne) |
| 8000/8080/8180 | TCP | Alternatywny HTTP/proxy zależnie od konfiguracji |
| 8009 | TCP | AJP |

ARP działa na warstwie łącza bez numerów portów TCP/UDP; ICMP używa typów i kodów.
