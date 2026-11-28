# SQL — operatory, funkcje, filtrowanie i metadane

```sql
SELECT username, country FROM attackers WHERE iq >= 100 ORDER BY username ASC;
SELECT country, COUNT(*) AS n FROM attackers GROUP BY country HAVING COUNT(*) >= 1;
SELECT DISTINCT country FROM defenders;
SELECT username FROM attackers WHERE username LIKE 'J%';
SELECT username FROM attackers WHERE id IN (1234, 12345);
SELECT username FROM attackers WHERE iq BETWEEN 90 AND 120;
SELECT username FROM attackers LIMIT 1 OFFSET 0;
SELECT username FROM attackers UNION ALL SELECT username FROM defenders;
```

`ORDER BY` sortuje po kolumnach (ASC rosnąco, DESC malejąco); `GROUP BY` grupuje, `HAVING` filtruje grupy, `WHERE` wiersze przed grupowaniem, `LIMIT` ogranicza liczbę wyników, `OFFSET` przesuwa początek. `DISTINCT` usuwa duplikaty, `UNION` łączy zgodne wyniki i usuwa duplikaty, `UNION ALL` je zachowuje. `LIKE` używa `%` jako dowolnego ciągu i `_` jako jednego znaku. `IN`, `BETWEEN`, `AND`, `OR`, `NOT` budują warunki. `NULL` nie jest pustym stringiem ani zerem; testuj `IS NULL`, nie `= NULL`.

| Funkcja | Wynik |
|---|---|
| `DATABASE()` / `SCHEMA()` | Bieżąca baza. |
| `VERSION()` | Wersja serwera. |
| `USER()` / `CURRENT_USER()` | Tożsamość połączenia / tożsamość uwierzytelniona. |
| `CONNECTION_ID()` | ID połączenia. |
| `COLLATION()` | Kolacja wyrażenia. |
| `CHAR()` | Znaki dla kodów liczbowych (szczegóły zależą od DBMS). |
| `CONCAT()` | Łączenie ciągów. |
| `SUBSTRING()` | Fragment ciągu. |
| `IF()` | W MySQL/MariaDB wybór wartości na podstawie warunku. |
| `UPPER()` / `LOWER()` | Zmiana wielkości liter. |
| `MID()` | Fragment ciągu (alias SUBSTRING w MySQL). |
| `LENGTH()` | Długość w bajtach w MySQL. |
| `CHAR_LENGTH()` | Liczba znaków. |
| `AVG()`, `SUM()`, `MIN()`, `MAX()`, `COUNT()` | Agregacje. |
| `ROUND()` | Zaokrąglenie. |

`information_schema` to metadane, m.in. `SCHEMATA`, `TABLES`, `COLUMNS`, ograniczone uprawnieniami użytkownika. Autoryzowany administrator może sprawdzić strukturę własnej bazy:

```sql
SELECT table_name FROM information_schema.tables WHERE table_schema = 'eh_lab';
SELECT column_name, data_type FROM information_schema.columns
WHERE table_schema = 'eh_lab' AND table_name = 'attackers';
SELECT DATABASE(), VERSION(), CURRENT_USER();
SELECT CONCAT('Hello', ' ', 'World'), SUBSTRING('Python', 1, 3);
```

SQL używa często indeksowania znaków od 1. Składnia różni się między MySQL, PostgreSQL, MSSQL i SQLite; nie przenoś funkcji bez weryfikacji.
