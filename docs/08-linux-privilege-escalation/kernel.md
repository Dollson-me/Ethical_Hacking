# Linux Remote PE, race condition i Dirty COW

Remote privilege escalation w kontekście testów infrastruktury oznacza ocenę możliwości zwiększenia praw na zdalnym systemie po uzyskaniu ograniczonego dostępu lub przez usługę; sam exploit jądra Dirty COW jest lokalny. Race condition występuje, gdy wynik zależy od kolejności/tempa operacji współbieżnych. Dirty COW (CVE-2016-5195) dotyczy mechanizmu copy-on-write Linux i umożliwiał nieuprawniony zapis w określonych mapowaniach pamięci. Zagrożone były liczne wersje jąder od 2.6.22 do okresu wydania poprawek w 2016, lecz nie wolno oceniać podatności tylko po numerze wersji (backporty).

Copy-on-write polega na współdzieleniu danych aż do próby modyfikacji, kiedy tworzy się prywatną kopię. Błąd synchronizacji może naruszyć założenia ochrony pamięci. Warunki skuteczności zależą od jądra, architektury, konfiguracji i dostępu; kompilacja programu PoC i jego uruchomienie mogą zmieniać dane lub destabilizować system. Nie uruchamiaj niezweryfikowanego kodu.

```bash
uname -a
uname -r
cat /etc/os-release
id
```

`uname -a` pokazuje informacje o kernelu, `uname -r` wydanie. `gcc` i `g++` kompilują odpowiednio C i C++, `-Wall` włącza zestaw ostrzeżeń, `-pedantic` diagnostykę zgodności, `-O2` optymalizację (litera O, nie zero), `-pthread` wsparcie wątków, `-o` nazwę wyjściową, `-lutil` linkuje bibliotekę util. Narzędzia transferowe FTP, TFTP, SCP, wget, curl, nc mogą być używane legalnie i nie powinny być traktowane automatycznie jako malware. Ogranicz niepotrzebne programy i egress zgodnie z potrzebami usług. Ochrona Dirty COW to aktualizacja kernelu i restart do naprawionej wersji, zasada najmniejszych uprawnień, monitoring integralności i zdarzeń.
