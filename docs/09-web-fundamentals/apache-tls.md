# Apache2, TLS, certyfikaty i bezpieczna konfiguracja

## Apache

Apache HTTP Server jest modularnym serwerem HTTP. Na Debian/Kali konfiguracja zwykle znajduje się w `/etc/apache2/`, witryny w `sites-available/` i `sites-enabled/`, moduły w `mods-available/` i `mods-enabled/`, porty w `ports.conf`, ogólne ustawienia w `apache2.conf`, ustawienia bezpieczeństwa w `conf-available/security.conf`, domyślny DocumentRoot często `/var/www/html/`. `/usr/share/apache2/default-site` może nie istnieć w danej wersji pakietu. Logi często `/var/log/apache2/access.log` i `error.log`. `a2enmod`, `a2ensite`, `a2enconf` aktywują konfigurację, `apache2ctl configtest` ją sprawdza. `ServerTokens Prod` i `ServerSignature Off` zmniejszają ujawnianie informacji; `Options -Indexes` wyłącza listowanie katalogów. ModSecurity to WAF, a nie zastępstwo bezpiecznego kodu. `.htaccess` pozwala na lokalne nadpisania, jeśli `AllowOverride` na to zezwala.

```bash
sudo apt install apache2
sudo systemctl start apache2
sudo apache2ctl configtest
sudo systemctl status apache2
ls /etc/apache2/conf-available/
```

## TLS i PKI

Szyfrowanie symetryczne używa wspólnego sekretu, asymetryczne pary kluczy; TLS łączy uwierzytelnienie i negocjację kluczy z wydajnym szyfrowaniem symetrycznym. Opis klasycznego handshake RSA, w którym klient szyfruje sekret publicznym kluczem serwera, dotyczy starszych konfiguracji; TLS 1.3 zwykle wykorzystuje efemeryczną wymianę klucza (np. ECDHE), nie statyczny RSA key exchange. Podpis certyfikatu nie szyfruje całej sesji.

PKI (Public Key Infrastructure) obejmuje certyfikaty, CA, klucze, zasady walidacji, unieważnienie i dystrybucję zaufania. Certyfikat X.509 wiąże publiczny klucz z tożsamością; klient sprawdza łańcuch do zaufanego CA, daty ważności, nazwę (SAN), podpis i odpowiednie ograniczenia. Podpis cyfrowy wspiera integralność i autentyczność, poufność daje szyfrowanie. CSR (Certificate Signing Request) zawiera klucz publiczny i dane żądania, nie prywatny klucz. Certyfikat self-signed wymaga niezależnego ustanowienia zaufania.

| Format | Znaczenie |
|---|---|
| PEM `.pem` | Tekst Base64 z nagłówkami BEGIN/END, może przechowywać certyfikat lub klucz. |
| DER `.der` | Binarna reprezentacja ASN.1. |
| PKCS#7 `.p7b` | Kontener certyfikatów/łańcuchów, zwykle bez prywatnego klucza. |
| PKCS#12 `.pfx`, `.p12` | Kontener certyfikatów i kluczy, często zabezpieczony hasłem. |
| `.cer`, `.crt` | Rozszerzenie nie przesądza kodowania. |
| `.key` | Często plik klucza prywatnego; należy chronić uprawnienia. |
| `.csr` | Wniosek o certyfikat. |

OpenSSL to narzędzie i biblioteka kryptograficzna. Dodatkowy przykład wyłącznie na lokalne ćwiczenie:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 7   -keyout lab.key -out lab.crt -subj '/CN=localhost'   -addext 'subjectAltName=DNS:localhost,IP:127.0.0.1'
chmod 600 lab.key
openssl x509 -in lab.crt -noout -subject -issuer -dates
```

`req` obsługuje CSR/certyfikaty, `-x509` tworzy self-signed, `-newkey` generuje klucz, `-nodes` pozostawia klucz bez szyfrowania (do testów, chroń plik), `-days` okres ważności, `-keyout` klucz, `-out` certyfikat, `-subj` dane podmiotu, `-addext` SAN. Nie commituj klucza. Konfiguracja Apache SSL wymaga modułu `ssl` i poprawnych ścieżek certyfikatu oraz klucza; najpierw `configtest`, potem reload. Weryfikuj na kliencie bez ignorowania błędów zaufania.
