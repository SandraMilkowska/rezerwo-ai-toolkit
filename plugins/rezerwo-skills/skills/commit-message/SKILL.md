---
name: commit-message
description: Pisze komunikat commita w konwencji zespołu (typ(obszar) po angielsku, treść z sekcją Why i odwołaniem do testów) na podstawie diffu. Użyj, gdy użytkownik prosi o commit message, opis commita albo „jak to zakomitować”.
allowed-tools: Read, Grep, Glob
---

# Komunikat commita

## Skąd wziąć zmiany

Przeczytaj diff wskazany przez użytkownika (np. `changes.diff`). Jeśli go nie wskazał, poproś
o wynik `git diff --staged`.

## Format (obowiązkowy)

Komunikat jest po angielsku, nawet jeśli rozmowa jest po polsku.

```
<type>(<scope>): <summary>

<what changed, 1–3 lines, concrete values before → after>

Why: <one sentence; if unknown write "Why: TODO – author to fill in">
Tests: <which tests were added or changed, or "none">
```

- `type`: jedno z `feat`, `fix`, `refactor`, `test`, `docs`, `chore`.
  Zmiana zachowania widocznego dla użytkownika to `feat` albo `fix`, nigdy `refactor`.
- `scope`: nazwa modułu, którego dotyczy większość zmian (np. `refunds`, `money`), małymi literami.
- `summary`: tryb rozkazujący, małą literą, bez kropki, cała pierwsza linia do 72 znaków.
- Druga linia jest pusta.
- Linie treści do 72 znaków.
- Wartości liczbowe zapisuj jako `before → after`, np. `refund window 24h → 12h`.

## Wynik

Odpowiedz wyłącznie komunikatem w bloku kodu, bez wstępu.
