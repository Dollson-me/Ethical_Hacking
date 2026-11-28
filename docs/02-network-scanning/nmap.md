# Network scanning, Nmap i TCP

## Rozpoznanie sieci

Network scanning pozwala ustalić topologię, zakres adresów, liczbę hostów, porty, usługi i ich wersje. Host discovery odpowiada na pytanie o osiągalność, port scan o stan portu, fingerprinting o cechy systemu lub usługi. Enumeracja zbiera bardziej szczegółowe dane. Otwarty port nie jest sam w sobie podatnością; numer portu nie gwarantuje rodzaju usługi. Banner może być wyłączony, zmieniony albo pochodzić z proxy.

Nmap jest wieloplatformowym narzędziem do inwentaryzacji sieci i audytu. Bez podanych opcji standardowy skan sprawdza najczęściej używane porty TCP. Niektóre metody wymagają raw sockets i odpowiednich uprawnień. libpcap służy do przechwytywania pakietów.

| Flaga TCP | Funkcja |
|---|---|
| SYN | Synchronizuje numery sekwencyjne przy ustanawianiu połączenia. |
| ACK | Potwierdza odebrane dane. |
| PSH | Sugeruje szybkie przekazanie danych do aplikacji. |
| URG | Wskazuje ważność urgent pointer. |
| RST | Resetuje połączenie. |
| FIN | Kończy wysyłanie danych w danym kierunku. |

```mermaid
sequenceDiagram
 participant C as Klient
 participant S as Serwer
 C->>S: SYN
 S->>C: SYN/ACK
 C->>S: ACK
```

## Rodzaje skanów

| Typ | Interpretacja |
|---|---|
| TCP Connect | Ustanawia pełne połączenie przez API systemu; usługa może je odnotować. |
| SYN / half-open | Analizuje odpowiedź na SYN bez końcowego zestawienia pełnej sesji; SYN/ACK wskazuje otwarcie, RST zamknięcie. Nie jest niewidoczny dla IDS. |
| FIN | W niektórych stosach zamknięty port odpowiada RST, otwarty może nie odpowiedzieć. Brak odpowiedzi nie dowodzi otwarcia. |
| UDP | ICMP Port Unreachable zwykle oznacza closed; odpowiedź aplikacyjna oznacza open; brak odpowiedzi często open\|filtered. DNS, SNMP i DHCP to przykłady usług UDP. |
| Ping / host discovery | ICMP echo i inne sondy; firewall może je filtrować. |

| Stan Nmap | Znaczenie |
|---|---|
| open | Aplikacja przyjmuje połączenia lub datagramy. |
| closed | Host odpowiedział, ale port nie ma nasłuchującej usługi. |
| filtered | Filtracja lub brak jednoznacznej odpowiedzi uniemożliwia klasyfikację. |
| unfiltered | Port jest osiągalny, lecz nieznany stan open/closed. |
| open\|filtered | Brak rozróżnienia między otwartym i filtrowanym. |
| closed\|filtered | Brak rozróżnienia między zamkniętym i filtrowanym. |

TCP i UDP mają 65536 numerów portów (0–65535; 0 jest zarezerwowany). Skan pełnego zakresu UDP może trwać bardzo długo zależnie od odpowiedzi i limitów ICMP; nie ma jednej gwarantowanej wartości czasu.

## Opcje i polecenia diagnostyczne

| Opcja | Działanie |
|---|---|
| `-sT` | TCP connect. |
| `-sS` | TCP SYN. |
| `-sU` | UDP. |
| `-sV` | Wykrywanie wersji usługi. |
| `-O` | Fingerprint systemu operacyjnego. |
| `-p` | Wybór portów. |
| `-6` | IPv6. |
| `-Pn` | Pomija etap host discovery, nie wyłącza wszystkich rodzajów ARP w LAN. |
| `-sn` | Wykrywanie hostów bez skanu portów. |
| `-oX` | Zapis wyniku XML. |
| `-d` | Wyjście diagnostyczne. |
| `-h` | Pomoc. |

Przykład na własnym komputerze lub VM z wyraźnie ograniczonym zakresem:

```bash
nmap -h
nmap -sT -sV -p 22,80,443 127.0.0.1
nmap -sT -p 80,443 -oX scan.xml 127.0.0.1
```

Filtr Wireshark dla odpowiedzi SYN/ACK:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

## Firewall i IDS

Proxy pośredniczy w ruchu, fragmentacja dzieli pakiety, decoy oznacza dodatkowe pozorne źródła, a timing zmienia tempo ruchu. Takie właściwości mogą utrudnić interpretację telemetrii. IDS powinien analizować zachowanie w czasie, reassembly, liczbę portów/hostów, nie tylko prosty próg liczbowy. Opcje proxy Nmap nie obejmują automatycznie wszystkich faz skanu. Nie należy obiecywać niewykrywalności skanowania.

## Nmap Scripting Engine (NSE)

NSE wykorzystuje Lua do automatyzacji i dodatkowych zapytań. Skrypty mogą mieć kategorie (np. default, safe, discovery, vuln); nie każda kategoria jest bezpieczna dla produkcji. Skrypty standardowo można znaleźć w `/usr/share/nmap/scripts/`. `--script` wybiera skrypt/kategorię, `--script-args` przekazuje parametry, `--script-help` pokazuje opis, `-sC` uruchamia zestaw domyślny. Reguły wykonania: `prerule` przed hostami, `hostrule` dla hosta, `portrule` dla portu, `postrule` po skanowaniu. Najpierw sprawdź dokumentację i wpływ skryptu.

```bash
nmap --script-help http-title
nmap -sT -p 8000 --script http-title 127.0.0.1
```
filtr Wireshark `tcp.flags.syn == 1 && tcp.flags.ack == 1`, który wyświetla pakiety mające ustawione jednocześnie SYN i ACK. SYN-ACK jest typową odpowiedzią nasłuchującego portu TCP podczas zestawiania połączenia.

Vulscan porównuje wykryte wersje z informacjami o podatnościach; wyniki są kandydatami do ręcznej walidacji, nie potwierdzeniem wykorzystania luki.
