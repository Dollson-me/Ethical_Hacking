# Ethical Hacking, etyka i zespoły

## Hacking i testy penetracyjne

Hacking oznacza zmianę sposobu działania produktu albo systemu poza jego przewidzianą funkcjonalnością. W cyberbezpieczeństwie często dotyczy prób uzyskania dostępu do systemów lokalnych lub zdalnych. Ethical hacking to autoryzowane badanie zabezpieczeń w celu znalezienia i usunięcia słabości przed wykorzystaniem ich przez przeciwnika. Penetration testing (PT, pentest) polega na kontrolowanym sprawdzaniu skuteczności zabezpieczeń, nie tylko na uruchamianiu skanera. Istotne są kreatywność, analiza, weryfikacja hipotez, ćwiczenia i programy bug bounty.

| Typ | Charakterystyka |
|---|---|
| White Hat | Wykorzystuje kompetencje zgodnie z upoważnieniem, dla ochrony systemów. |
| Black Hat | Działa bez uprawnień, dla korzyści finansowych, politycznych, zemsty lub wyrządzenia szkód. |
| Grey Hat | Może mieć dobre intencje, ale podejmuje działania bez właściwej zgody. |
| Red Team | Aktywnie weryfikuje odporność ludzi, procesów i technologii; wykonuje kontrolowane symulacje przeciwnika. |
| Blue Team | Chroni systemy, konfiguruje mechanizmy obronne, wykrywa incydenty i reaguje na nie. |
| Purple Team | Łączy wiedzę obu zespołów; umożliwia iteracyjne ulepszanie detekcji na podstawie testów. |

## Etyka i reguły współpracy

- Pisemne upoważnienie, zakres IP, domen, aplikacji i przedział czasu; zgoda musi pochodzić od właściwego właściciela.
- Zasada minimalizacji szkód, poufność danych i NDA. Nie ujawniać danych osób trzecich ani poświadczeń w raporcie publicznym.
- Uwzględniać jurysdykcję klienta, wewnętrzne reguły i aktualne przepisy; zachować integralność zawodową.
- Uzgodnić zakazane techniki, punkty kontaktowe, warunki przerwania i sposób odtworzenia środowiska.
- Raportować zidentyfikowane luki, przyczyny, wpływ, dowody i środki naprawcze. Bug bounty nie daje zgody poza opublikowanym zakresem.

## Certyfikacje

| Skrót | Rozwinięcie i cel |
|---|---|
| CEH | Certified Ethical Hacker, EC-Council; wiedza o ocenie bezpieczeństwa i technikach testów. |
| OSCP | Offensive Security Certified Professional; praktyczna weryfikacja umiejętności w laboratorium. |
| OSCE | Offensive Security Certified Expert; historyczna nazwa certyfikacji zaawansowanej. |
| CISA | Certified Information Systems Auditor, ISACA; audyt systemów informacyjnych. |
| CISM | Certified Information Security Manager, ISACA; zarządzanie bezpieczeństwem informacji. |

Nazwy i zakresy certyfikacji z czasem się zmieniają; powyżej objaśniono ich role, nie aktualne wymagania egzaminacyjne.

## Threat intelligence i mapy ataków

Mapy Check Point i Fortinet wizualizują zdarzenia obserwowane przez dostawców bezpieczeństwa. Pokazują aktywność w sieci, lecz nie są pełnym pomiarem globalnych ataków; geolokalizacja IP nie dowodzi tożsamości sprawcy. Cisco Talos Intelligence umożliwia ocenę reputacji IP i domen. Wynik reputacyjny jest przesłanką, nie dowodem winy. W ćwiczeniu sprawdza się reputację adresów: `209.141.40.58`, `162.144.45.185`, `104.168.253.225`, `102.130.114.195`. Zapisz datę, kategorię, ewentualne źródło i poziom pewności; wynik historyczny nie jest przewidywalny.
