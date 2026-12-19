# Protokół OpenVPN. Część 2: Założenia projektowe

**Dokumentacja projektowa**

Autor: Mateusz Szulc, Mateusz Pepla, Rafał Niski
Grupa / przedmiot: WCY22KC2N2 MST
Data: grudzień 2026

---

## 2. Założenia projektowe

Rozdział określa, czego oczekuje się od protokołu OpenVPN oraz od demonstratora wykonywanego w ramach projektu, jakie przyjęto założenia i jakie ograniczenia występują.

### 2.1. Wymagania w stosunku do protokołu

**Wymagania funkcjonalne**

| ID | Wymaganie |
|---|---|
| WF-1 | Protokół umożliwia utworzenie szyfrowanego tunelu pomiędzy klientem a serwerem. |
| WF-2 | Strony wzajemnie uwierzytelniają się (certyfikaty X.509 lub klucze współdzielone). |
| WF-3 | Protokół realizuje wymianę i okresowe odnawianie kluczy sesyjnych. |
| WF-4 | Dane użytkownika przesyłane są kanałem danych, szyfrowane i uwierzytelniane. |
| WF-5 | Obsługa transportu UDP oraz TCP. |
| WF-6 | Serwer obsługuje wielu klientów jednocześnie i może przekazywać im konfigurację (adres IP, trasy, DNS). |
| WF-7 | Wykrywanie utraty połączenia i możliwość jego ponownego nawiązania. |

**Wymagania niefunkcjonalne**

| ID | Wymaganie |
|---|---|
| WN-1 | **Bezpieczeństwo**: poufność, integralność, ochrona przed powtórzeniem pakietów (replay), ochrona przed podsłuchem i modyfikacją. |
| WN-2 | **Wydajność**: niewielki narzut nagłówków i akceptowalne opóźnienie; praca w przestrzeni użytkownika. |
| WN-3 | **Przenośność**: działanie na wielu systemach operacyjnych. |
| WN-4 | **Niezawodność**: kontrola poprawności i kolejności pakietów kanału kontrolnego. |
| WN-5 | **Elastyczność konfiguracji**: wybór szyfrów, portów, trybu TUN/TAP, parametrów odnawiania kluczy. |
| WN-6 | **Otwartość**: dostępny kod źródłowy umożliwiający audyt. |

**Wymagania dla demonstratora**

- nawiązanie sesji klient–serwer z uwierzytelnieniem TLS,
- wyprowadzenie kluczy kanału danych i wymiana szyfrowanych wiadomości,
- wizualizacja lub logowanie kolejnych etapów protokołu (typy pakietów, numery sekwencyjne),
- prezentacja działania mechanizmu ochrony przed powtórzeniem pakietów,
- możliwość uruchomienia na jednym komputerze (dwa procesy lub dwie przestrzenie nazw sieciowych).

### 2.2. Założenia w stosunku do protokołu

- Analizowana jest funkcjonalność protokołu OpenVPN w wersji 2.x w trybie klient–serwer z kluczami z PKI (certyfikaty).
- Zakłada się istnienie zaufanego urzędu certyfikacji, który wystawił certyfikaty obu stronom.
- Sieć transportowa (Internet) jest niezaufana: atakujący może podsłuchiwać, modyfikować, gubić i powtarzać pakiety.
- Punkty końcowe (klient i serwer) uznaje się za zaufane i niekompromitowane.
- Stosowane są współczesne algorytmy: AES-256-GCM lub ChaCha20-Poly1305 w kanale danych, TLS 1.2 lub nowszy w kanale kontrolnym.
- Demonstrator odwzorowuje *architekturę i logikę* protokołu, bez zachowania pełnej zgodności bajtowej z implementacją referencyjną.
- Do demonstracji tunelu wykorzystywane są wirtualne interfejsy lub symulacja ruchu w aplikacji.

### 2.3. Ograniczenia protokołu

Ograniczenia samego OpenVPN, które należy mieć na uwadze:

- **Praca w przestrzeni użytkownika**: dodatkowe kopiowanie danych między jądrem a procesem obniża przepustowość względem rozwiązań działających w jądrze (np. IPsec, WireGuard). Nowsze wersje oferują moduł DCO, który ten problem łagodzi.
- **Narzut protokołu**: nagłówki OpenVPN, szyfrowanie i enkapsulacja zmniejszają efektywne MTU oraz przepustowość.
- **Złożoność**: bogaty zestaw opcji i duża baza kodu utrudniają konfigurację i audyt w porównaniu z prostszymi protokołami.
- **Niezgodność z innymi VPN**: brak interoperacyjności z IPsec, WireGuard i innymi.
- **TCP over TCP**: tunelowanie ruchu TCP przez transport TCP może powodować spadek wydajności i opóźnienia, dlatego zalecany jest UDP.
- **Zarządzanie PKI**: wymaga wystawiania, odnawiania i unieważniania certyfikatów.
- **Kompresja**: kompresja danych w tunelu jest niezalecana ze względów bezpieczeństwa (znane ataki wykorzystujące kompresję).
- **Wykrywalność**: ruch OpenVPN może być rozpoznawany i blokowany przez systemy inspekcji ruchu.

Ograniczenia dotyczące demonstratora:

- uproszczony zestaw funkcji (jeden klient, jeden serwer, jedna konfiguracja szyfrów),
- brak pełnej zgodności z OpenVPN, a więc brak współpracy z klientami i serwerami produkcyjnymi,
- brak mechanizmów zarządzania PKI (certyfikaty generowane jednorazowo na potrzeby testów),
- przeznaczenie wyłącznie dydaktyczne, bez gwarancji bezpieczeństwa w zastosowaniach produkcyjnych.
