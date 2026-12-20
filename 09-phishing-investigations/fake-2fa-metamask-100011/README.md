# Phishing: fałszywe żądanie 2FA „MetaMask” (sample-100011)

Analiza prawdziwego maila phishingowego z publicznej bazy próbek [phishing_pot](https://github.com/rf-peixoto/phishing_pot). Plik otwierany tylko w Notatniku w maszynie wirtualnej, linku nie otwierano. Adresy i domeny zapisane w formie „rozbrojonej”.

## Dane

| Pole | Wartość |
|------|---------|
| Próbka | `sample-100011.eml` (phishing_pot) |
| Data wysyłki | Tue, 14 Apr 2026 05:55:42 +0000 (UTC) |
| Temat | Enable 2FA Immediately |
| Nadawca (From) | no-reply[@]wellnessliving[.]com, nazwa wyświetlana „MetaMask-Team” zapisana z użyciem liter cyrylicy |
| Reply-To | fcbarca123[@]mailinator[.]com |
| Return-Path | adres w domenie ses[.]wellnessliving[.]com |
| Serwer wysyłający | `a9-14.smtp-out.amazonses.com`, IP 54[.]240[.]9[.]14 (Amazon SES) |
| Link w treści | hxxps://red1524[.]enabletwofactor[.]shop/about |
| Odbiorca | phishing[@]pot (zanonimizowany w próbce) |

## Podsumowanie

Nadawca podszywa się pod MetaMask i żąda, aby odbiorca kliknął link pod pretekstem włączenia 2FA do konta z kryptowalutami, wywierając presję czasu (termin 15.04.2026, groźba ograniczenia dostępu). Link prowadzi do domeny, która nie należy do MetaMask.

To phishing, pewność wysoka. Najpewniejsze jest podszywanie się pod markę: nazwa nadawcy udaje MetaMask, a mail przyszedł z domeny firmy fitness i ma w nazwie litery z innego alfabetu, czego legalny nadawca nigdy by nie zrobił. Pewność jest wysoka, bo kilka niezależnych sygnałów (też Reply-To i link do obcej domeny) wskazuje to samo.

## Analiza

**Droga maila.** Nagłówki `Received` czyta się od dołu, bo każdy serwer dopisuje swój nagłówek nad poprzednim. Mail wyszedł z serwera Amazon SES (`a9-14.smtp-out.amazonses.com`, 54.240.9.14), usługi wysyłki użytej przez konto WellnessLiving. Przyjął go serwer wejściowy Microsoftu (`protection.outlook.com`), potem dwa wewnętrzne przekazania w Microsofcie, a droga kończy się w skrzynce odbiorcy w Microsoft Outlook (Exchange Online).

**Uwierzytelnienie.** SPF, DKIM i DMARC zakończyły się wynikiem pass. Potwierdza to, że wiadomość naprawdę wysłano z domeny `wellnessliving.com` (przez Amazon SES) i nie zmieniono jej po drodze. Nie potwierdza natomiast, że nadawca jest MetaMask, choć tak się podpisał, ani że treść jest uczciwa. Dlatego sam wynik pass nie wystarcza, aby uznać wiadomość za bezpieczną.

**Domena z linku (enabletwofactor[.]shop).**

Wiemy:
- Domena została zarejestrowana 11.03.2026, czyli 34 dni przed wysłaniem maila (14.04.2026).
- Jest zarejestrowana na rok, do 11.03.2027.
- VirusTotal pokazał 0 detekcji (stan z ostatniej analizy, sprawdzone 20.12.2026).
- Domena jest nadal aktywna: ma rekord A, serwery nazw Cloudflare i certyfikat Let's Encrypt ważny od 21.10.2026 do 19.01.2027. Whois z 14.03.2026 wskazywał natomiast serwery nazw Openprovider, więc dostawca DNS się zmienił.

Nie wiemy:
- Co robi strona po kliknięciu, bo jej nie otwierano.
- Kto za nią stoi, bo dane rejestrującego są ukryte (zamiast nazwy jest ciąg znaków).
- Czy domena nadal służy tej kampanii. Aktywna domena i certyfikat Let's Encrypt, który odnawia się automatycznie, pokazują tylko, że domena jest utrzymywana, a nie że jest złośliwa.

0 detekcji nie oznacza, że domena jest bezpieczna, bo domeny phishingowe często żyją tylko kilka dni, więc silniki mogą ich jeszcze nie znać.

## Werdykt

**Ocena:** Oceniam, że to phishing podszywający się pod MetaMask.

**Pewność:** wysoka. Najmocniejszy sygnał to cyrylica w nazwie nadawcy „MetaMask-Team”: to celowy zabieg, który ma upodobnić nazwę do marki i ominąć filtry, i bardzo trudno wyjaśnić go niewinnie. Wspierają to domena nadawcy (wellnessliving[.]com) niezwiązana z MetaMask oraz Reply-To na jednorazową skrzynkę. Presja czasu sama niczego nie dowodzi, ale w połączeniu z tymi celowymi sygnałami wzmacnia ocenę.

**Dlaczego nie najwyższa:** nie otwierano strony z linku, VirusTotal pokazał 0 detekcji, a nie wiadomo, kto stoi za domeną. Nie znam więc faktycznego działania strony.

**Co mogłoby obniżyć ocenę:** potwierdzenie od MetaMask, że domena enabletwofactor[.]shop należy do nich, oraz dowód, że link prowadzi do bezpiecznej, prawdziwej strony. Nawet to nie wyjaśniłoby Reply-To na mailinator ani cyrylicy w nazwie nadawcy, więc te sygnały zostałyby niewyjaśnione w każdym scenariuszu.

## IOC

| Typ | Wartość | Uwaga |
|-----|---------|-------|
| Subdomena | `red1524[.]enabletwofactor[.]shop` | prawdopodobnie numer kampanii |
| Domena główna | `enabletwofactor[.]shop` | blokować w pierwszej kolejności, bo zmiana numeru subdomeny ominęłaby blokadę samej subdomeny |
| URL | `hxxps://red1524[.]enabletwofactor[.]shop/about` | link z przycisku „Enable 2FA Now!” |
| Reply-To | `fcbarca123[@]mailinator[.]com` | jednorazowa skrzynka, adres odpowiedzi inny niż nadawca |
| Nadawca (From) | `no-reply[@]wellnessliving[.]com` | adres prawdziwej firmy, której platforma została nadużyta. Nie blokować całej domeny, bo odcięłoby to legalne maile. Lepiej zgłosić nadużycie firmie |
| IP wysyłające | `54[.]240[.]9[.]14` | Amazon SES, legalna usługa. Nie blokować, bo odrzucono by też prawidłowe wiadomości |

## MITRE ATT&CK

- **T1566.002 Phishing: Spearphishing Link.** Link w treści maila (przycisk „Enable 2FA Now!”) prowadzi do domeny `enabletwofactor[.]shop`, niezwiązanej z MetaMask i zarejestrowanej 34 dni przed wysyłką, a nie do załącznika, ponieważ wiadomość nie zawiera żadnego pliku do otwarcia, lecz odnośnik, w który odbiorca ma kliknąć.
- **T1656 Impersonation.** Wiadomość podszywa się pod MetaMask poprzez użycie nazwy nadawcy „MetaMask-Team”, zawierającej znaki cyrylicy przypominające litery alfabetu łacińskiego. Dodatkowo nadawca używa domeny `wellnessliving.com`, a link prowadzi do nieoficjalnej domeny `enabletwofactor[.]shop`.

## Zalecenia

**Natychmiast**
- Usunąć wiadomość ze skrzynek wszystkich odbiorców.
- Zablokować domenę `enabletwofactor[.]shop` (wraz z subdomenami) i adres URL w systemach bezpieczeństwa.

**Dochodzenie**
- Ustalić, którzy użytkownicy otrzymali tę wiadomość.
- Sprawdzić w logach DNS i proxy, czy ktoś odwiedził domenę `enabletwofactor[.]shop` lub jej subdomeny.
- Jeśli ktoś kliknął i podał dane: zmienić hasła, zabezpieczyć konto, a przy podaniu frazy odzyskiwania przenieść środki do nowego portfela.

**Zapobieganie**
- Zgłosić nadużycie konta do WellnessLiving.
- Poinformować użytkowników o kampanii i o tym, jak ją rozpoznać.
- Przeprowadzić szkolenie z rozpoznawania fałszywych domen i homoglifów.

## Dowody

**Uwierzytelnienie (SPF, DKIM, DMARC = pass)**

![Authentication-Results](screenshots/01-headers-authentication.png)

**From, Subject, Reply-To** (linia odbiorcy zamalowana)

![From, Subject, Reply-To](screenshots/02-headers-from-replyto.png)

**Return-Path** (linia odbiorcy zamalowana)

![Return-Path](screenshots/03-headers-return-path.png)

**Treść z literami cyrylicy (`=D0=B0`)**

![Homoglify w treści](screenshots/04-body-homoglyphs.png)

**VirusTotal: 0 detekcji, rekordy DNS, certyfikat**

![VirusTotal](screenshots/05-virustotal-domain.png)

**Whois: data utworzenia i wygaśnięcia**

![Whois](screenshots/05b-virustotal-whois.png)
