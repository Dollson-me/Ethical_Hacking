# Bazy danych, SQL, MySQL i MariaDB

Baza danych organizuje dane w celu ich zapisu, odczytu, aktualizacji i zarządzania. DBMS (Database Management System) udostępnia interfejs i mechanizmy przechowywania; RDBMS stosuje model relacyjny, tabele, wiersze, kolumny, klucze i relacje. SQL (Structured Query Language) służy do definiowania i odpytywania relacyjnych baz. NoSQL obejmuje wiele modeli nierelacyjnych, np. dokumentowy, klucz–wartość i wide-column.

| System | Charakterystyka |
|---|---|
| MySQL | Popularny RDBMS. |
| MariaDB | Fork MySQL z własnym rozwojem i różnicami funkcjonalnymi. |
| Oracle Database | Relacyjny DBMS Oracle. |
| PostgreSQL | Open-source obiektowo-relacyjny DBMS. |
| MongoDB | Dokumenty BSON (pokrewne JSON). |
| Redis | Struktury danych często przechowywane w pamięci, z opcjami persistence. |
| Cassandra | Rozproszony model wide-column. |

## Instalacja i konfiguracja testowa (Debian/Kali)

```bash
sudo apt install mariadb-server mariadb-client
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo mariadb
```

W starszym środowisku spotyka się `apt install mysql`, `service mysql start`, `systemctl restart mysql`, `mysql -u root -p`, `mysql_secure_installation` (w MariaDB także `mariadb-secure-installation`). Nazwy pakietów/usług zależą od dystrybucji. `-h` wskazuje host, `-P` port, `-u` użytkownika, `-p` prosi o hasło. Nie umieszczaj hasła w argumentach powłoki. Ogranicz nasłuch do localhost i nie używaj root jako konta aplikacji.

## Typy i polecenia

| Typ | Opis |
|---|---|
| BOOLEAN | W MySQL/MariaDB alias TINYINT(1), wartości logiczne. |
| TINYINT, SMALLINT, MEDIUMINT, INT, BIGINT | Liczby całkowite o różnych zakresach. `INT(15)` historycznie oznacza szerokość wyświetlania, nie 15 cyfr zakresu. |
| FLOAT, DOUBLE | Liczby zmiennoprzecinkowe. |
| DECIMAL | Dokładne wartości dziesiętne, np. kwoty. |
| DATE, TIME, DATETIME, TIMESTAMP, YEAR | Dane czasu i daty. |
| CHAR, VARCHAR, TEXT | Tekst stałej/zmiennej długości i dłuższe ciągi. |
| BLOB | Dane binarne. |
| SET | Zbiór wartości z określonej listy w MySQL/MariaDB. |

| Polecenie | Znaczenie |
|---|---|
| CREATE DATABASE / SHOW DATABASES / USE | Utworzenie, lista i wybór bazy. |
| CREATE TABLE / SHOW TABLES / DESCRIBE | Utworzenie, lista i struktura tabel. |
| ALTER TABLE | Modyfikacja schematu. |
| DROP TABLE / DATABASE | Usunięcie obiektu i danych. |
| TRUNCATE TABLE | Usunięcie wszystkich wierszy (różni się od DELETE). |
| INSERT | Dodanie wierszy. |
| SELECT | Odczyt danych. |
| UPDATE | Aktualizacja wierszy; WHERE ogranicza zakres. |
| DELETE | Usunięcie wierszy; bez WHERE usuwa wszystkie. |
| JOIN | Łączenie tabel według relacji. |
| COUNT | Zliczenie rekordów lub nie-NULL wartości. |
| CREATE USER / GRANT / REVOKE | Zarządzanie tożsamościami i uprawnieniami. |

## Przykład dwóch tabel edukacyjnych

Poniższy dodatkowy wariant schematu (z kluczem głównym) używa historycznych nazw `attackers` i `defenders`, ale kolumna password przechowuje wyłącznie fikcyjne etykiety, nigdy hasła produkcyjne. Użyj pustej bazy laboratoryjnej.

```sql
CREATE DATABASE IF NOT EXISTS eh_lab;
USE eh_lab;
CREATE TABLE attackers(id INT PRIMARY KEY, username VARCHAR(15), password VARCHAR(15), country VARCHAR(15), iq INT);
CREATE TABLE defenders(id INT PRIMARY KEY, username VARCHAR(15), password VARCHAR(15), country VARCHAR(15), iq INT);
INSERT INTO attackers(id, username, password, country, iq) VALUES (1234, 'John', 'password1', 'PL', 100);
INSERT INTO defenders(id, username, password, country, iq) VALUES (12345, 'Johny', 'password1990', 'UK', 120);
SELECT * FROM attackers ORDER BY id DESC;
SELECT * FROM attackers UNION SELECT * FROM defenders;
SHOW TABLES;
DESCRIBE attackers;
SHOW COLUMNS FROM attackers;
```

`SELECT User, Host FROM mysql.user` pozwala uprawnionemu administratorowi inwentaryzować konta. `CREATE USER 'user1'@'localhost' IDENTIFIED BY 'password1'` to historyczny przykład składni z jawnym słabym hasłem; nie stosuj tej wartości poza fikcyjną demonstracją. `INTO OUTFILE` zapisuje dane po stronie serwera bazy z uwzględnieniem FILE i `secure_file_priv`; nie jest tym samym co eksport przez klienta. Ogranicz uprawnienia FILE, aby aplikacja nie mogła tworzyć dowolnych plików. Używaj `WHERE` i transakcji przy modyfikacjach.

## Oryginalny przykład zajęciowy

[Pełne polecenia z zajęć, wraz z oryginalnymi typami INT(15) i INT(3)](../labs/eh-11-l1.md).
