# CVE, SearchSploit i Metasploit Framework

## Etapy testu infrastruktury

Rozpoznanie (mapa sieci i porty), enumeracja (szczegóły usług), analiza podatności, kontrolowana walidacja, ocena uprawnień, ocena potencjalnych ścieżek lateral movement i raportowanie. Weryfikacja ma pokazać wpływ słabości bez zbędnych szkód. CVE to identyfikator publicznie opisanej podatności; CVSS to model oceny dotkliwości, nie dowód realnego ryzyka. CVE Details, CVE/MITRE i Exploit Database (w tym GHDB, Google Hacking Database) są katalogami pomocnymi przy identyfikacji. SearchSploit jest lokalnym interfejsem do Exploit DB; może porównywać wyniki z XML Nmap. Wynik wyszukania nie przesądza, czy dana wersja jest rzeczywiście podatna; dystrybucje backportują poprawki.

```bash
searchsploit --help
searchsploit openssh
searchsploit -u
```

`-u` aktualizuje bazę, `--nmap` przyjmuje wynik XML, `-m` kopiuje wpis do bieżącego katalogu. Kopia kodu nie jest zgodą na jego wykonanie. Analizuj kod w izolacji przed jakimkolwiek testem.

## Metasploit

Metasploit Framework to modularne środowisko testowania bezpieczeństwa; `msfconsole` to konsola. Baza danych może przechowywać hosty, usługi i wyniki. `db_nmap` uruchamia Nmap z integracją bazy, `db_import` importuje wyniki, `services` wyświetla usługi, `hosts` hosty. Wymaga działającej konfiguracji bazy danych. Nie uruchamiaj nieznanych modułów na przypadkowych systemach.

| Moduł | Znaczenie |
|---|---|
| exploit | Implementacja metody wykorzystania słabości. |
| payload | Kod wykonywany po udanej walidacji/eksploatacji. |
| auxiliary | Funkcje pomocnicze, np. skanery i narzędzia diagnostyczne. |
| post | Funkcje po uzyskaniu sesji. |
| encoder | Zmiana reprezentacji kodu, nie gwarancja obejścia detekcji. |
| nop | Instrukcje bez istotnej operacji, np. do wyrównania. |
| evasion | Klasa modułów związanych z obchodzeniem zabezpieczeń. |

W trybie analizy dokumentacji:

```text
msfconsole
help
search type:auxiliary name:scanner
info auxiliary/scanner/http/http_version
show options
services
hosts
```

`use` wybiera moduł, `show info`/`info` dokumentację, `show targets` listę wariantów. `RHOSTS`/`RHOST` oznacza hosty/host zdalny, `RPORT` port zdalny, `LHOST` adres lokalnego końca połączenia, `LPORT` port lokalny; nie należy mylić `RPORT` z adresem IP. `run`/`exploit` uruchamia moduł. `check` sprawdza podatność tylko w modułach, które to implementują. Resource scripts (`.rc`) to zapis poleceń, które można wczytać przez `msfconsole -r`; `makerc` zapisuje polecenia. Historyczna ścieżka: `/usr/share/metasploit-framework/scripts/resource/`. Przed wykonaniem sprawdź wszystkie polecenia skryptu.

## Reverse shell, bind shell, Meterpreter

Bind shell nasłuchuje na hoście docelowym, reverse shell inicjuje połączenie z hosta docelowego do kontrolera. Nie każdy reverse connection jest złośliwy, ale nietypowe połączenie wychodzące procesu potomnego jest ważnym sygnałem. HTTP(S), ICMP i DNS mogą przenosić różne dane, w tym C2; monitoruj zachowanie, nie sam numer portu. `msfvenom` łączy historyczne funkcje msfpayload i msfencode; może tworzyć payloady w różnych formatach. Meterpreter zapewnia funkcje interakcji z sesją, nie ogranicza się zawsze do DLL ani pracy wyłącznie w RAM; antywirus i EDR mogą go wykryć. Komendy `getuid`, `pwd`, `ls`, `cd`, `sessions -i`, `background` opisują kontekst sesji i nawigację. `download` przesyła pliki, `clearev` usuwa logi zdarzeń Windows (narusza integralność dowodów); `run` uruchamia moduł post, migracja zmienia proces sesji. Nie usuwaj logów i nie pobieraj danych bez uzgodnienia.

Ochrona: poprawki, EDR, firewall/egress filtering, ograniczenie uprawnień, wykrywanie nietypowych procesów, segmentacja, monitoring DNS i centralne logi.
