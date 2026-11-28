# SQL Injection — typy, konsekwencje i prepared statements

SQL injection to błąd, w którym dane niezaufane zmieniają strukturę zapytania SQL. Aplikacja może niepoprawnie wstawiać dane formularza do tekstu zapytania, zamiast przesyłać je jako parametry. Skutki zależą od konta bazy, DBMS, zapytania i obsługi błędów; mogą obejmować odczyt, modyfikację danych lub ominięcie logiki autoryzacji.

| Typ | Mechanizm |
|---|---|
| Error-based | Błędy DBMS ujawniają szczegóły zapytań lub danych. |
| UNION-based | Połączenie wyników zgodnej liczby i typów kolumn. |
| Boolean-based blind | Różnica w zachowaniu odpowiedzi dla warunku prawda/fałsz. |
| Time-based blind | Różnica czasu odpowiedzi zależna od warunku. |
| Second-order | Niezaufana wartość zapisana wcześniej jest później użyta w niebezpiecznym zapytaniu (uzupełnienie). |

Blind SQLi nie musi generować błędu. Nie zakładaj podatności na podstawie pojedynczego wolnego żądania: sieć, obciążenie i cache wpływają na czas. `ORDER BY` oraz zgodność typów przy UNION są ważne w SQL; bez odpowiedniej autoryzacji nie służą do wydobywania cudzych danych. SQLMap to narzędzie automatyzujące weryfikację SQLi; parametry `-u`, `-r`, `--data`, `--batch`, `--dbs`, `--tables`, `--dump`, `--threads` opisują URL, zapisane żądanie, dane POST, tryb bez pytań, metadane, odczyt danych i współbieżność. Automatyzacja niesie ryzyko nieplanowanego odczytu i obciążenia, dlatego preferuj testy lokalne i minimalny dowód.

## Prepared statements

Zapytanie parametryzowane rozdziela składnię SQL od wartości. Waliduj typy i długości; dla dynamicznego identyfikatora tabeli/kolumny użyj allowlisty (parametr wiąże wartości, nie dowolne fragmenty składni). Nie blokuj wszystkich apostrofów: legalne dane, np. nazwiska, mogą je zawierać. Konto aplikacji powinno mieć minimalne prawa, błędy szczegółowe trafiać do chronionego logu, a nie do odpowiedzi HTTP.

```python
import sqlite3
with sqlite3.connect(':memory:') as db:
    db.execute('CREATE TABLE users(name TEXT)')
    db.execute('INSERT INTO users VALUES (?)', ("O'Connor",))
    for name in ("O'Connor", 'Unknown', "' or 1=1 #"):
        result = db.execute('SELECT name FROM users WHERE name = ?', (name,)).fetchall()
        print(name, result)
```

Oczekiwane: pierwszy input zwróci jeden wiersz, pozostałe nie zwrócą wierszy. Historyczny przykład tekstu `' or 1=1 #` jest traktowany jako zwykła wartość, nie jako instrukcja. W PHP PDO analogicznie: `prepare` i `execute`, w Java JDBC `PreparedStatement`, w Python DB-API placeholder zależny od drivera. To demonstracja skuteczności zabezpieczenia, nie bypassu logowania.
