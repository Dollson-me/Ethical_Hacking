# SSL stripping, HTTPS, HSTS i analiza TLS

HTTP przesyła dane bez szyfrowania. HTTPS to HTTP wewnątrz TLS; SSL jest historycznym poprzednikiem TLS. SSL stripping oznacza próbę utrzymania nieszyfrowanej komunikacji po stronie klienta przy szyfrowanym połączeniu po drugiej stronie pośrednika. Nie jest złamaniem szyfru TLS. Warunek to możliwość wpływu na początkowe żądanie HTTP/redirect i brak wymuszonej ochrony klienta. Narzędzie SSLStrip historycznie demonstruje tę klasę ryzyka; iptables NAT PREROUTING, REDIRECT i port 8080 opisują mechanizm przekierowania ruchu, lecz nie są potrzebne do bezpiecznej analizy.

HSTS (HTTP Strict Transport Security) to nagłówek wymuszający HTTPS dla hosta przez określony `max-age`; `includeSubDomains` rozszerza zakres, preload może chronić również pierwszą wizytę w obsługującej go przeglądarce. Przeglądarka musi wcześniej otrzymać poprawny nagłówek przez zaufane HTTPS albo mieć preload. HSTS nie zastępuje poprawnych certyfikatów. testssl.sh ocenia konfigurację protokołów, szyfrów i certyfikatów, a Wireshark porównuje metadane HTTP/TLS.

```bash
curl -I http://127.0.0.1:8000/
openssl version
```

Filtry: `http`, `tls`, `tcp.port == 443`. Porównaj jawność metody i ścieżki HTTP z widocznymi na zewnątrz metadanymi TLS. Nie przechwytuj cudzych danych; testuj wyłącznie własne sesje i syntetyczne wartości.
