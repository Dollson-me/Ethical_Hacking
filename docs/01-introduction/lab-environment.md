# Środowisko testowe: Kali, Windows i izolacja

Kali Linux to dystrybucja bazująca na Debianie, oferująca narzędzia do rozpoznania, analizy sieci, testów aplikacji, kryminalistyki i raportowania. Część produktów wymaga dodatkowej instalacji lub licencji. Live mode pozwala uruchomić system bez instalacji; bez persistence zmiany po restarcie nie przetrwają.

## Topologia demonstracyjna

```mermaid
flowchart LR
 K[Kali Linux] --- S[Host-only / LAN lab]
 W[Windows 7 - wyłącznie offline] --- S
 M[Metasploitable] --- S
 P[pfSense - opcjonalnie] --- S
```

Użyj VirtualBox albo VMware Workstation/Fusion jako alternatywy. Metasploitable i Windows 7 są środowiskami przestarzałymi lub celowo podatnymi: nie używaj bridged networking, publicznego port forwarding ani kont produkcyjnych. Utwórz snapshot po instalacji, osobny snapshot przed ćwiczeniem. Adresacja przykładowa: Kali `192.168.56.10/24`, host testowy `192.168.56.20/24`. Sprawdź, czy nie ma drogi do produkcyjnej sieci.

```bash
ip -br addr
ip route
ping -c 3 192.168.56.20
```

```powershell
ipconfig /all
Get-NetIPConfiguration
```

`ping` bez odpowiedzi nie przesądza o niedostępności hosta. Windows może blokować ICMP. Do testów włącz wyłącznie potrzebny ruch w zaporze i potem przywróć ustawienia. Narzędzia do pobierania: Kali, VirtualBox, pfSense, obrazy Windows z legalnego źródła. Nie publikuj kluczy ani prywatnych linków do obrazów.
