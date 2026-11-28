# On-path, ARP poisoning, DNS poisoning i port stealing

## On-path (MITM)

Atak on-path polega na umieszczeniu nieuprawnionego pośrednika na ścieżce komunikacji dwóch stron. Umożliwia obserwację, przekazywanie lub modyfikowanie nieszyfrowanych danych. W WLAN medium radiowe ułatwia obserwację, ale szyfrowanie Wi-Fi i TLS ogranicza odczyt. W LAN switch przekazuje unicast zgodnie z tablicą MAC, więc zwykła obecność w sieci nie oznacza dostępu do każdego pakietu.

ARP (Address Resolution Protocol) mapuje adres IPv4 na MAC w lokalnej domenie broadcast. Host wysyła request, odpowiedź podaje MAC, a wynik jest przechowywany w cache. Protokół nie ma wbudowanej kryptograficznej autentykacji. Gratuitous ARP to ogłoszenie mapowania bez wcześniejszego zwykłego zapytania; legalnie występuje przy zmianie adresu i failover.

ARP poisoning wykorzystuje fałszywe mapowania, przez co urządzenie wysyła ramki na MAC inny niż oczekiwany. W wariancie dwukierunkowym pośrednik podszywa się pod bramę wobec hosta i pod host wobec bramy. Brak przekazywania pakietów może spowodować DoS. `arpspoof` (dsniff), Bettercap i Ettercap to narzędzia związane z testami on-path. `/proc/sys/net/ipv4/ip_forward` to przełącznik routingu IPv4 w Linuksie (0 wyłączony, 1 włączony); sprawdzanie stanu nie wymaga zmiany konfiguracji.

```mermaid
flowchart LR
 H[Host] -->|Normalnie| G[Brama]
 H -. Fałszywe mapowanie .-> M[Pośrednik]
 M -. Ruch przekazywany .-> G
```

## Diagnostyka i ochrona

```bash
ip neigh show
arp -a
cat /proc/sys/net/ipv4/ip_forward
```

```cmd
arp -a
```

Windows umożliwia administracyjne wyczyszczenie cache poleceniem `netsh interface ip delete arpcache`; po nim tablica buduje się ponownie. W Wireshark użyj `arp` lub `arp.opcode == 2`. Porównaj IP bramy i MAC z inwentaryzacją, sprawdź zmiany w czasie i powtórzenia. Ten sam MAC dla wielu IP może być legalny (proxy ARP, wirtualizacja), więc nie dowodzi ataku samodzielnie. XArp to historyczne narzędzie wykrywania anomalii. Dynamic ARP Inspection, DHCP snooping, segmentacja i kontrola dostępu chronią L2; statyczne ARP ma ograniczoną skalowalność. TLS chroni treść, lecz nie zapobiega samemu poisoningowi.

## DNS poisoning

DNS rozwiązuje nazwy na rekordy, np. A (IPv4), AAAA (IPv6). Fałszywa odpowiedź może przekierować klienta na nieoczekiwany adres. Atak on-path jest jedną z możliwości, ale cache poisoning i zmiana konfiguracji resolvera nie wymagają zawsze ARP spoofingu. DNSSEC zapewnia weryfikację autentyczności podpisanych rekordów, nie poufność. DoH/DoT chronią transport do resolvera; certyfikat TLS chroni tożsamość usługi niezależnie od DNS.

| System | Lokalizacja hosts |
|---|---|
| Windows | `%WinDir%\System32\drivers\etc\hosts` |
| Linux | `/etc/hosts` |
| macOS | `/private/etc/hosts` (także `/etc/hosts`) |

`hosts` jest lokalną statyczną mapą, nie zwykłym cache DNS. Kolejność rozwiązywania nazw zależy od OS i konfiguracji. Zmiany wymagają uprawnień administracyjnych. Bettercap zawiera moduły ARP/DNS; wykrywanie powinno opierać się na porównaniu odpowiedzi DNS, logach i walidacji certyfikatów.

```bash
cat /etc/hosts
getent hosts localhost
nslookup localhost
```

`getent` korzysta z mechanizmu rozwiązywania nazw systemu, `nslookup` odpytuje DNS i może nie uwzględniać hosts.

## Port stealing

Przełącznik uczy się powiązań źródłowy MAC → port. Jeśli ta sama wartość MAC pojawia się na innym porcie, urządzenie może zaktualizować tablicę. Port stealing wykorzystuje takie zmiany, aby ruch był kierowany do niewłaściwego portu. Wskaźniki to MAC flapping, nietypowa liczba zmian tablicy CAM i naruszenia port security. Ochrona: port security, 802.1X, segmentacja, monitorowanie przełącznika. MAC flooding (zapełnienie tablicy wieloma adresami) nie jest tym samym co przejęcie pojedynczego wpisu.
