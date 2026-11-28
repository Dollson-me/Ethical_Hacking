# Windows — uprawnienia, boot, konta i Winlogon

Privilege escalation to uzyskanie dostępu szerszego niż przewidziany dla danego kontekstu. Pionowa (vertical) zwiększa uprawnienia; pozioma (horizontal) uzyskuje dostęp do zasobów innej tożsamości na podobnym poziomie. Privilege de-escalation może oznaczać przejście do kontekstu o niższych prawach; np. żeby użyć zasobów związanych z konkretnym użytkownikiem. Local PE dotyczy lokalnej maszyny, nie wymaga zawsze fizycznego dostępu. Przyczyny: błędy projektu, brak walidacji, błędne ACL, podatne usługi.

## Pierścienie i konta

Kernel mode (supervisor) ma większe prawa sprzętowe niż user mode. Na typowych systemach x86 Windows używa głównie ring 0 i ring 3; uprawnienia kont nie są tym samym co CPU rings. System call przekazuje żądanie z kodu użytkownika do jądra. Administrator ma szerokie uprawnienia, lecz UAC może wymagać podwyższenia tokenu. `NT AUTHORITY\SYSTEM` to lokalna tożsamość usługi o wysokich uprawnieniach. Delegated admin ma uprawnienia przypisane do konkretnych operacji. Domain Admins posiada wysokie prawa w domenie, Enterprise Admins w lesie AD.

## Rozruch

Historyczny BIOS/MBR: firmware inicjuje sprzęt, MBR uruchamia bootloader, loader ładuje kernel, następnie procesy systemowe i Winlogon uczestniczą w logowaniu. UEFI/GPT, Secure Boot i Windows Boot Manager to odrębny, współczesny wariant. Winlogon odpowiada za istotne elementy interaktywnego logowania/wylogowania. Historyczna słabość polega na możliwości podmiany plików funkcji dostępności przez nieautoryzowany zapis na nieszyfrowanym dysku offline. Procesy uruchamiane przed logowaniem mogą mieć szczególne prawa. Nie wystarczy ukryć rozszerzeń plików ani ustawić hasła BIOS. Ochrona: BitLocker, Secure Boot, kontrola kolejności bootowania, TPM, ochrona fizyczna, aktualizacje. Współczesna wirtualizacja może obsługiwać vTPM. BitLocker w wybranych konfiguracjach działa bez fizycznego TPM; klucz odzyskiwania przechowuj oddzielnie i bezpiecznie.

| Program | Funkcja |
|---|---|
| `sethc.exe` | Sticky Keys, standardowo pięć naciśnięć Shift. |
| `magnify.exe` | Lupa, Win + plus. |
| `utilman.exe` | Funkcje ułatwień dostępu, Win + U. |
| `osk.exe` | Klawiatura ekranowa. |
| `DisplaySwitch.exe` | Opcje wyświetlania. |

Standardowa lokalizacja to `C:\Windows\System32`. Podpis cyfrowy potwierdza integralność i powiązanie z podpisującym, jeśli łańcuch zaufania jest prawidłowy; samo istnienie podpisu nie gwarantuje bezpieczeństwa. Hiren's BootCD, Linux Live CD, Windows Rescue CD i nośnik instalacyjny mogą być używane do legalnego odzyskiwania systemu. W środowisku Recovery litery dysków mogą różnić się od działającego Windows.

## Inwentaryzacja kont i integralności

```cmd
whoami
whoami /groups
net user
net localgroup
net localgroup administrators
net user %USERNAME%
```

Nazwa grupy może być lokalizowana (np. Administratorzy). `net.exe` służy do zarządzania kontami, grupami, udziałami i innymi ustawieniami; modyfikacje wymagają odpowiednich uprawnień. `regedit` jest edytorem rejestru. `bcdedit` zarządza BCD, nie należy zmieniać trybu rozruchu bez planu przywrócenia. `bcdedit /enum` odczytuje konfigurację.

```powershell
Get-AuthenticodeSignature "$env:windir\System32\sethc.exe"
Get-FileHash "$env:windir\System32\utilman.exe" -Algorithm SHA256
Get-BitLockerVolume
```

Kontroluj podpis i hash względem zaufanej wersji pliku. Zdarzenia audytowe 4720 (utworzenie konta), 4732 (dodanie do lokalnej grupy zabezpieczeń), 4688 (proces) i zmiany w rejestrze pomagają identyfikować naruszenia.
