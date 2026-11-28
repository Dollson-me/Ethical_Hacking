# Cross-Site Scripting, session hijacking i zabezpieczenia

XSS występuje, gdy niezaufane dane zostają zinterpretowane jako aktywny kod w kontekście strony. Skutki obejmują modyfikację interfejsu, działania z uprawnieniami sesji, odczyt danych dostępnych JS oraz przekierowania. Nie każdy znacznik HTML oznacza XSS: ważny jest kontekst wykonania i wpływ.

| Typ | Mechanizm |
|---|---|
| Reflected XSS | Dane z bieżącego żądania pojawiają się w odpowiedzi i są interpretowane jako kod. |
| Stored XSS | Dane zapisane w aplikacji (np. komentarz) są później renderowane dla innych użytkowników. |
| DOM-based XSS | Źródło i niebezpieczny sink występują po stronie klienta; odpowiedź serwera nie musi zawierać payloadu. |
| Blind XSS | Wariant, gdy wykonanie następuje w innym widoku lub później i tester nie obserwuje go bezpośrednio. |
| Self-XSS | Użytkownik sam wykonuje kod, np. w konsoli; ocena zależy od możliwości oddziaływania na inne osoby. |

GET przenosi parametry często w URL, POST w body; typ żądania nie rozstrzyga, czy luka jest XSS. Analiza wymaga zidentyfikowania źródła danych (query, formularz, fragment URL, wiadomość) i miejsca użycia (HTML, atrybut, JavaScript, URL). Przeglądaj DOM i Network, porównuj tekst wejścia i wyjścia. bWAPP to celowo podatna aplikacja edukacyjna. XSS Hunter historycznie służy do obserwacji blind XSS; nie należy wysyłać danych użytkowników do zewnętrznych usług. Testowanie na lokalnej aplikacji powinno używać niegroźnego tekstu i potwierdzać kontekst bez kradzieży sesji.

## Session hijacking i cookies

HTTP nie pamięta sam z siebie użytkownika. Aplikacja używa tokenu sesji, często w cookie; przejęcie tokenu może umożliwić podszycie się pod sesję. Token powinien mieć dużą entropię, ograniczony czas życia, rotację po logowaniu i unieważnienie po wylogowaniu. `document.cookie` nie odczytuje cookies HttpOnly, ale XSS może nadal działać w kontekście użytkownika. Session hijacking różni się od session fixation (narzucenie identyfikatora).

| Atrybut cookie | Znaczenie |
|---|---|
| `Secure` | Wysyłanie przez bezpieczne połączenie. |
| `HttpOnly` | Ogranicza dostęp JS do wartości. |
| `SameSite` | Ogranicza przesyłanie w kontekście cross-site (Strict/Lax/None). |
| `Domain` | Zakres hosta; brak Domain tworzy host-only. |
| `Path` | Zakres ścieżki, nie pełna granica bezpieczeństwa. |
| `Expires` / `Max-Age` | Czas wygaśnięcia. |

```http
Set-Cookie: session=synthetic-token; Path=/; Secure; HttpOnly; SameSite=Lax
```

## Mitigacje XSS

Walidacja danych wejściowych, kontekstowe output encoding i unikanie niebezpiecznych sinków; HTML escaping nie wystarcza w JavaScript lub URL. Sanitizacja jest potrzebna, gdy dozwolony jest ograniczony HTML. Regex (regular expressions) służą do dopasowywania wzorców, nie są uniwersalnym filtrem HTML. PHP `htmlspecialchars` koduje znaki specjalne HTML; `htmlentities` obejmuje więcej encji. `strip_tags` nie jest samodzielną gwarancją bezpieczeństwa.

```php
<?php
$name = $_GET['name'] ?? '';
echo htmlspecialchars($name, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
?>
```

SOP (Same-Origin Policy) ogranicza dostęp między originami (scheme, host, port). CORS (Cross-Origin Resource Sharing) umożliwia serwerowi określenie dopuszczonych originów do odczytu przez przeglądarkę. Nie zastępuje kontroli dostępu. CSP (Content Security Policy) ogranicza m.in. źródła skryptów, style, zasoby i osadzanie. Wdrożenie z `Report-Only` pomaga ocenić skutki; nie zastępuje poprawnego kodowania. CSRF dotyczy wymuszenia żądania z sesją użytkownika, a XSS wykonania kodu w kontekście strony.

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'
X-Content-Type-Options: nosniff
```

Używaj własnych skryptów zewnętrznych lub nonce/hash dla uzasadnionych wyjątków; `unsafe-inline` osłabia ochronę.
