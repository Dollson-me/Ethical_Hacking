# John the Ripper, Hashcat i narzędzia do oceny haseł

John the Ripper (JtR) obsługuje różne formaty skrótów, tryby słownikowe i hybrydowe; wersja Jumbo oferuje więcej formatów i obsługę niektórych urządzeń GPU. `rar2john`, `zip2john`, `pdf2john` przygotowują format wejściowy dla JtR z własnych zaszyfrowanych archiwów/dokumentów; nie odszyfrowują ich same. RockYou to historyczna lista ujawnionych haseł, często dostępna w Kali jako `/usr/share/wordlists/rockyou.txt.gz`; nie publikuj jej w repo.

Hashcat wykorzystuje CPU/GPU, CUDA/OpenCL (zależnie od platformy) do testowania skrótów. `-m` wybiera typ hash, `-a` tryb ataku, `-d` urządzenie. `hashcat -I` pokazuje backendy, `hashcat --help` opisuje opcje. Typy: 0 MD5, 100 SHA-1, 1000 NTLM. Tryby: 0 straight, 1 combination, 3 mask/brute-force, 6 i 7 hybrydowe. Tryb 2 (toggle-case) jest historyczny i nie należy zakładać jego dostępności. Cap2hashcat przetwarza określone formaty przechwycenia Wi-Fi do formatu Hashcat; używaj wyłącznie własnych danych testowych.

Crunch tworzy kombinacje na podstawie długości i zbioru znaków, CUPP (Common User Passwords Profiler) tworzy warianty na podstawie danych wejściowych, CeWL wydobywa słowa z treści stron. Te narzędzia pokazują ryzyko przewidywalnych haseł. Hydra obsługuje wiele protokołów sieciowych, Medusa równoległe próby uwierzytelnienia, Ncrack testy uwierzytelnienia usług. W ćwiczeniach defensywnych analizuj skutki na syntetycznych logach, nie na cudzych kontach. Online hash lookup (np. GPUHASH.me i hash.co.uk) może dopasować znane wartości, ale ujawnianie rzeczywistych hashy stronie zewnętrznej stwarza ryzyko.

```bash
john --help
hashcat --help
hashcat -I
```

Przykładowy lokalny eksperyment offline z własnym testowym skrótem bez żadnych wycieków danych:

```python
import hashlib
value = hashlib.sha256(b'hello').hexdigest()
for candidate in ('world', 'hello', 'example'):
    if hashlib.sha256(candidate.encode()).hexdigest() == value:
        print('Dopasowano syntetyczne hasło:', candidate)
        break
```

Wynik: `hello`. W środowisku produkcyjnym nie zapisuj hasła w logach. Zamiast tego raportuj liczbę słabych kont i zalecenia.
