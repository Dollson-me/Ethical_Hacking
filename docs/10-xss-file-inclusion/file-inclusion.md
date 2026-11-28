# Local File Inclusion, Remote File Inclusion i directory traversal

File inclusion polega na dynamicznym dołączaniu zasobu przez aplikację. LFI (Local File Inclusion) występuje, gdy dane użytkownika pozwalają wybrać lokalny plik poza przewidzianym zbiorem. RFI (Remote File Inclusion) dotyczy dołączania zasobu zdalnego. Directory/path traversal to możliwość wyjścia poza dozwolony katalog poprzez manipulację ścieżką (np. segment rodzica `..`); może istnieć bez include. PHP `include`, `require`, `include_once` i `require_once` wykonują lub wczytują odpowiednie zasoby zgodnie z kontekstem; `require` zwykle zatrzymuje skrypt przy braku pliku, `include` generuje ostrzeżenie. Dostęp zależy od praw procesu serwera, konfiguracji i sposobu walidacji. Skutki obejmują ujawnienie konfiguracji, danych lub kodu, w określonych warunkach wykonanie kodu. PDF generator również może mieć słabość, gdy niezaufane dane są interpretowane jako znaczniki lub ścieżki do plików.

## Ochrona

Nie buduj ścieżek dołączanych plików bezpośrednio z danych użytkownika. Użyj allowlisty identyfikatorów i z góry określonych ścieżek, rozdziel dane od kodu, minimalizuj prawa procesu. `allow_url_include=Off` wyłącza URL wrappers w include; `allow_url_fopen=Off` ogranicza zdalne otwieranie, ale wpływa na legalne funkcje. `open_basedir` jest dodatkowym ograniczeniem, nie pełną izolacją. Do ochrony ścieżek stosuj canonicalization i weryfikację, czy końcowa ścieżka pozostaje w przewidzianym katalogu, z uwzględnieniem symlinków. Samo usuwanie `../` nie jest wystarczające.

```php
<?php
$pages = ['pl' => __DIR__ . '/pl.php', 'en' => __DIR__ . '/en.php'];
$key = $_GET['language'] ?? 'pl';
if (!array_key_exists($key, $pages)) {
    http_response_code(400);
    exit('Invalid language');
}
require $pages[$key];
?>
```

Kontrolowane ćwiczenie: pliki `pl.php` i `en.php` zwracają stałe napisy. Sprawdź dozwolony `language=pl`, następnie nieznany `language=unknown`, który powinien zwrócić 400. Nie udostępniaj rzeczywistych plików systemowych w teście. Dla PDF generowanego po stronie serwera ustaw dozwolone źródła i zakaz odczytu lokalnych zasobów spoza katalogu roboczego. Przechowuj flagi CTF oddzielnie od sekretów produkcyjnych.
