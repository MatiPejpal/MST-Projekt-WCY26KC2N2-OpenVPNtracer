# Demonstrator protokołu OpenVPN. Część 3: Technologia wytwórcza i środowisko

**Dokumentacja projektowa**

Autor: Mateusz Szulc, Mateusz Pepla, Rafał Niski
Grupa / przedmiot: WCY22KC2N2 MST
Data: grudzień 2026

---

## 3. Wybór technologii wytwórczej

### 3.1. Cel

Dokument opisuje wybór technologii do wytworzenia demonstratora protokołu OpenVPN oraz potwierdza przygotowanie środowiska wytwórczego poprzez utworzenie pustego projektu.

### 3.2. Rozważane technologie

| Kryterium | Python 3 | Go | C / C++ |
|---|---|---|---|
| Szybkość prototypowania | Bardzo wysoka | Wysoka | Niska |
| Biblioteki kryptograficzne | *cryptography*, moduł *ssl* | *crypto/tls*, *x/crypto* | OpenSSL |
| Współbieżność sieciowa | *asyncio*, *socket* | gorutyny, kanały | ręczna (epoll) |
| Czytelność kodu (cel dydaktyczny) | Bardzo dobra | Dobra | Słabsza |
| Ryzyko błędów pamięci | Brak | Niskie | Wysokie |
| Wydajność | Średnia | Wysoka | Najwyższa |

### 3.3. Wybrana technologia i uzasadnienie

Do wykonania demonstratora wybrano **język Python 3.12**. Priorytetem projektu jest czytelność odwzorowania mechanizmów protokołu (kanał kontrolny, kanał danych, odnawianie kluczy), a nie maksymalna wydajność. Python pozwala szybko przygotować prototyp, a dojrzałe biblioteki kryptograficzne eliminują konieczność samodzielnej implementacji algorytmów, co byłoby błędem z punktu widzenia bezpieczeństwa.

Zestaw narzędzi:

| Obszar | Narzędzie | Zastosowanie |
|---|---|---|
| Język | Python 3.12 | implementacja klienta i serwera demonstratora |
| Kanał kontrolny | moduł *ssl* (*SSLObject* + *MemoryBIO*) | TLS prowadzony wewnątrz własnych pakietów kontrolnych |
| Kanał danych | biblioteka *cryptography* (AES-256-GCM) | szyfrowanie i uwierzytelnianie pakietów danych |
| Transport | *asyncio*, gniazda UDP | wymiana pakietów klient–serwer |
| Interfejs wirtualny | /dev/net/tun (Linux), opcjonalnie | demonstracja tunelowania; domyślnie ruch symulowany |
| Środowisko | Visual Studio Code, *venv* | edycja, uruchamianie, debugowanie |
| Wersjonowanie | Git | historia zmian projektu |
| Testy | pytest | testy jednostkowe (np. replay, odnawianie kluczy) |
| Analiza ruchu | Wireshark | obserwacja pakietów w sieci loopback |

Planowana struktura projektu:

```text
ovpn-demo/
  src/ovpn_demo/
    __init__.py
    packets.py     # typy i serializacja pakietów
    control.py     # kanał kontrolny (TLS, niezawodność)
    data.py        # kanał danych (AES-GCM, replay)
    client.py      # logika klienta
    server.py      # logika serwera
  tests/
  certs/           # certyfikaty testowe
  requirements.txt
  README.md
```

### 3.4. Przygotowanie środowiska i utworzenie pustego projektu

Polecenia użyte do utworzenia pustego projektu:

```bash
mkdir ovpn-demo && cd ovpn-demo
git init
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install cryptography pytest
pip freeze > requirements.txt
mkdir -p src/ovpn_demo tests certs
touch src/ovpn_demo/__init__.py README.md
python --version && git status
```

### 3.5. Zrzut ekranu środowiska wytwórczego

> **[ Miejsce na zrzut ekranu ]**
> Okno Visual Studio Code z otwartym folderem *ovpn-demo*, drzewem plików (src, tests, certs, README.md) oraz terminalem pokazującym wynik poleceń `python --version` i `git status`.

<!-- Po wykonaniu zrzutu zastąp cytat powyżej: ![Rys. 1](screenshot.png) -->

*Rys. 1. Środowisko wytwórcze po utworzeniu pustego projektu demonstratora.*

### 3.6. Kolejne kroki

- implementacja formatu pakietów i kanału kontrolnego,
- uzgodnienie TLS oraz wyprowadzenie kluczy kanału danych,
- implementacja kanału danych z ochroną przed replay,
- testy jednostkowe i scenariusz demonstracyjny z analizą w Wiresharku.
