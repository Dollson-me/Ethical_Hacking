# Burp Suite, proxy i analiza ruchu WWW

Proxy pośredniczące pozwala analizować żądania i odpowiedzi aplikacji WWW. Używaj proxy wyłącznie dla własnej przeglądarki i aplikacji objętych zakresem. Fiddler, OWASP ZAP i Burp Suite to przykłady; Burp Suite ma wariant Community i Professional (funkcje skanowania zależą od edycji). Historyczny interfejs różni się od nowych wersji.

| Moduł Burp | Funkcja |
|---|---|
| Dashboard | Przegląd zadań, zdarzeń i stanu. |
| Target | Site map, scope i informacje o zasobach. |
| Proxy | Intercept, HTTP history, WebSockets history i ustawienia listenera. |
| Repeater | Ręczne ponawianie/modyfikacja żądań w zakresie testu. |
| Intruder | Automatyzacja testów parametrów, pozycje i payloady; wymaga kontroli liczby żądań. |
| Sequencer | Ocena cech losowości tokenów w kontrolowanym zbiorze. |
| Decoder | Kodowanie/dekodowanie reprezentacji. |
| Comparer | Porównanie danych i różnic. |
| Extender/Extensions | Rozszerzenia; BApp Store, API, ustawienia. |
| Spider | Historyczny moduł mapowania; funkcje przenoszone do innych części. |
| Project/User Options | Połączenia, HTTP, TLS/SSL, sesje, ustawienia projektu. |

## Bezpieczny test lokalny

1. Uruchom na własnym komputerze `python3 -m http.server 8000 --bind 127.0.0.1`.
2. W Burp otwórz Proxy, sprawdź listener na `127.0.0.1:8080`. Serwer aplikacji i proxy nie mogą jednocześnie używać tego samego adresu/portu.
3. Użyj wbudowanej przeglądarki Burp lub dedykowanego profilu Firefox/Chrome z proxy `127.0.0.1:8080`. Dla localhost sprawdź wykluczenia proxy; zintegrowana przeglądarka ułatwia test.
4. W Proxy HTTP history znajdź GET `/`. Jeśli Intercept jest włączony, użyj Forward, aby wysłać własne żądanie. Wyłączenie Intercept nadal umożliwia zbieranie historii.
5. Send to Repeater; zmień metodę GET na HEAD i porównaj status, `Content-Length` oraz body.
6. Dla kontrolowanego HTTPS użyj dedykowanego profilu z zaufanym certyfikatem CA Burp. Historyczne GUI: Proxy > Options > Import/export CA certificate > Export certificate DER, zapis `.crt`, ustawienia przeglądarki > Manage Certificates > Authorities/import. W Chrome może być wymagany magazyn OS. Nie instaluj testowego CA globalnie na urządzeniu produkcyjnym. Po ćwiczeniu usuń zaufanie/proxy.

Certyfikat proxy umożliwia odszyfrowanie własnych testowych sesji w przeglądarce; dlatego ochrona prywatnego klucza CA jest istotna. Nie przechwytuj cudzych danych logowania.
