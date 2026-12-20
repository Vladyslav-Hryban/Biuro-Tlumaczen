# Biuro Tłumaczeń: system zarządzania zleceniami

Projekt zaliczeniowy z przedmiotu Programowanie aplikacji biznesowych (Spring Boot 4, Java 21).

**Autorzy:**
- Marharyta Martsulevich, nr albumu:
- Vladyslav Hryban, nr albumu:

---

## 1. Opis systemu

Biuro tłumaczeń przyjmuje zlecenia od klientów i przydziela je tłumaczom. System rozwiązuje trzy problemy:

- pilnuje, żeby tłumacz dostawał tylko zlecenia w języku, który zna, i w granicach swojego tygodniowego limitu stron,
- pilnuje kolejności statusów zlecenia, dzięki czemu zlecenie nie może zostać rozliczone przed wykonaniem,
- wylicza cenę zlecenia z liczby stron, stawki tłumacza i mnożnika za pilność.

**Kto korzysta z systemu:**
- **Menedżer biura** rejestruje zlecenia, przydziela je tłumaczom i rozlicza wykonaną pracę.
- **Tłumacz** realizuje przydzielone mu zlecenia (dane tłumacza są w systemie, a jego wgląd w zlecenia będzie rozszerzeniem).
- **Klient** składa zlecenia. W tej wersji nie ma dla niego osobnego konta, a zlecenie wprowadza menedżer.

## 2. Model danych

```mermaid
erDiagram
    MENEDZER ||--o{ ZLECENIE : obsluguje
    KLIENT ||--o{ ZLECENIE : zamawia
    TLUMACZ |o--o{ ZLECENIE : realizuje

    MENEDZER {
        long id PK
        string login UK
        string imie
        string nazwisko
    }
    KLIENT {
        long id PK
        string nazwa
        string email UK
        string nip UK
    }
    TLUMACZ {
        long id PK
        string imie
        string nazwisko
        string jezyk_zrodlowy
        string jezyk_docelowy
        decimal stawka_za_strone
        int limit_stron_tygodniowo
    }
    ZLECENIE {
        long id PK
        long klient_id FK
        long menedzer_id FK
        long tlumacz_id FK "może być NULL"
        string tytul
        int liczba_stron
        date termin
        string status
        decimal cena
        int version "@Version"
    }
```

**Relacje:**
- Klient składa wiele zleceń (1:N).
- Menedżer obsługuje wiele zleceń (1:N).
- Tłumacz realizuje wiele zleceń, a zlecenie może być nieprzydzielone (0..1:N).

**Statusy zlecenia:** NOWE → PRZYDZIELONE → ZREALIZOWANE → ROZLICZONE. Żadne inne przejścia nie są dozwolone.

## 3. Uruchomienie i testy

Wymagania: JDK 21. Maven nie musi być zainstalowany, bo projekt używa wrappera `mvnw`.

```bash
# 1. Sklonowanie repozytorium
git clone https://github.com/Vladyslav-Hryban/biuro-tlumaczen.git
cd biuro-tlumaczen

# 2. Uruchomienie aplikacji (dane startowe ładują się z data.sql)
./mvnw spring-boot:run

# 3. Testy
./mvnw test
```

Na Windows zamiast `./mvnw` użyj `mvnw.cmd`.

## 4. Adresy i dane logowania

Po uruchomieniu aplikacja działa pod adresami:

- strona główna: http://localhost:8080/
- Swagger UI: http://localhost:8080/swagger-ui.html
- konsola H2: http://localhost:8080/h2-console (JDBC URL: `jdbc:h2:mem:biuro`, użytkownik `sa`, bez hasła)

Dane logowania do aplikacji: _do uzupełnienia, jeśli dodamy role w Spring Security._

## 5. Operacje biznesowe i reguły

### Operacja 1: przydział zlecenia tłumaczowi

`POST /api/zlecenia/{id}/przydzial` z body `{ "tlumaczId": 1 }`

Reguły sprawdzane w tej kolejności:
1. zlecenie ma status NOWE,
2. tłumacz zna parę językową zlecenia (`jezyk_zrodlowy`, `jezyk_docelowy`),
3. suma stron zleceń tłumacza z tygodnia terminu razem z tym zleceniem nie przekracza `limit_stron_tygodniowo`.

Jeśli wszystkie reguły są spełnione, zlecenie dostaje status PRZYDZIELONE i tłumacza w jednej transakcji. Jeśli nie, zwracany jest błąd 409 w formacie ProblemDetail, np.:

```json
{
  "type": "about:blank",
  "title": "Przekroczony limit stron",
  "status": 409,
  "detail": "Tłumacz Jan Kowalski ma już 120 stron w tym tygodniu, limit to 150."
}
```

### Operacja 2: rozliczenie zlecenia

`POST /api/zlecenia/{id}/rozliczenie`

Reguły:
1. zlecenie ma status ZREALIZOWANE (inaczej 409),
2. cena = `liczba_stron` × `stawka_za_strone` × mnożnik za pilność (przy terminie poniżej 48 godzin mnożnik wynosi 1,5),
3. status zmienia się na ROZLICZONE w tej samej transakcji,
4. ponowne rozliczenie jest zablokowane (409).

### Walidacja i błędy

- Pola wejściowe sprawdzają adnotacje Bean Validation (np. `@NotBlank`, `@Positive`, `@Future` dla terminu). Błąd danych wejściowych zwraca 400.
- Brak obiektu zwraca 404.
- Równoczesna edycja tego samego zlecenia zwraca 409 dzięki `@Version`.

## 6. Elementy rozszerzone

Wybrane elementy (do uzupełnienia po decyzji):

- [ ] Zdarzenia domenowe: powiadomienie tłumacza po przydziale
- [ ] Logowanie i role w Spring Security (menedżer, tłumacz)
- [ ] Actuator z własną metryką: liczba zleceń po terminie
- [ ] Stronicowanie i sortowanie listy zleceń
- [ ] Pokrycie testami w JaCoCo (min. 60%)

## 7. Podział pracy

| Osoba | Zakres |
|---|---|
| Marharyta Martsulevich | Menedżer, tłumacz (encje, repozytoria), operacja przydziału, testy `@DataJpaTest` i testy serwisu przydziału |
| Vladyslav Hryban | Klient, zlecenie, operacja rozliczenia, raport, `data.sql`, testy MockMvc, konfiguracja |

Model danych, obsługa błędów (`@RestControllerAdvice`) i README pisaliśmy wspólnie. Każda osoba odpowiada za wyjaśnienie całego kodu, nie tylko swojej części.

## 8. Wykorzystanie AI

_Do uzupełnienia przed oddaniem. Przykładowy opis: w projekcie używaliśmy asystenta AI (Claude) do konsultacji modelu danych, przygotowania szkiców klas i testów oraz wyjaśniania błędów kompilacji. Każdy fragment kodu został przeczytany i zrozumiany przez obie osoby przed włączeniem do repozytorium._
