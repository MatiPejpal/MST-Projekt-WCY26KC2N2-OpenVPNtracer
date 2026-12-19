# Protokół OpenVPN. Część 1: Wstęp

**Dokumentacja projektowa**

Autor: Mateusz Szulc, Mateusz Pepla, Rafał Niski
Grupa / przedmiot: WCY22KC2N2 MST
Data: grudzień 2026

---

## 1. Wstęp

### 1.1. Ogólny wstęp do dokumentacji projektowej

Niniejszy dokument jest częścią dokumentacji projektowej poświęconej protokołowi OpenVPN. Projekt obejmuje analizę protokołu, określenie wymagań i założeń oraz wykonanie demonstratora, czyli uproszczonej implementacji pokazującej kluczowe mechanizmy jego działania: nawiązanie bezpiecznej sesji, wymianę kluczy oraz szyfrowaną transmisję danych w tunelu.

Dokumentacja składa się z trzech części: (1) wstępu, (2) założeń projektowych oraz (3) opisu wyboru technologii wytwórczej wraz z potwierdzeniem uruchomienia środowiska. Część pierwsza wyjaśnia, dlaczego w ogóle stosuje się protokoły tuneli VPN, oraz przedstawia ogólną charakterystykę OpenVPN.

Cele dokumentacji:

- zebranie i uporządkowanie wiedzy o protokole OpenVPN,
- sformułowanie wymagań, założeń i ograniczeń dla demonstratora,
- stworzenie podstawy do dalszych prac implementacyjnych i testowych.

### 1.2. Potrzeba używania protokołu

Dane przesyłane przez sieci publiczne, w tym Internet, przechodzą przez wiele urządzeń pośredniczących, nad którymi nadawca i odbiorca nie mają kontroli. Bez dodatkowej ochrony ruch może być podsłuchiwany, modyfikowany lub przekierowywany. Protokół tunelowania VPN (*Virtual Private Network*) odpowiada na te zagrożenia, tworząc logiczne, szyfrowane połączenie pomiędzy dwoma punktami sieci.

Typowe powody stosowania VPN:

- **Zdalny dostęp do zasobów firmowych**: pracownik łączy się z siecią organizacji jak z sieci lokalnej.
- **Łączenie oddziałów (site-to-site)**: odległe sieci LAN działają jako jedna sieć logiczna.
- **Ochrona w sieciach niezaufanych**: np. publiczne Wi-Fi, gdzie ruch łatwo przechwycić.
- **Poufność i integralność**: szyfrowanie oraz uwierzytelnianie pakietów chronią przed podsłuchem i fałszowaniem.
- **Uwierzytelnienie stron**: klient i serwer potwierdzają swoją tożsamość (certyfikaty, hasła).
- **Obejście ograniczeń sieciowych**: np. ruch w sieciach z filtrowaniem lub translacją adresów (NAT).

Dlaczego akurat OpenVPN? Jest to dojrzałe rozwiązanie o otwartym kodzie, działające na wielu systemach operacyjnych (Linux, Windows, macOS, systemy mobilne), wykorzystujące sprawdzone mechanizmy kryptograficzne TLS i nieopierające się na kodzie jądra systemu. Dzięki temu jest łatwe do wdrożenia i audytu, a jednocześnie dobrze nadaje się do celów edukacyjnych i do budowy demonstratora.

### 1.3. Ogólny opis protokołu

OpenVPN to otwartoźródłowe oprogramowanie i jednocześnie protokół VPN rozwijane od początku lat 2000 (autor pierwotny: James Yonan), udostępniane na licencji GNU GPL v2. Działa w przestrzeni użytkownika i korzysta z biblioteki OpenSSL (lub kompatybilnej) do operacji kryptograficznych. Nie jest zgodny z IPsec ani z innymi protokołami VPN; jest to własny protokół, oparty na TLS.

Podstawowe cechy:

- **Wirtualne interfejsy**: TUN (warstwa 3, przesyłanie pakietów IP) oraz TAP (warstwa 2, ramki Ethernet).
- **Transport**: domyślnie UDP (port 1194), opcjonalnie TCP; protokół sam dodaje warstwę niezawodności dla kanału kontrolnego.
- **Dwa kanały logiczne**: kanał kontrolny (negocjacja TLS, wymiana kluczy, komunikaty sterujące) oraz kanał danych (szyfrowane pakiety użytkownika).
- **Uwierzytelnianie**: certyfikaty X.509 (PKI), klucze współdzielone, opcjonalnie login i hasło.
- **Szyfrowanie danych**: szyfry symetryczne, w nowszych wersjach zalecany AES-GCM (AEAD) lub ChaCha20-Poly1305.
- **Ochrona kanału kontrolnego**: opcje `tls-auth`, `tls-crypt` lub `tls-crypt-v2` dodatkowo uwierzytelniają lub szyfrują pakiety kontrolne.
- **Odnawianie kluczy**: okresowa renegocjacja TLS zapewnia nowe klucze sesyjne.

Schemat działania (uproszczony):

```text
Klient                                             Serwer
  |  1. Pakiety kontrolne: reset, potwierdzenia   |
  |<--------------------------------------------->|
  |  2. Uzgodnienie TLS (certyfikaty, klucze)     |
  |<--------------------------------------------->|
  |  3. Wyprowadzenie kluczy kanału danych        |
  |  4. Push opcji (adres IP, trasy, DNS)         |
  |<----------------------------------------------|
  |  5. Szyfrowane pakiety danych (kanał danych)  |
  |<=============================================>|
```

Dane z wirtualnego interfejsu są kolejno: pobierane przez proces OpenVPN, szyfrowane i uwierzytelniane kluczami kanału danych, opakowywane w pakiet typu *data* i wysyłane przez UDP/TCP do drugiej strony, gdzie przechodzą proces odwrotny i są wstrzykiwane do wirtualnego interfejsu odbiorcy.

Główne elementy protokołu:

| Element | Opis |
|---|---|
| Kanał kontrolny | Sesja TLS wewnątrz własnej warstwy niezawodności; służy do uwierzytelnienia i uzgodnienia kluczy. |
| Kanał danych | Szyfrowany ruch użytkownika; klucze pochodzą z negocjacji w kanale kontrolnym. |
| Typy pakietów | Rozróżniane polem *opcode* (np. pakiety resetu, kontrolne, potwierdzenia, danych). |
| Identyfikator sesji | Pozwala odróżnić sesje i zapobiega mieszaniu pakietów z różnych połączeń. |
| Numer sekwencyjny | Ochrona przed ponownym odtworzeniem pakietów (*replay protection*). |
| Renegocjacja | Cykliczne odświeżanie kluczy (domyślnie co godzinę). |
