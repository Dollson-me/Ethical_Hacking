# HTTP — wiadomości, metody, wersje, kody i nagłówki

HTTP (Hypertext Transfer Protocol) jest protokołem warstwy aplikacji. Typowe porty HTTP/HTTPS to TCP 80/443, jednak porty mogą być inne, a HTTP/3 działa przez QUIC (UDP). HTTP/0.9, 1.0, 1.1, 2 i 3 to kolejne wersje; przykłady tekstowe poniżej odnoszą się do 1.1. HTTP jest bezstanowy na poziomie żądań, a aplikacje tworzą sesje np. przez cookies.

```http
GET / HTTP/1.1
Host: localhost:8000
Accept: text/html
Connection: close

```

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 5
Connection: close

Hello
```

Request-line: metoda, ścieżka/target, wersja. Status-line: wersja, kod, opcjonalna fraza. Nagłówki mają nazwę i wartość; po nich pusta linia oraz opcjonalne body. Nazwy nagłówków HTTP nie rozróżniają wielkości liter. `Content-Length` to liczba bajtów, nie znaków.

| Metoda | Semantyka |
|---|---|
| GET | Pobranie reprezentacji; parametry w URL mogą trafić do historii i logów. |
| HEAD | Odpowiedź jak GET bez body, do metadanych. |
| POST | Przetworzenie danych przez zasób, często formularze/API; dane nie są automatycznie bezpieczne bez TLS. |
| PUT | Utworzenie/zastąpienie reprezentacji zasobu zgodnie z API. |
| DELETE | Usunięcie powiązania zasobu. |
| TRACE | Diagnostyczne odbicie żądania; zwykle wyłączane jeśli niepotrzebne. |
| OPTIONS | Dostępne opcje komunikacji, także preflight CORS. |
| CONNECT | Ustanowienie tunelu, np. przez proxy. |
| PATCH | Częściowa modyfikacja zasobu (uzupełnienie). |

## Kody odpowiedzi

| Grupa | Przykłady |
|---|---|
| 1xx informacyjne | 100 Continue, 101 Switching Protocols, 102 Processing (historyczne/WebDAV). |
| 2xx sukces | 200 OK, 201 Created, 202 Accepted, 203 Non-Authoritative Information, 204 No Content, 205 Reset Content, 206 Partial Content. |
| 3xx przekierowanie | 300 Multiple Choices, 301 Moved Permanently, 302 Found, 303 See Other, 304 Not Modified, 305 Use Proxy (przestarzały), 307 Temporary Redirect, 308 Permanent Redirect. |
| 4xx błąd klienta | 400 Bad Request, 401 Unauthorized (brak prawidłowej autentykacji), 402 Payment Required, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 406 Not Acceptable, 407 Proxy Authentication Required, 408 Request Timeout, 409 Conflict, 410 Gone, 411 Length Required, 412 Precondition Failed, 413 Content Too Large, 414 URI Too Long, 415 Unsupported Media Type, 416 Range Not Satisfiable. |
| 5xx błąd serwera | 500 Internal Server Error, 501 Not Implemented, 502 Bad Gateway, 503 Service Unavailable, 504 Gateway Timeout, 505 HTTP Version Not Supported, 507 Insufficient Storage. |

## Nagłówki

`Host`, `User-Agent`, `Accept`, `Content-Type`, `Content-Length`, `Authorization`, `Cookie`, `Set-Cookie`, `Location`, `Server`, `Referer`, `Origin`, `Cache-Control` opisują kontekst komunikacji. Nagłówki bezpieczeństwa: `X-XSS-Protection` jest przestarzały i nie powinien być podstawą ochrony, `X-Frame-Options: DENY` lub `SAMEORIGIN` ogranicza osadzanie, CSP `frame-ancestors` jest bardziej elastyczny, `X-Content-Type-Options: nosniff` ogranicza MIME sniffing, `Strict-Transport-Security` wymusza HTTPS, `Content-Security-Policy` kontroluje źródła zasobów. `Access-Control-Allow-Origin` uczestniczy w CORS, nie jest mechanizmem uwierzytelnienia.

```bash
curl -i http://127.0.0.1:8000/
curl -I http://127.0.0.1:8000/
curl -i -X OPTIONS http://127.0.0.1:8000/
```

Porównaj kody, nagłówki i obecność body. OPTIONS nie zawsze zwraca kompletną listę metod. Weryfikacja uprawnień musi następować po stronie serwera dla każdej operacji.
