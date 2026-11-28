# JavaScript, DOM, zdarzenia i manipulacja danymi

JavaScript umożliwia dynamiczną zmianę dokumentu, reakcję na zdarzenia, przetwarzanie danych, interakcje i komunikację z serwerem. Przeglądarka udostępnia konsolę deweloperską (Console) oraz debugger i Network. `console.log()` zapisuje informację w konsoli, `console.error()` komunikat błędu. Kod może znajdować się w znaczniku `script`, osobnym pliku lub konsoli deweloperskiej. Nie wklejaj nieznanego kodu do konsoli (self-XSS).

## Zmienne i typy

`var` ma zakres funkcji i historyczną semantykę hoisting; `let` i `const` mają zakres bloku. `const` zabrania ponownego przypisania, ale nie zawsze modyfikacji zawartości obiektu. Typy obejmują string, number, boolean, object, undefined, null, symbol i bigint; funkcje są obiektami wywoływalnymi. `typeof` zwraca nazwę typu z wyjątkami historycznymi (np. null). `==` dopuszcza konwersje, `===` porównuje bez konwersji.

```javascript
const first = 'Hello';
let count = 2;
console.log(first + ' World', count);
console.log('2' == 2, '2' === 2); // true false
console.log(typeof count); // number
```

| Metoda / właściwość | Działanie |
|---|---|
| `length` | Liczba jednostek UTF-16 w stringu. |
| `toUpperCase()` / `toLowerCase()` | Zmiana wielkości liter. |
| `concat()` | Łączenie tekstów. |
| `charAt(i)` | Znak na pozycji. |
| `charCodeAt(i)` | Jednostka UTF-16 na pozycji. |
| `replace()` | Zastępuje dopasowaną część tekstu (bez globalnego regexu zwykle pierwszą). |
| `substring()` / `slice()` | Fragment tekstu. |
| `Number()` | Konwersja do liczby. |
| `parseInt()` | Parsuje początkową część jako liczbę całkowitą; można wskazać podstawę. |
| `isNaN()` | Sprawdza NaN po konwersji; `Number.isNaN()` bez konwersji. |

## DOM (Document Object Model)

DOM to model drzewa dokumentu, z węzłami elementów, tekstu i dokumentu. Relacje: parent, child, sibling. `document.getElementById` wybiera element po id, `getElementsByTagName` po tagu, `getElementsByClassName` po klasie, `querySelector` pierwszy pasujący selektor, `querySelectorAll` kolekcję pasujących. `innerHTML` parsuje HTML i może prowadzić do XSS; `textContent` wstawia tekst. `createElement`, `appendChild`, `removeChild`, `replaceChild`, `setAttribute` i `getAttribute` zarządzają strukturą/atrybutami.

| Właściwość | Znaczenie |
|---|---|
| `document.anchors`, `document.applets` | Historyczne kolekcje, applets są przestarzałe. |
| `document.baseURI`, `document.URL`, `document.documentURI` | Adres bazowy i adres dokumentu. |
| `document.body`, `document.head`, `document.documentElement` | Węzły dokumentu. |
| `document.cookie` | Dostępne dla JS cookies bieżącego kontekstu (nie HttpOnly). |
| `document.doctype`, `document.domain` | Typ dokumentu, historyczna właściwość domeny. |
| `document.embeds`, `document.forms`, `document.images`, `document.links`, `document.scripts` | Kolekcje elementów. |
| `document.inputEncoding`, `document.lastModified`, `document.readyState` | Metadane dokumentu. |
| `document.referrer`, `document.title` | Poprzedni adres, tytuł. |
| `document.strictErrorChecking` | Historyczna właściwość DOM. |
| `children`, `childNodes`, `childElementCount` | Potomkowie elementowi, wszystkie węzły potomne, liczba potomków elementowych. |
| `parentNode`, `nextElementSibling`, `previousElementSibling` | Nawigacja po drzewie. |

```html
<button id="btn">Kliknij</button>
<p id="out"></p>
<script>
  const btn = document.getElementById('btn');
  btn.addEventListener('click', () => {
    document.getElementById('out').textContent = 'Wykryto zdarzenie';
  });
</script>
```

Zdarzenia np. click, load, change, keydown uruchamiają kod reagujący na działanie użytkownika lub przeglądarki. Używaj `addEventListener` zamiast inline handlerów, żeby łatwiej zarządzać kodem i polityką CSP.

## jQuery i AJAX

jQuery to biblioteka upraszczająca selektory, zdarzenia, modyfikację DOM i żądania. `$()` wybiera elementy, `.text()` odczytuje lub wstawia tekst, `.html()` interpretuje HTML, `.remove()` usuwa element. AJAX (Asynchronous JavaScript and XML) oznacza komunikację z serwerem bez pełnego przeładowania strony; obecnie często JSON i Fetch API. W jQuery `$.ajax()` przyjmuje m.in. `url`, `type`/`method`, `data` i callbacki. Nigdy nie przesyłaj cookie lub sekretów do nieznanych domen. Zewnętrzny CDN wprowadza zależność zaufania; przypinaj wersje, rozważ SRI i kontroluj CSP.
