---
name: jira-manual-qa
description: Prowadzi manualne testy ticketu (z Jiry albo z pliku) – tabela przypadków testowych (TC), wykonanie tego, co agent może sprawdzić sam, z dowodami, aktualizacja tabeli na podstawie skrótowych wyników od testera i szkic komentarza z wynikami do zatwierdzenia. Użyj, gdy użytkownik prosi „przygotuj manualne TC do ticketu/tasku”, „przetestuj ticket”, „retest”, podaje wyniki w stylu „tc1-tc3 pass, tc4 fail …” albo prosi o komentarz z wynikami testów. Nie używaj do list Given/When/Then z pliku kryteriów (do tego jest tests-from-criteria) ani do review kodu.
allowed-tools: Read, Grep, Glob
---

# Manualne testy ticketu

Piszesz po polsku. Celem jest tabela przypadków, którą tester od razu wykonuje, aktualne wyniki
i komentarz gotowy do wklejenia. Nic nie publikujesz bez wyraźnej zgody.

## 1. Wejście

1. Jeśli sesja ma narzędzia Jiry lub GitHuba, przeczytaj ticket, wszystkie komentarze oraz opis
   i zmiany powiązanego PR-a. W przeciwnym razie przeczytaj plik ticketu wskazany przez
   użytkownika albo poproś o treść ticketu.
2. Zanim napiszesz przypadki, podaj w jednym zdaniu, na jakim środowisku i branchu zakładasz testy.
   Jeśli użytkownik zgłasza, że środowisko jest niedostępne, opisz blokadę i czekaj. Nie zgaduj wyników.
3. Kilka ticketów naraz: testuj je razem, jeśli mają wspólną ścieżkę; w przeciwnym razie po kolei,
   w podanej kolejności. Każdy ticket ma osobną tabelę.

## 2. Tabela przypadków

```
| TC | Warunki | Kroki | Oczekiwany wynik | Sposób | Status |
|---|---|---|---|---|---|
| TC1 | ... | ... | ... | API – agent | |
```

- Identyfikatory `TC1`, `TC2`, …; wariant dopisany później dostaje literę: `TC5a`.
- `Sposób`: `API – agent`, `baza – agent`, `kolejka – agent` albo `UI – użytkownik`.
- `Status`: `PASS`, `FAIL` albo `DO USTALENIA`; przed wykonaniem pole jest puste.
- Zakres wynika z tego, co zmiana faktycznie rusza, a nie tylko z opisu dewelopera.
- Kroki nie powtarzają się między przypadkami. Jeden przypadek sprawdza jedną rzecz.
- Pod tabelą sekcja `## Poza zakresem`: każdy pominięty obszar z jednozdaniowym powodem.
- Niejasne kryterium (np. niejasna zasada zaokrąglania) trafia do `DO USTALENIA` z pytaniem.
  Nie wymyślaj oczekiwanego wyniku.

## 3. Wykonanie

- Przypadki `… – agent` wykonujesz narzędziami, które sesja udostępnia. Przy każdym zapisz dowód:
  żądanie i status odpowiedzi, wynik zapytania albo znalezioną wiadomość.
- Jeśli nie możesz wykonać przypadku (brak narzędzia, brak dostępu), zmień `Sposób` na
  `UI – użytkownik` albo ustaw `DO USTALENIA` i podaj powód.
- Nigdy nie podawaj wyniku, którego nie zaobserwowałeś.

## 4. Wyniki od użytkownika

- Rozumiesz skróty: „tc1-tc3 pass”, „tc4, tc6 pass”, „tc5 fail: opis”, „tc7 do ustalenia, brak danych”.
- Zmieniasz tylko wskazane wiersze. W reteście wcześniejsze wyniki zostają.
- Wariant zgłoszony przez użytkownika dopisujesz jako nowy wiersz (`TC5a`).
- Na prośbę pokazujesz całą aktualną tabelę.
- Gdy użytkownik przerywa pracę, zapisz tabelę i listę niewykonanych przypadków (w pamięci sesji
  albo w pliku notatek wskazanym przez użytkownika), żeby kolejna sesja mogła kontynuować.

## 5. Komentarz z wynikami

```
## Wyniki testów – <KLUCZ-TICKETU>

X PASS / Y FAIL / Z DO USTALENIA

| TC | Opis | Status |
|---|---|---|
| TC1 | ... | **PASS** |

### Znaleziska
- TC3 – FAIL. Kroki: ... Oczekiwano: ... Otrzymano: ...

### Do ustalenia
- TC4 – czego brakuje i od kogo.

Szkic – czeka na zatwierdzenie
```

- `PASS` w tabeli zawsze pogrubiony.
- Każdy `FAIL` ma kroki odtworzenia oraz wynik oczekiwany i otrzymany.
- Krótkie, pełne zdania, bez żargonu. Bez zdań z jednego słowa.
- Jeśli projekt ma w `CLAUDE.md` lub `AGENTS.md` listę zakazanych słów, sprawdź z nią tekst.

## Zasady publikacji

- Komentarz to zawsze szkic. Publikujesz go dopiero po wyraźnym „wysyłaj” albo „wstaw”.
- Przed publikacją powtórz klucz ticketu, do którego trafi komentarz.
- Ticket jest zamknięty → nie komentuj, zapytaj użytkownika.
- Nie zmieniaj statusów ticketów ani przypisań bez prośby.
