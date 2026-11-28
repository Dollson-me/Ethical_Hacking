# Social Engineering — techniki i przeciwdziałanie

Socjotechnika (SE) wykorzystuje interakcje i błędy człowieka, aby skłonić go do ujawnienia informacji, wykonania czynności albo przyznania dostępu. Może służyć zbieraniu informacji, oszustwu lub uzyskaniu dostępu do systemów. Nie wymaga błędu programistycznego; poprawnie funkcjonujący system może zostać nadużyty przez legalnego użytkownika.

## Mechanizmy i kanały

| Technika | Mechanizm | Weryfikacja obronna |
|---|---|---|
| Phishing | Masowa próba podszywania się i nakłaniania do działania, często z linkiem lub załącznikiem. | Sprawdzaj domenę, nagłówki, kontekst i nadawcę niezależnym kanałem. |
| Spear phishing | Ukierunkowana, spersonalizowana forma phishingu. | Weryfikacja nietypowych żądań, ograniczenie ekspozycji danych. |
| Scareware | Fałszywy alarm lub groźba nakłaniająca do instalacji programu albo płatności. | Nie instaluj oprogramowania z wyskakujących reklam, zgłoś alert. |
| Vishing | Socjotechnika przez połączenia głosowe. | Rozłącz się i oddzwoń na wcześniej znany numer. |
| Baiting | Przynęta, np. nieznany nośnik USB lub rzekomo atrakcyjny plik. | Polityka USB, zakaz podłączania znalezionych nośników. |
| Watering hole | Atak na miejsce/usługę często odwiedzaną przez grupę docelową; historycznie także wykorzystanie poczucia bezpieczeństwa związanego z miejscem. | Aktualizacje, izolacja przeglądarki, filtracja domen. |
| Caller ID spoofing | Fałszowanie prezentowanego identyfikatora rozmówcy. | Numer widoczny na ekranie nie jest uwierzytelnieniem. |
| Phreaking | Badanie/nadużywanie infrastruktury telekomunikacyjnej. | Ochrona dostępu do usług telefonii, analiza logów. |
| Burner number | Tymczasowy numer telefonu; ma również legalne zastosowania prywatności. | Nie zakładaj, że numer świadczy o tożsamości. |

Kanały obejmują pocztę, WWW, rozmowy, SMS oraz fizyczne interakcje. Etapy rozpoznania zjawiska: przygotowanie, nawiązanie kontaktu, próba uzyskania informacji, zakończenie i analiza śladów. Dla zespołu obronnego ważne jest rozpoznanie presji czasu, autorytetu, strachu, pilności i nietypowych poleceń. Szkolenia powinny używać fikcyjnych danych i nie zbierać prawdziwych haseł.

## Analiza wiadomości

Nagłówki e-mail opisują adresy, temat, datę, trasę Received, serwery pośrednie i wyniki uwierzytelnienia. `From` jest informacją deklarowaną; porównuj `Return-Path`, `Reply-To`, `Authentication-Results`, SPF, DKIM i DMARC. W analizie nie wysyłaj wrażliwej poczty do serwisów online. Link skrócony (np. Bitly) może ukryć docelową domenę, a podobne litery i kodowanie URL mogą utrudnić ocenę. Sherlock wyszukuje wystąpienia nazwy użytkownika w publicznych serwisach, nie dowodzi jednak tożsamości osoby; pracuj na własnych kontach testowych.

## Narzędzia omawiane w SE

HTTrack kopiuje zasoby stron do lokalnej analizy; kopia niekoniecznie odtworzy dynamiczny backend. SEToolkit integruje funkcje symulacji SE i ma moduły pocztowe oraz webowe, a HiddenEye historycznie imitował formularze logowania. Ich funkcje mogą być wykorzystywane do kradzieży danych; w dozwolonej symulacji nie należy kopiować prawdziwych formularzy logowania ani rejestrować poświadczeń. Ngrok tworzy tunel do lokalnej usługi, może używać HTTPS, kontroli dostępu i inspekcji żądań; tunel oznacza zmianę ekspozycji sieciowej, nie automatyczną ochronę aplikacji. Sendmail jest nazwą narzędzi związanych z SMTP; konkretna składnia zależy od implementacji i nie należy mieszać narzędzia `sendmail` z `sendEmail`.

## BadUSB, SFX i RTLO

BadUSB to nadużycie funkcji urządzeń USB, np. identyfikowanie się jako HID (klawiatura). Digispark i Arduino to przykłady programowalnych płytek. Zabezpieczenia: kontrola klas urządzeń, blokady USB, allowlisting i monitorowanie wprowadzania danych. SFX (self-extracting archive) to wykonywalne archiwum, które samo rozpakowuje zawartość; WinRAR potrafi tworzyć takie archiwa. Opcje Advanced, Setup, Modes, Text and icon mogą zmieniać sposób działania i prezentację. SFX z ikoną dokumentu pozostaje programem wykonywalnym, nie dokumentem. RTLO (Right-to-Left Override, Unicode U+202E) może zmienić wizualną kolejność znaków i zamaskować rzeczywistą końcówkę. Windows Character Map (`charmap`) umożliwia przegląd znaków Unicode. Weryfikuj prawdziwy typ pliku, podpis, hash i zawartość, nie samą ikonę. Nie uruchamiaj nieznanych archiwów.

```powershell
Get-Item .\sample.zip | Select-Object Name,Extension,Length
Get-FileHash .\sample.zip -Algorithm SHA256
```

Uzupełnienie: wykrywanie znaków sterujących kierunkiem tekstu w nazwie bez jej wykonywania:

```python
import unicodedata
name = 'report.txt'
for ch in name:
    if unicodedata.category(ch) == 'Cf':
        print(repr(ch), unicodedata.name(ch, 'UNKNOWN'))
```
