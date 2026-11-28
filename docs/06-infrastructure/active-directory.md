# Lateral movement, EternalBlue i BloodHound

Lateral movement to przemieszczanie się między hostami/tożsamościami w ramach środowiska. Współdzielone hasła lokalnych administratorów, nadmierne członkostwo grup, niebezpieczne delegacje i podatne usługi zwiększają możliwy zasięg naruszenia. Credential dumping oznacza pozyskiwanie danych uwierzytelniania z systemu; Pass-the-Hash używa pewnych form hashy zamiast znajomości hasła w protokołach, które na to pozwalają. Mimikatz, Invoke-Mimikatz, PsExec i Invoke-PsExec są związane z tymi klasami ryzyka; PsExec ma również legalne zastosowanie administracyjne.

EternalBlue jest exploitem związanym z implementacją SMBv1 Microsoft (rodzina MS17-010, m.in. CVE-2017-0144), użytym przez WannaCry. Dla obrony ważne są: stan poprawek, wyłączenie SMBv1, ograniczenie TCP/445, wykrywanie ruchu lateralnego. Aktualna konfiguracja jest ważniejsza niż sama nazwa systemu.

BloodHound wizualizuje zależności w Active Directory w postaci grafu: użytkownicy, grupy, komputery, uprawnienia, sesje i relacje. SharpHound to collector, który zbiera dane, historycznie w postaci JSON/ZIP. Neo4j to baza grafowa wykorzystywana przez starsze wersje BloodHound. Historyczne środowisko: `neo4j console`, web UI `http://localhost:7474/`, Bolt `7687`, interfejs `bloodhound`. Stare domyślne poświadczenia powinny być zmieniane. Nowsze wydania mogą stosować inną architekturę.

```mermaid
flowchart LR
 U[Użytkownik] -->|MemberOf| G[Grupa]
 G -->|AdminTo| C[Komputer]
 C -->|HasSession| A[Administrator]
```

Relacja nie zawsze oznacza rzeczywisty dostęp w danej chwili; sprawdź ACL i czas obserwacji. Używaj grafów z danych testowych lub zatwierdzonego zakresu. Remediacja: Windows LAPS, oddzielne konta administracyjne, ograniczenie delegacji, tiering, segmentacja i okresowy przegląd członkostw. Zdarzenia 4624/4625, 4672, 4688 i 7045 mogą wspierać analizę; dostępność i pola zależą od polityki audytu.
