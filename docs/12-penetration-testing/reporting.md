# Raport pentestu — metodyka, dowody i priorytety

## Typy testów

Black-box: minimalna wiedza o środowisku; grey-box: częściowy dostęp i informacje; white-box: szeroka wiedza, np. kod, dokumentacja i konfiguracja. Nie oznacza to automatycznie różnych uprawnień do ingerencji — obowiązuje scope i Rules of Engagement.

Raport podsumowuje przebieg, wyniki i konsekwencje. Executive summary jest skierowane do zarządu/decydentów i opisuje ogólny poziom ryzyka, wpływ biznesowy, zakres i priorytety. Detailed/technical report jest przeznaczony dla zespołów technicznych, zawiera powtarzalne, zminimalizowane dowody, konfigurację, przyczyny i naprawę. Aneks zawiera dodatkowe dane, definicje, klasyfikację i odniesienia. Ocena ryzyka obejmuje prawdopodobieństwo, wpływ, ekspozycję oraz istniejące zabezpieczenia; CVSS to jedna z metod klasyfikacji, nie to samo co priorytet biznesowy.

## Metodyka badania WWW

1. Zrozum logikę systemu: istotne parametry, metody GET/POST/PUT, wejścia i odpowiedzi, komunikaty błędów.
2. Zbadaj stronę klienta: języki, komentarze kodu, JavaScript, WebSocket, czy wrażliwe dane są ujawniane klientowi.
3. Zbierz dane techniczne z dozwolonych zasobów. GHDB, WhatWeb, Wappalyzer, BuiltWith, dirb/DirBuster, WPScan, CMS Explorer, Shodan i Nmap pomagają w inwentaryzacji; interpretuj w kontekście zakresu.
4. Zbadaj ustawienia serwera, zależności, DNS, certyfikaty i HTTP security headers (CSP, CORS, Cache-Control, X-Content-Type-Options, X-Frame-Options, HSTS, historyczny X-XSS-Protection).
5. Zweryfikuj uwierzytelnienie: MFA, limity, odzyskiwanie i błędy bez prób na rzeczywistych kontach poza zakresem.
6. Zweryfikuj kontrolę dostępu: strony indeksowane, sesja po wylogowaniu, role, dostęp do obiektów dwóch kont testowych.
7. Sprawdź walidację danych wejściowych i wyjściowych w każdym kontekście.
8. Sprawdź obsługę błędów (typowe poprawne, graniczne i nieprawidłowe wejścia); nie ujawniaj sekretów w raporcie.
9. Sprawdź logikę biznesową, np. czy kroki procesu muszą wystąpić w odpowiedniej kolejności i czy backend egzekwuje warunki.

## Wzór findingu

| Pole | Treść przykładowa |
|---|---|
| ID | EH-WEB-001 |
| Nazwa | Ujawnianie wersji serwera HTTP |
| Zasób | Lokalna aplikacja demonstracyjna |
| Dowód | Nagłówek Server zawiera szczegóły produktu/wersji |
| Wpływ | Ułatwia inwentaryzację technologii; nie potwierdza podatności RCE |
| Ocena | Informacyjna / niska, zależnie od kontekstu |
| Naprawa | Minimalizować banner, aktualizować oprogramowanie |
| Retest | Porównać nagłówki po zmianie, sprawdzić poprawność aplikacji |

Raport powinien wskazywać datę, wersje, testera, zakres, ograniczenia i status retestu. Ochrona danych obejmuje maskowanie tokenów, adresów i danych klientów oraz bezpieczny kanał przekazania.
