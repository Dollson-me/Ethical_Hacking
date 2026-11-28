# Vulnerability assessment i automatyczne skanery

Vulnerability assessment identyfikuje, klasyfikuje i priorytetyzuje słabości; pentest dodatkowo weryfikuje wpływ w uzgodnionym zakresie. Skaner nie zastępuje specjalisty: może pominąć logikę biznesową, błędnie przypisać CVE lub nie wykryć problemu zależnego od sesji. Manual testing pozwala analizować kontekst, automated testing powtarzalnie sprawdza duży zakres. Passive scan analizuje już dostępny ruch, active scan wysyła dodatkowe żądania. Nawet pasywny skan może gromadzić wrażliwe dane.

| Narzędzie | Funkcjonalność |
|---|---|
| Nikto | CLI, konfiguracje WWW, znane niebezpieczne zasoby i wersje; `-h` host, `-help` pomoc, `-update` historyczna aktualizacja. |
| Burp Suite Professional Scanner | Pasywne/aktywne audyty webowe, zależne od edycji i konfiguracji. |
| Acunetix | Automatyczny skaner webowy, crawling, audyt, obsługa logowania i raporty. |
| Netsparker | Historyczna nazwa komercyjnego skanera web, funkcje potwierdzania niektórych luk. |
| OWASP ZAP | Proxy, spider, AJAX spider, passive/active scan, historia, wyszukiwanie, fuzzer, sesje HTTP i alerty. |
| Vega | Historyczny skaner i proxy, m.in. detekcja XSS i SQLi. |

Crawling odkrywa ścieżki i zasoby; auditing analizuje potencjalne luki. Authenticated scanning wymaga zatwierdzonego konta testowego, kontroli sesji, uprawnień i dozwolonych akcji. Trzeba wykluczyć usuwanie rekordów, wysyłkę powiadomień i inne operacje zmieniające stan. Raport powinien pokazywać przyczynę, dowody, wpływ, zakres, priorytet i naprawę; potwierdzaj wyniki ręcznie.

## Weryfikacja własnego środowiska

```bash
nikto -Help
curl -I http://127.0.0.1:8000/
```

W ZAP utwórz nową sesję, ustaw zakres wyłącznie dla własnej aplikacji, otwórz ją w kontrolowanej przeglądarce, przejrzyj Sites, History, Passive Scan i Alerts. Dla aktywnych skanów uzgodnij limit żądań i snapshot danych. Raport bez błędów nie oznacza braku luk.
