<conversation_summary>

<decisions>

1. Brak różnych person użytkownika — skupienie się na prostocie projektowania.
2. Zakres tekstu wejściowego: 1000–10000 znaków.
3. Użycie gotowego rozwiązania open-source do algorytmu spaced repetition (FSRS lub SM-2).
4. Struktura fiszki ograniczona do pary przód/tył (tekst).
5. Trzy statusy akceptacji: „zaakceptowana bez zmian", „zaakceptowana po edycji", „odrzucona". Kryterium 75% dotyczy wyłącznie akceptacji bez zmian.
6. Kandydaci na fiszki wyświetlani w liście pod formularzem do generowania tekstu.
7. Brak organizacji fiszek w talie/decks w MVP.
8. Model samooceny z 4 przyciskami: „Nie pamiętam", „Trudne", „Dobre", „Łatwe".
9. Tekst źródłowy przetwarzany jednorazowo, nie przechowywany na stałe.
10. Brak powiadomień e-mail o zaplanowanych powtórkach.
11. Walidacja na frontendzie, backendzie i w bazie danych.
12. Logi zdarzeń przechowywane w DB do mierzenia kryterium 75%.
13. Brak ekranu podsumowania po sesji nauki.
14. Bez przycisku zbiorczego akceptacji („Akceptuj wszystkie").
15. System automatycznie decyduje o liczbie fiszek, bez wyświetlania szacunków.
16. Empty state dla nowych użytkowników bez tutoriala.
17. Edycja fiszek inline z przyciskami „Zapisz"/„Anuluj".
18. Manualne tworzenie fiszek w osobnym formularzu w widoku „Moje fiszki".

</decisions>

<matched_recommendations>

1. **Walidacja i komunikacja błędów**: Walidacja na trzech warstwach (frontend, backend, baza). Komunikat inline „Tekst musi być w zakresie 1000–10000" przy zablokowanym przycisku generowania poza zakresem.

2. **Język generowania**: AI generuje fiszki w tym samym języku co tekst źródłowy — automatycznie bez konfiguracji.

3. **Limit liczby fiszek**: System automatycznie decyduje o liczbie kandydatów bez wyświetlania szacunków


5. **RLS (Row Level Security)**: Użytkownik widzi wyłącznie swoje fiszki/logi.

</matched_recommendations>

<prd_planning_summary>

## Główne wymagania funkcjonalne

### 1. Generowanie fiszek przez AI
- Użytkownik wkleja tekst w zakresie 1000–10000 znaków.
- Walidacja inline: komunikat błędu przy tekście poza zakresem, przycisk zablokowany.
- AI generuje fiszki w języku tekstu źródłowego.
- Kandydaci na fiszki wyświetlani są w liście pod formularzem w trzech statusach: zaakceptowana bez zmian / zaakceptowana po edycji / odrzucona.
- Edycja inline z przyciskami „Zapisz"/„Anuluj".
- Bez przycisku zbiorczego akceptacji.

### 2. Manualne tworzenie fiszek
- Osobny formularz w widoku „Moje fiszki" z polami przód/tył.
- Przycisk „Dodaj fiszkę" wyświetla rozwijany formularz.

### 3. Przeglądanie, edycja, usuwanie fiszek
- Widok „Moje fiszki" zawiera listę wszystkich fiszek.
- Edycja inline każdej fiszki.
- Proste wyszukiwanie tekstowe.
- Usuwanie per fiszkę.

### 4. Sesja nauki (spaced repetition)
- Przycisk „Ucz się" zawsze widoczny.
- Wyświetlenie jednej fiszki: przód → przycisk „Pokaż odpowiedź" → tył + 4 przyciski oceny.
- 4 przyciski: „Nie pamiętam", „Trudne", „Dobre", „Łatwe".
- Brak ekranu podsumowania po sesji.
- Nowe fiszki włączane do najpierw zaplanowanej sesji.

### 5. System kont
- Rejestracja e-mail + hasło.
- Reset hasła.

### 6. Algorytm powtórek
- Użycie gotowego rozwiązania open-source (FSRS lub uproszczona SM-2).
- Nie będzie własnego, zaawansowanego algorytmu.

## Walidacja i obsługa błędów

- **Frontend**: Licznik znaków inline, blokowanie przycisku poza zakresem 1000–10000, komunikaty walidacji.
- **Backend**: Powtórne sprawdzenie zakresu, rate limiting (5 sesji/dzień), obsługa błędów API AI z 1 automatycznym retry.
- **Baza**: Constrainty CHECK na długości tekstu, RLS dla izolacji użytkowników.

## Architektura i technologia

- **Frontend**: Astro/Next.js + shadcn/ui
- **Backend**: Supabase + Edge Functions
- **Baza danych**: PostgreSQL (Supabase)
- **Autoryzacja**: Supabase Auth (e-mail + hasło, opcjonalnie Google)
- **AI**: OpenAI API (lub inny LLM)
- **Algorytm SRS**: Biblioteka FSRS lub uproszczona SM-2

## User Interface — struktura

1. **Widok Generuj**
   - Formularz textarea (placeholder: „Wklej tekst do wygenerowania fiszek…")
   - Licznik znaków (X / 10000)
   - Przycisk „Generuj" (disabled poza zakresem)
   - Lista kandydatów (jeśli dostępna): każdy kandydat z przyciskami „Akceptuj", „Edytuj", „Odrzuć"

2. **Widok Moje fiszki**
   - Przycisk „Dodaj fiszkę" → rozwijany formularz
   - Pole wyszukiwania
   - Lista fiszek z przyciskami „Edytuj", „Usuń" (edycja inline)

3. **Widok Ucz się**
   - Komunikat o braku fiszek lub ekran nauki
   - Ekran nauki: przód fiszki → przycisk „Pokaż odpowiedź" → tył + 4 przyciski oceny
   - Brak podsumowania na końcu sesji

4. **Strony auth**
   - Login, rejestracja,

</prd_planning_summary>

<unresolved_issues>

1. **Prompt dla AI do generowania fiszek**: Jaka dokładna instrukcja dla modelu AI? Czy dodatkowe parametry (poziom trudności, typ fiszki, format odpowiedzi)? Rekomendacja: przygotować 2–3 przykłady promptów w następnym etapie i A/B testować ich jakość.

3. **Integracja algorytmu SRS**: Która dokładnie biblioteka open-source (FSRS, SM-2, inna)? Kto będzie odpowiedzialny za integrację? Rekomendacja: w następnym etapie wybrać konkretną bibliotekę i przygotować proof-of-concept.

</unresolved_issues>

</conversation_summary>