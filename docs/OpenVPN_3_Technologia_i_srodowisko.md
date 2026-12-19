# Demonstrator protokołu OpenVPN. Część 3: Technologia wytwórcza i środowisko

**Dokumentacja projektowa**

Autor: Mateusz Szulc, Mateusz Pepla, Rafał Niski
Grupa / przedmiot: WCY22KC2N2 MST
Data: grudzień 2026

---

## 3. Wybór technologii wytwórczej

### 3.1. Cel

Dokument opisuje wybór technologii do wytworzenia demonstratora protokołu OpenVPN oraz potwierdza przygotowanie środowiska wytwórczego poprzez utworzenie pustego projektu.

### 3.2. Wybrana technologia i uzasadnienie

Do wykonania demonstratora wybrano **język Python 3.12**. Priorytetem projektu jest czytelność odwzorowania mechanizmów protokołu (kanał kontrolny, kanał danych, odnawianie kluczy), a nie maksymalna wydajność. Python pozwala szybko przygotować prototyp, a dojrzałe biblioteki kryptograficzne eliminują konieczność samodzielnej implementacji algorytmów, co byłoby błędem z punktu widzenia bezpieczeństwa.

Warstwa prezentacji i obsługi demonstratora zostanie zrealizowana w formie **tekstowego interfejsu użytkownika (TUI)** z wykorzystaniem biblioteki **Textual**. Pozwoli to na czytelne przedstawienie w terminalu bieżącego stanu sesji, logów kanału kontrolnego i danych oraz parametrów połączenia (np. odnawiania kluczy), bez konieczności budowania rozbudowanego interfejsu graficznego (GUI) i przy zachowaniu dobrej integracji z *asyncio*.

Zestaw narzędzi:

| Obszar | Narzędzie | Zastosowanie |
|---|---|---|
| Język | Python 3.12 | implementacja klienta i serwera demonstratora |
| Interfejs użytkownika | *Textual* (TUI) | interfejs tekstowy w terminalu (podgląd stanu, logów i sterowanie demonstratorem) |
| Kanał kontrolny | moduł *ssl* (*SSLObject* + *MemoryBIO*) | TLS prowadzony wewnątrz własnych pakietów kontrolnych |
| Kanał danych | biblioteka *cryptography* (AES-256-GCM) | szyfrowanie i uwierzytelnianie pakietów danych |
| Transport | *asyncio*, gniazda UDP | wymiana pakietów klient–serwer |
| Interfejs wirtualny | /dev/net/tun (Linux), opcjonalnie | demonstracja tunelowania; domyślnie ruch symulowany |
| Środowisko | Visual Studio Code, *venv* | edycja, uruchamianie, debugowanie |
| Wersjonowanie | Git | historia zmian projektu |
| Testy | pytest | testy jednostkowe (np. replay, odnawianie kluczy) |
| Analiza ruchu | Wireshark | obserwacja pakietów w sieci loopback |

### 3.3. Zrzut ekranu środowiska wytwórczego
><img width="1022" height="389" alt="image" src="https://github.com/user-attachments/assets/ca099fb5-bc82-48f7-93ab-aafcbd65f679" />



*Rys. 1. Środowisko wytwórcze po utworzeniu pustego projektu demonstratora.*


