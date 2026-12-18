# Windows: seria nieudanych logowań (4625 → 4624)

> Zdarzenie wygenerowane celowo w środowisku testowym, próby wpisywane ręcznie.

## Dane

| Pole | Wartość |
|---|---|
| Data | 18.12.2026 (czas lokalny VM) |
| Pierwsza próba (4625) | 21:47:56 |
| Ostatnia próba (4625) | 21:48:03 |
| Udane logowanie (4624) | 21:50:13 |
| System | Windows 11 Enterprise Evaluation (VM, VirtualBox) |
| Host | SOC-Win11 |
| Konto | `analist` |
| Nieudane próby | 6 |
| Logon Type | 2 (interaktywne, lokalne) |
| Status / Sub Status | `0xC000006D` / `0xC000006A` |

## Podsumowanie

18.12.2026 o 21:47:56 zarejestrowano serię 6 nieudanych logowań (4625) na istniejące konto `analist`. Po niecałych 2,5 minutach od pierwszej próby nastąpiło udane logowanie lokalne (4624).

## Oś czasu

| Czas | Event ID | Opis |
|---|---|---|
| 21:47:56 – 21:48:03 | 4625 x6 | seria błędnych haseł (7 s, ok. 1 próba/s) |
| 21:48:03 – 21:50:13 | brak | pauza ok. 2 min 10 s |
| 21:50:13 | 4624 | udane logowanie, Logon Type 2 |

## Analiza

- **Sub Status `0xC000006A`**: konto istnieje, hasło jest złe. Gdyby było `0xC0000064`, oznaczałoby to nieistniejące konto.
- **Tempo**: ok. 1 próba na sekundę jest osiągalne ręcznie, więc nie odróżnia człowieka od narzędzia. Przy automacie spodziewałbym się dziesiątek prób na sekundę.
- **Failure Reason** (`Unknown user name or bad password`) jest ogólny i nie odróżnia złego hasła od złej nazwy konta, dlatego rozstrzyga Sub Status. **LogonProcessName `User32`** jest typowe dla logowania przez ekran Windowsa, czyli potwierdza dostęp lokalny.
- **Weryfikacja osi czasu (PowerShell, `Get-WinEvent`)**: zdarzenia 4624 na koncie `SYSTEM` z Logon Type 5 (usługi) to szum tła. Jedyne udane logowanie konta `analist` w tym oknie to 21:50:13 (Logon Type 2, User32), co potwierdza pauzę 2 min 10 s po ostatnim 4625.
- **Brak zdarzeń 4800/4801** (blokada i odblokowanie ekranu) w badanym oknie: prawdopodobnie audyt tych zdarzeń nie jest włączony, więc z logów nie da się odtworzyć, czy ekran był blokowany.
- **Pauza 2 min 10 s** może oznaczać: przerwę, żeby uniknąć blokady konta, zmianę listy haseł lub narzędzia, albo zwykłego użytkownika, który poszukał hasła.
- **Logon Type 2**: dostęp lokalny, więc nie ma zdalnego źródła ani adresu IP. "Źródłem" jest fizyczny dostęp do maszyny.

## Werdykt

Podejrzenie zgadywania hasła (niepotwierdzone), pewność: średnia.

**Dlaczego nie wysoka:** 6 prób to mało jak na brute force, tempo jest osiągalne ręcznie, a z logów nie wynika, kto fizycznie był przy maszynie, więc nie można wykluczyć pomyłki użytkownika.

**Dlaczego nie niska:** seria dotyczy istniejącego konta (`0xC000006A`), a po pauzie nastąpiło udane logowanie na to samo konto. Taki wzorzec jest typowy dla zgadywania hasła.

**Czego brakuje:** kto fizycznie był przy maszynie i co konto robiło po 4624.

**Co zmieniłoby ocenę:** potwierdzenie właściciela obniża ocenę do pomyłki użytkownika, zaprzeczenie podnosi ją do nieautoryzowanego dostępu.

## Zalecenia

**Natychmiast**
- odciąć maszynę od sieci (bez wyłączania, żeby nie stracić dowodów z pamięci),
- zablokować konto i zresetować hasło,
- powiadomić właściciela konta.

**Dochodzenie**
- zapytać właściciela, czy to on się logował,
- sprawdzić, co konto robiło po 4624 (nowe procesy, zmiany uprawnień),
- sprawdzić, czy próby były też na innych kontach,
- sprawdzić monitoring: kto fizycznie był przy maszynie.

**Zapobieganie**
- Account Lockout Policy: próg 5–10 błędów, blokada 15–30 min, reset licznika po określonym czasie (3 próby to za mało, bo użytkownicy będą blokować sami siebie),
- MFA.

## Dowody

![Nieudane logowania 4625](screenshots/01-failed-logons-4625.png)
![4625: konto, Failure Reason, Status, Sub Status](screenshots/02-event-4625-general.png)
![4625: pola szczegółowe (Logon Type, LogonProcessName)](screenshots/03-event-4625-fields.png)
![4624: Logon Type 2 i godzina](screenshots/04-event-4624-logon-type.png)
![Oś czasu z PowerShella](screenshots/05-timeline-powershell.png)

## Pomysł na następny projekt

Włączyć Account Lockout Policy w labie i sprawdzić, jak wygląda zablokowane konto w logach (Event ID 4740).
