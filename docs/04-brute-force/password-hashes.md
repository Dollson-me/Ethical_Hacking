# Hasła, funkcje skrótu i typy ataków

Hasło uwierzytelnia użytkownika lub umożliwia wyprowadzenie klucza. Funkcja skrótu przekształca dane dowolnej długości w skrót o ustalonej długości. Deterministyczność oznacza identyczny wynik dla tych samych danych i algorytmu, nie gwarantuje unikalności. Kolizja to dwa różne wejścia o identycznym skrócie; odporność na preimage i second preimage to odrębne właściwości. Hashing nie jest szyfrowaniem: nie ma klucza odszyfrowującego. Próby odzyskania hasła polegają na sprawdzaniu kandydatów i porównaniu wyników.

| Algorytm | Właściwości |
|---|---|
| MD5 | 128 bitów, 32 cyfry hex; znane praktyczne kolizje; nie do bezpieczeństwa haseł. |
| SHA-1 | 160 bitów, 40 hex; praktyczna kolizja opublikowana w 2017. |
| SHA-256 | 256 bitów, 64 hex; szybki hash kryptograficzny, sam nie jest odpowiednim KDF haseł. |
| SHA-512 | 512 bitów, 128 hex; należy odróżnić od SHA-512 crypt. |
| NT hash (NTLM) | MD4 z UTF-16LE hasła; brak soli i niskie koszty, szczególnie niebezpieczny wyciek. |
| NetNTLM | Mechanizm challenge-response; nie jest tym samym co zapisany NT hash. |
| PBKDF2 | Password-Based Key Derivation Function 2; koszt kontrolowany liczbą iteracji, używa soli. |

Sól (salt) to losowa, unikalna wartość per hasło, ogranicza ponowne użycie precomputacji. KDF zwiększa koszt zgadywania. Uzupełnienie techniczne: Argon2id, scrypt, bcrypt i PBKDF2 dobrane do środowiska. Szybkość GPU/CPU zależy od algorytmu, sprzętu, sterowników i parametrów. Przy alfabecie o wielkości A i długości n pełna przestrzeń ma A^n możliwości, a średnio trzeba sprawdzić około połowy przy równomiernym losowaniu; nie przenosi się historycznych szacunków czasu na inne urządzenia.

| Metoda | Charakterystyka |
|---|---|
| Guessing | Próba powszechnych lub domyślnych wartości. |
| Dictionary | Sprawdzanie listy kandydatów. |
| Brute-force | Systematyczne sprawdzanie kombinacji znaków. |
| Mutated dictionary | Warianty słów za pomocą reguł i wzorców. |
| Rainbow table | Prekomputacja łańcuchów hash/reduction, kompromis czas–pamięć; ograniczana przez unikalną sól. |
| Online | Próby przez rzeczywisty mechanizm logowania, pozostawiają ślady, działają limity. |
| Offline | Porównanie z własnymi lub autoryzowanymi danymi uwierzytelniania bez odpytywania usługi. |
| Phishing | Manipulacja użytkownikiem w celu ujawnienia danych, nie łamanie matematyczne hasła. |

## Ochrona

Unikalne długie hasła generowane przez menedżer, zmiana fabrycznych danych, blokada lub throttling prób, MFA (najlepiej odporne na phishing), monitorowanie logów, Fail2Ban, ochrona plików skrótów. Fail2Ban analizuje logi, stosuje filtry, progi i czas blokady; nie zastępuje MFA ani poprawnej architektury. W Linux `/etc/shadow` zawiera dane skrótów i parametrów haseł; dostęp jest ograniczony. Nie publikuj skrótów rzeczywistych haseł ani nie wysyłaj ich do serwisów online.

## Obliczenia laboratoryjne

```bash
printf '%s' 'hello' | md5sum
printf '%s' 'hello' | sha1sum
printf '%s' 'hello' | sha256sum
printf '%s' 'hello' | sha512sum
```

`printf '%s'` nie dodaje końcowego znaku nowej linii, podobnie jak `echo -n` w typowych shellach. Dodatkowy znak LF zmienia skrót. MD5 dla `hello` to `5d41402abc4b2a76b9719d911017c592`.
