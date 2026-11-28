# Web Application Security — HTTP, OWASP i stack aplikacji

## Client–server

Klient (np. przeglądarka) renderuje interfejs, zbiera dane i wysyła żądania. Serwer odbiera żądania, wykonuje logikę, kontroluje dostęp i komunikuje się z bazą. Nie ufaj danym tylko dlatego, że zostały wygenerowane w kontrolowanym interfejsie; klient może je zmienić. OWASP (Open Worldwide Application Security Project) to organizacja publikująca otwarte materiały, standardy i narzędzia bezpieczeństwa aplikacji. OWASP Top 10 opisuje ważne kategorie ryzyka, nie jest kompletną checklistą. Poniżej historyczne kategorie 2017, nie deklaracja najnowszej wersji:

| A | Kategoria | Znaczenie |
|---|---|---|
| A1 | Injection | Dane zmieniają strukturę polecenia interpretera (SQL, OS, LDAP, NoSQL). |
| A2 | Broken Authentication | Nieprawidłowa implementacja uwierzytelnienia i sesji. |
| A3 | Sensitive Data Exposure | Niewystarczająca ochrona danych podczas przechowywania lub transportu. |
| A4 | XML External Entities (XXE) | Niezabezpieczone przetwarzanie zewnętrznych encji XML. |
| A5 | Broken Access Control | Naruszenie reguł dostępu, np. do obiektów innego użytkownika. |
| A6 | Security Misconfiguration | Niebezpieczne ustawienia, zbędne usługi, ujawnianie błędów. |
| A7 | Cross-Site Scripting (XSS) | Niezaufane dane wykonywane jako kod w przeglądarce. |
| A8 | Insecure Deserialization | Niebezpieczne odtwarzanie obiektów z nieufnych danych. |
| A9 | Using Components with Known Vulnerabilities | Biblioteki/frameworki z lukami. |
| A10 | Insufficient Logging & Monitoring | Niedostateczna telemetria i reakcja na incydenty. |

## Technologie klienta

HTML (HyperText Markup Language) opisuje strukturę dokumentu; HTML4, XHTML i HTML5 to generacje/odmiany. `<!doctype html>` określa tryb dokumentu, `html` korzeń, `head` metadane, `title` tytuł karty, `body` treść, `h1` nagłówek i `p` akapit. CSS (Cascading Style Sheets) opisuje wygląd: kolor, pozycję, font, margines. Można używać stylów inline, w `<style>` lub w osobnym pliku. JavaScript jest językiem skryptowym, stosowanym w przeglądarkach i środowiskach serwerowych (np. Node.js); Java i JavaScript to różne języki. Frameworki/biblioteki: Angular, React, Vue i Backbone.js wspierają organizację kodu, komponenty i interakcje.

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <title>Ethical Hacking Lab</title>
  <style>h1 { color: green; }</style>
</head>
<body>
  <h1>To jest nagłówek</h1>
  <p id="message">Akapit</p>
  <script>document.getElementById('message').textContent = 'Witaj';</script>
</body>
</html>
```

CSS zewnętrzny: `<link rel="stylesheet" href="style.css">`. JavaScript zewnętrzny: `<script src="app.js"></script>`. Nie wykonuj danych z użytkownika jako kodu.

## Technologie serwera

PHP to język często używany do generowania stron i obsługi formularzy. ASP.NET to platforma webowa .NET. SQL i NoSQL to sposoby organizowania i odpytywania danych. CGI jest interfejsem przekazywania żądań do programów zewnętrznych. JSP (JavaServer Pages) generuje dynamiczne strony Java. Apache HTTP Server i Nginx to serwery WWW; IIS to serwer Microsoft; XAMPP to pakiet środowiska deweloperskiego (Apache, MariaDB, PHP, Perl), WAMP łączy Windows, Apache, MySQL/MariaDB i PHP. Rozdzielaj środowiska developerskie i produkcyjne.
