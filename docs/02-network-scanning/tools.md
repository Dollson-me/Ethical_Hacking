# Netdiscover, Hping3, Masscan, Zenmap i bannery

## Netdiscover i ARP

Netdiscover wyszukuje urządzenia w segmencie Ethernet przez ARP, zbiera IP, MAC, liczbę pakietów i przypuszczalnego producenta na podstawie OUI. Wspiera aktywne zapytania oraz pasywne słuchanie, zakresy podsieci i sieci bez DHCP. `-i` wskazuje interfejs, `-r` zakres, `-p` tryb pasywny. ARP nie przechodzi zwykle przez router i dotyczy IPv4. MAC producenta nie dowodzi typu systemu.

## Hping3 i Masscan

Hping3 jest generatorem pakietów TCP/IP, umożliwia testy ICMP, TCP i UDP i analizę odpowiedzi. Duża liczba pakietów może spowodować DoS, dlatego nie stosuj trybów flood na współdzielonej sieci. Masscan wykonuje asynchroniczne skanowanie portów z wysoką przepustowością; prędkość zależy od konfiguracji i sprzętu. Szybki skan nie zastępuje walidacji usług Nmap. Dokumentacyjne polecenia: `hping3 --help`, `masscan --help`, `man masscan`. Asynchroniczność w Masscan oznacza rozdzielenie wysyłania sond i odbioru odpowiedzi, a nie transmisję znaków ze start/stop bitami.

## Zenmap

GUI Nmap oferuje pole Target, Profile i Command, zakładki Nmap Output, Ports/Hosts, Topology, Host Details oraz Scans. Profile można modyfikować, a wizualizacja topologii nie musi odzwierciedlać fizycznego okablowania. Dostępność pakietu zależy od wersji systemu.

## Banner grabbing i Sparta

Banner to tekst lub metadane zwracane przez usługę; mogą ujawniać wersję serwera i technologię. Do badania własnego HTTP użyj curl albo Netcat; Telnet nie szyfruje danych i nie nadaje się do przesyłania sekretów. Sparta to historyczne GUI integrujące skanowanie, fingerprinting i narzędzia zewnętrzne; automatyczne testy mogą dawać fałszywe wyniki.

```bash
# Terminal 1: kontrolowany serwer lokalny
python3 -m http.server 8000 --bind 127.0.0.1
# Terminal 2
curl -I http://127.0.0.1:8000/
```

`Server`, `Date`, `Content-Type`, `Content-Length` są nagłówkami odpowiedzi. Zmiana nagłówka Server może ograniczyć ujawnianie wersji, lecz nie usuwa podatności.
