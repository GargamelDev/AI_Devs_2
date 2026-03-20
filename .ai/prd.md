# Dokument wymagań produktu (PRD) - 10x Cards

## 1. Przegląd produktu

10x Cards to webowa aplikacja do tworzenia i nauki fiszek z wykorzystaniem sztucznej inteligencji oraz algorytmu powtórek rozłożonych w czasie (spaced repetition). Aplikacja umożliwia użytkownikom wklejenie tekstu źródłowego, na podstawie którego AI automatycznie generuje kandydatów na fiszki w formacie przód/tył. Użytkownik przegląda wygenerowane propozycje, akceptuje je, edytuje lub odrzuca, a następnie uczy się zaakceptowanych fiszek w sesjach opartych na algorytmie open-source (FSRS lub SM-2).

Projekt koncentruje się na prostocie — brak person użytkownika, brak organizacji fiszek w talie, brak tutoriali. Docelowo MVP ma zweryfikować hipotezę, że AI potrafi generować fiszki na tyle dobrze, aby co najmniej 75% z nich było akceptowanych bez zmian.

Stos technologiczny:
- Frontend: Astro 5 + React + shadcn/ui
- Backend: Supabase (PostgreSQL, Edge Functions, Auth)
- AI: OpenAI API (lub inny LLM)
- Algorytm SRS: biblioteka FSRS lub uproszczona SM-2

## 2. Problem użytkownika

Ręczne tworzenie fiszek z materiałów edukacyjnych jest czasochłonne i zniechęca użytkowników do korzystania z efektywnej metody nauki jaką jest spaced repetition. Użytkownicy potrzebują narzędzia, które:

- Automatycznie przetwarza tekst źródłowy i generuje z niego gotowe fiszki, eliminując żmudne ręczne tworzenie.
- Pozwala szybko zweryfikować jakość wygenerowanych fiszek i zaakceptować je, edytować bądź odrzucić.
- Oferuje sesje nauki oparte na sprawdzonym algorytmie powtórek, aby efektywnie utrwalać wiedzę.
- Jest prosty w użyciu — rejestracja, wklejenie tekstu, akceptacja fiszek, nauka — bez zbędnych konfiguracji.

## 3. Wymagania funkcjonalne

### 3.1. Generowanie fiszek przez AI
- Użytkownik wkleja tekst o długości od 1000 do 10000 znaków w dedykowany formularz (textarea).
- Walidacja zakresu na trzech warstwach: frontend (licznik znaków inline, blokada przycisku), backend (ponowne sprawdzenie), baza danych (constraint CHECK).
- Komunikat walidacji inline: „Tekst musi mieć od 1000 do 10000 znaków".
- Przycisk „Generuj" jest zablokowany (disabled), gdy tekst jest poza zakresem.
- AI generuje fiszki w języku tekstu źródłowego — automatycznie, bez konfiguracji językowej.
- System samodzielnie decyduje o liczbie wygenerowanych kandydatów (bez wyświetlania szacunków użytkownikowi).
- Tekst źródłowy jest przetwarzany jednorazowo i nie jest przechowywany na stałe.
- Backend obsługuje błędy API AI z jednym automatycznym retry.
- Rate limiting: maksymalnie 5 sesji generowania dziennie na użytkownika.

### 3.2. Przegląd i akceptacja kandydatów
- Kandydaci na fiszki wyświetlani są w liście bezpośrednio pod formularzem generowania.
- Każdy kandydat posiada trzy opcje: „Akceptuj", „Edytuj", „Odrzuć".
- Trzy statusy akceptacji: zaakceptowana bez zmian, zaakceptowana po edycji, odrzucona.
- Edycja inline z przyciskami „Zapisz" i „Anuluj".
- Brak przycisku zbiorczego akceptacji („Akceptuj wszystkie").
- Logi zdarzeń (akceptacja/edycja/odrzucenie) przechowywane w bazie danych w celu mierzenia kryterium 75%.

### 3.3. Manualne tworzenie fiszek
- W widoku „Moje fiszki" dostępny jest przycisk „Dodaj fiszkę".
- Po kliknięciu wyświetla się rozwijany formularz z polami „Przód" i „Tył".
- Fiszka tworzona manualnie ma taką samą strukturę jak fiszka wygenerowana przez AI (para przód/tył, tylko tekst).

### 3.4. Przeglądanie, edycja i usuwanie fiszek
- Widok „Moje fiszki" zawiera listę wszystkich zaakceptowanych fiszek użytkownika.
- Każda fiszka ma przyciski „Edytuj" i „Usuń".
- Edycja odbywa się inline (w miejscu) z przyciskami „Zapisz" i „Anuluj".
- Proste wyszukiwanie tekstowe po zawartości fiszek.
- Usuwanie odbywa się per fiszkę (brak usuwania zbiorczego).

### 3.5. Sesja nauki (spaced repetition)
- Przycisk „Ucz się" jest zawsze widoczny w nawigacji.
- Sesja wyświetla jedną fiszkę naraz: najpierw przód, po kliknięciu „Pokaż odpowiedź" — tył fiszki oraz 4 przyciski oceny.
- Przyciski oceny: „Nie pamiętam", „Trudne", „Dobre", „Łatwe".
- Nowe fiszki (nigdy jeszcze nieoceniane) są włączane do najbliższej zaplanowanej sesji.
- Brak ekranu podsumowania po zakończeniu sesji — użytkownik widzi komunikat o braku fiszek do powtórki.
- Empty state dla nowych użytkowników (bez fiszek) — prosty komunikat, bez tutoriala.

### 3.6. Algorytm powtórek
- Wykorzystanie gotowej biblioteki open-source: FSRS lub uproszczona SM-2.
- Algorytm wyznacza daty kolejnych powtórek na podstawie oceny użytkownika.
- Brak własnego, zaawansowanego algorytmu — priorytet na integrację sprawdzonego rozwiązania.

### 3.7. System kont użytkowników
- Rejestracja za pomocą adresu e-mail i hasła.
- Logowanie za pomocą adresu e-mail i hasła.
- Opcjonalnie logowanie przez Google (Supabase Auth).
- Funkcja resetowania hasła.
- RLS (Row Level Security) — użytkownik widzi wyłącznie swoje fiszki i logi.
- Brak powiadomień e-mail o zaplanowanych powtórkach.

### 3.8. Walidacja i obsługa błędów
- Frontend: licznik znaków inline, blokowanie przycisku poza zakresem 1000–10000, komunikaty walidacji przy polach.
- Backend: ponowne sprawdzenie zakresu, rate limiting, obsługa błędów API AI z 1 automatycznym retry.
- Baza danych: constrainty CHECK na długości pól tekstowych, RLS dla izolacji danych użytkowników.

## 4. Granice produktu

Następujące funkcjonalności nie wchodzą w zakres MVP:
- Organizacja fiszek w talie (decks).
- Różne persony użytkownika.
- Tutorial lub onboarding dla nowych użytkowników.
- Powiadomienia e-mail o zaplanowanych sesjach nauki.
- Ekran podsumowania po zakończeniu sesji nauki.
- Przycisk zbiorczej akceptacji („Akceptuj wszystkie") kandydatów.
- Szacowanie lub wyświetlanie przewidywanej liczby fiszek przed generowaniem.
- Przechowywanie tekstu źródłowego na stałe.
- Import/eksport fiszek.
- Współdzielenie fiszek między użytkownikami.
- Aplikacja mobilna (natywna).
- Multimedia na fiszkach (obrazy, audio).
- Zaawansowane statystyki nauki.
- Własny, niestandardowy algorytm spaced repetition.

## 5. Historyjki użytkowników

### US-001: Rejestracja konta
Tytuł: Rejestracja nowego użytkownika

Opis: Jako nowy użytkownik chcę założyć konto za pomocą adresu e-mail i hasła, aby móc korzystać z aplikacji i mieć dostęp do swoich fiszek.

Kryteria akceptacji:
- Formularz rejestracji zawiera pola: e-mail, hasło, potwierdzenie hasła.
- System waliduje poprawność formatu e-mail.
- System waliduje siłę hasła (minimum 8 znaków).
- Po pomyślnej rejestracji użytkownik jest przekierowany do głównego widoku aplikacji.
- Przy próbie rejestracji z już istniejącym e-mailem wyświetlany jest komunikat o błędzie.
- Dane konta są zabezpieczone przez Supabase Auth.

### US-002: Logowanie do konta
Tytuł: Logowanie istniejącego użytkownika

Opis: Jako zarejestrowany użytkownik chcę zalogować się na swoje konto, aby uzyskać dostęp do swoich fiszek i sesji nauki.

Kryteria akceptacji:
- Formularz logowania zawiera pola: e-mail, hasło.
- Po poprawnym logowaniu użytkownik jest przekierowany do głównego widoku aplikacji.
- Przy błędnych danych wyświetlany jest komunikat „Nieprawidłowy e-mail lub hasło".
- Sesja użytkownika jest utrzymywana do momentu wylogowania.

### US-003: Reset hasła
Tytuł: Odzyskiwanie dostępu przez reset hasła

Opis: Jako użytkownik, który zapomniał hasła, chcę zresetować je za pomocą e-maila, aby odzyskać dostęp do konta.

Kryteria akceptacji:
- Na stronie logowania dostępny jest link „Zapomniałem hasła".
- Użytkownik podaje adres e-mail i otrzymuje wiadomość z linkiem do resetu.
- Link do resetu jest jednorazowy i ma ograniczony czas ważności.
- Po ustawieniu nowego hasła użytkownik może zalogować się ponownie.

### US-004: Logowanie przez Google
Tytuł: Logowanie za pomocą konta Google

Opis: Jako użytkownik chcę zalogować się za pomocą konta Google, aby szybciej uzyskać dostęp do aplikacji bez tworzenia osobnego hasła.

Kryteria akceptacji:
- Na stronie logowania i rejestracji dostępny jest przycisk „Zaloguj się przez Google".
- Po autoryzacji przez Google użytkownik jest przekierowany do głównego widoku aplikacji.
- Konto jest automatycznie tworzone przy pierwszym logowaniu przez Google.

### US-005: Generowanie fiszek z tekstu
Tytuł: Generowanie kandydatów na fiszki przez AI

Opis: Jako użytkownik chcę wkleić tekst źródłowy i wygenerować z niego fiszki za pomocą AI, aby zaoszczędzić czas na ręcznym tworzeniu fiszek.

Kryteria akceptacji:
- Formularz zawiera pole textarea z placeholderem „Wklej tekst do wygenerowania fiszek…".
- Wyświetlany jest licznik znaków w formacie „X / 10000".
- Przycisk „Generuj" jest zablokowany (disabled), gdy tekst ma mniej niż 1000 lub więcej niż 10000 znaków.
- Przy tekście poza zakresem wyświetlany jest komunikat inline „Tekst musi mieć od 1000 do 10000 znaków".
- Po kliknięciu „Generuj" wyświetlany jest wskaźnik ładowania.
- Po przetworzeniu pod formularzem pojawia się lista wygenerowanych kandydatów na fiszki.
- Fiszki są generowane w języku tekstu źródłowego.
- Tekst źródłowy nie jest zapisywany na stałe po przetworzeniu.

### US-006: Przeglądanie kandydatów na fiszki
Tytuł: Wyświetlanie listy wygenerowanych kandydatów

Opis: Jako użytkownik chcę zobaczyć listę wygenerowanych przez AI kandydatów na fiszki, aby zdecydować, które z nich zaakceptować, edytować lub odrzucić.

Kryteria akceptacji:
- Kandydaci wyświetlani są w liście pod formularzem generowania.
- Każdy kandydat pokazuje treść przodu i tyłu fiszki.
- Przy każdym kandydacie widoczne są trzy przyciski: „Akceptuj", „Edytuj", „Odrzuć".
- Liczba kandydatów jest ustalana automatycznie przez system.

### US-007: Akceptacja kandydata bez zmian
Tytuł: Zaakceptowanie fiszki bez edycji

Opis: Jako użytkownik chcę zaakceptować wygenerowaną fiszkę bez zmian, aby szybko dodać ją do mojej kolekcji.

Kryteria akceptacji:
- Po kliknięciu „Akceptuj" fiszka jest zapisywana z statusem „zaakceptowana bez zmian".
- Fiszka pojawia się w widoku „Moje fiszki".
- Fiszka jest dostępna w sesjach nauki.
- Zdarzenie akceptacji jest logowane w bazie danych.

### US-008: Edycja i akceptacja kandydata
Tytuł: Edycja wygenerowanej fiszki przed akceptacją

Opis: Jako użytkownik chcę edytować treść wygenerowanej fiszki przed jej zaakceptowaniem, aby poprawić lub dostosować jej zawartość.

Kryteria akceptacji:
- Po kliknięciu „Edytuj" pola przód i tył fiszki stają się edytowalne (inline).
- Wyświetlane są przyciski „Zapisz" i „Anuluj".
- Po kliknięciu „Zapisz" fiszka jest zapisywana ze statusem „zaakceptowana po edycji".
- Po kliknięciu „Anuluj" zmiany są cofane i fiszka wraca do stanu przed edycją.
- Zdarzenie edycji i akceptacji jest logowane w bazie danych.

### US-009: Odrzucenie kandydata
Tytuł: Odrzucenie wygenerowanej fiszki

Opis: Jako użytkownik chcę odrzucić wygenerowaną fiszkę, aby nie trafiła do mojej kolekcji.

Kryteria akceptacji:
- Po kliknięciu „Odrzuć" fiszka jest oznaczana jako odrzucona.
- Odrzucona fiszka nie jest widoczna w widoku „Moje fiszki".
- Odrzucona fiszka nie pojawia się w sesjach nauki.
- Zdarzenie odrzucenia jest logowane w bazie danych.

### US-010: Manualne tworzenie fiszki
Tytuł: Ręczne dodanie nowej fiszki

Opis: Jako użytkownik chcę ręcznie utworzyć fiszkę, podając treść przodu i tyłu, aby dodać własne materiały do nauki.

Kryteria akceptacji:
- W widoku „Moje fiszki" dostępny jest przycisk „Dodaj fiszkę".
- Po kliknięciu wyświetla się rozwijany formularz z polami „Przód" i „Tył".
- Oba pola są wymagane — formularz nie pozwala na zapis pustych pól.
- Po zapisaniu fiszka pojawia się na liście w widoku „Moje fiszki".
- Fiszka jest dostępna w sesjach nauki.

### US-011: Przeglądanie listy fiszek
Tytuł: Wyświetlenie wszystkich fiszek użytkownika

Opis: Jako użytkownik chcę zobaczyć listę wszystkich moich fiszek, aby zarządzać swoją kolekcją.

Kryteria akceptacji:
- Widok „Moje fiszki" wyświetla wszystkie zaakceptowane fiszki użytkownika.
- Każda fiszka pokazuje treść przodu i tyłu.
- Przy każdej fiszce widoczne są przyciski „Edytuj" i „Usuń".
- Fiszki są widoczne wyłącznie dla ich właściciela (RLS).

### US-012: Wyszukiwanie fiszek
Tytuł: Wyszukiwanie fiszek po treści

Opis: Jako użytkownik chcę wyszukać fiszki po treści, aby szybko znaleźć konkretne materiały.

Kryteria akceptacji:
- W widoku „Moje fiszki" dostępne jest pole wyszukiwania.
- Wyszukiwanie działa po treści przodu i tyłu fiszki.
- Wyniki filtrują listę fiszek w czasie rzeczywistym lub po zatwierdzeniu zapytania.
- Przy braku wyników wyświetlany jest odpowiedni komunikat.

### US-013: Edycja istniejącej fiszki
Tytuł: Edycja zapisanej fiszki

Opis: Jako użytkownik chcę edytować istniejącą fiszkę, aby poprawić lub zaktualizować jej treść.

Kryteria akceptacji:
- Po kliknięciu „Edytuj" pola przodu i tyłu fiszki stają się edytowalne (inline).
- Wyświetlane są przyciski „Zapisz" i „Anuluj".
- Po kliknięciu „Zapisz" zmiany są zapisywane i fiszka wraca do trybu podglądu.
- Po kliknięciu „Anuluj" zmiany są cofane.
- Walidacja nie pozwala na zapisanie pustych pól.

### US-014: Usuwanie fiszki
Tytuł: Usunięcie fiszki z kolekcji

Opis: Jako użytkownik chcę usunąć fiszkę, aby pozbyć się nieaktualnych lub niepotrzebnych materiałów.

Kryteria akceptacji:
- Po kliknięciu „Usuń" wyświetlany jest komunikat potwierdzenia.
- Po potwierdzeniu fiszka jest trwale usuwana.
- Usunięta fiszka nie pojawia się w widoku „Moje fiszki" ani w sesjach nauki.

### US-015: Rozpoczęcie sesji nauki
Tytuł: Rozpoczęcie sesji powtórek

Opis: Jako użytkownik chcę rozpocząć sesję nauki, aby powtarzać fiszki zgodnie z algorytmem spaced repetition.

Kryteria akceptacji:
- Przycisk „Ucz się" jest zawsze widoczny w nawigacji.
- Po kliknięciu „Ucz się" wyświetlana jest pierwsza fiszka zaplanowana do powtórki.
- Jeśli brak fiszek do powtórki, wyświetlany jest komunikat „Brak fiszek do nauki".
- Nowe fiszki (jeszcze nieoceniane) są włączane do sesji.

### US-016: Przebieg nauki fiszki
Tytuł: Wyświetlanie fiszki i ocena znajomości

Opis: Jako użytkownik chcę zobaczyć przód fiszki, odsłonić odpowiedź i ocenić swoją znajomość, aby algorytm zaplanował następną powtórkę.

Kryteria akceptacji:
- Wyświetlany jest przód fiszki.
- Po kliknięciu „Pokaż odpowiedź" wyświetlany jest tył fiszki.
- Pod odpowiedzią wyświetlane są 4 przyciski: „Nie pamiętam", „Trudne", „Dobre", „Łatwe".
- Po wybraniu oceny algorytm SRS oblicza termin kolejnej powtórki.
- Wyświetlana jest następna fiszka w sesji.

### US-017: Zakończenie sesji nauki
Tytuł: Zakończenie sesji po wyczerpaniu fiszek

Opis: Jako użytkownik chcę wiedzieć, kiedy skończyły się fiszki do powtórki w danej sesji.

Kryteria akceptacji:
- Po przeglądnięciu i ocenieniu wszystkich fiszek zaplanowanych na sesję wyświetlany jest komunikat o zakończeniu (np. „Brak więcej fiszek do nauki").
- Brak ekranu podsumowania (statystyk sesji).
- Użytkownik może wrócić do innego widoku za pomocą nawigacji.

### US-018: Empty state dla nowego użytkownika
Tytuł: Widok pustego stanu dla użytkownika bez fiszek

Opis: Jako nowy użytkownik bez żadnych fiszek chcę zobaczyć czytelny komunikat, aby zrozumieć, co mogę zrobić dalej.

Kryteria akceptacji:
- W widoku „Moje fiszki" przy braku fiszek wyświetlany jest komunikat informujący o braku fiszek.
- W widoku „Ucz się" przy braku fiszek wyświetlany jest komunikat „Brak fiszek do nauki".
- Brak tutoriala ani interaktywnego onboardingu.

### US-019: Rate limiting generowania fiszek
Tytuł: Ograniczenie liczby sesji generowania

Opis: Jako system chcę ograniczyć liczbę sesji generowania fiszek do 5 dziennie na użytkownika, aby zapobiec nadmiernemu zużyciu zasobów API AI.

Kryteria akceptacji:
- Użytkownik może wykonać maksymalnie 5 sesji generowania fiszek w ciągu jednej doby.
- Po przekroczeniu limitu przycisk „Generuj" jest zablokowany i wyświetlany jest komunikat o osiągnięciu limitu.
- Limit resetuje się po upływie doby.

### US-020: Izolacja danych użytkowników (RLS)
Tytuł: Bezpieczeństwo danych — Row Level Security

Opis: Jako użytkownik chcę mieć pewność, że moje fiszki i dane nauki są widoczne wyłącznie dla mnie.

Kryteria akceptacji:
- Polityki RLS w bazie danych zapewniają, że użytkownik ma dostęp wyłącznie do swoich fiszek.
- Polityki RLS obejmują tabele fiszek oraz logów zdarzeń.
- Próba dostępu do danych innego użytkownika (np. przez manipulację API) zwraca pusty wynik lub błąd autoryzacji.

### US-021: Wylogowanie
Tytuł: Wylogowanie z aplikacji

Opis: Jako zalogowany użytkownik chcę się wylogować, aby zabezpieczyć swoje konto.

Kryteria akceptacji:
- W nawigacji dostępna jest opcja „Wyloguj".
- Po wylogowaniu użytkownik jest przekierowany na stronę logowania.
- Sesja użytkownika jest zakończona — nie ma dostępu do chronionych widoków bez ponownego logowania.

### US-022: Obsługa błędów generowania AI
Tytuł: Obsługa błędów komunikacji z API AI

Opis: Jako użytkownik chcę być poinformowany o problemie z generowaniem fiszek, gdy API AI jest niedostępne lub zwraca błąd.

Kryteria akceptacji:
- W przypadku błędu API AI system automatycznie ponawia próbę (1 retry).
- Jeśli po ponowieniu błąd nadal występuje, użytkownik widzi komunikat o problemie z generowaniem.
- Komunikat sugeruje ponowne spróbowanie za chwilę.
- Tekst wklejony przez użytkownika pozostaje w formularzu (nie jest usuwany).

### US-023: Walidacja formularza manualnego tworzenia fiszki
Tytuł: Walidacja pól przy ręcznym tworzeniu fiszki

Opis: Jako użytkownik chcę widzieć komunikaty walidacji przy tworzeniu fiszki ręcznie, aby uniknąć zapisu nieprawidłowych danych.

Kryteria akceptacji:
- Pola „Przód" i „Tył" są wymagane.
- Przy próbie zapisu z pustym polem wyświetlany jest komunikat walidacji.
- Przycisk zapisu jest zablokowany, gdy wymagane pola są puste.

### US-024: Dostęp do aplikacji bez logowania
Tytuł: Przekierowanie niezalogowanego użytkownika

Opis: Jako niezalogowany użytkownik próbujący uzyskać dostęp do chronionych widoków chcę być przekierowany na stronę logowania.

Kryteria akceptacji:
- Widoki „Generuj", „Moje fiszki" i „Ucz się" są dostępne wyłącznie po zalogowaniu.
- Niezalogowany użytkownik próbujący wejść na chroniony widok jest przekierowany na stronę logowania.
- Po zalogowaniu użytkownik jest przekierowany do widoku, do którego pierwotnie próbował uzyskać dostęp.

## 6. Metryki sukcesu

1. Wskaźnik akceptacji fiszek bez zmian: co najmniej 75% fiszek wygenerowanych przez AI jest akceptowanych przez użytkowników bez żadnych edycji. Metryka mierzona na podstawie logów zdarzeń przechowywanych w bazie danych (stosunek liczby fiszek o statusie „zaakceptowana bez zmian" do łącznej liczby wygenerowanych kandydatów).

2. Wskaźnik wykorzystania generowania AI: użytkownicy korzystają z generowania AI jako głównej metody tworzenia fiszek — co najmniej 75% fiszek w systemie pochodzi z generowania AI (a nie z ręcznego tworzenia).

3. Retencja sesji nauki: użytkownicy wracają do sesji nauki — mierzona jako odsetek użytkowników, którzy wykonali co najmniej 2 sesje nauki w ciągu pierwszego tygodnia od rejestracji.

4. Dzienny wskaźnik nauki: średnia liczba fiszek przeglądanych dziennie na aktywnego użytkownika w sesjach nauki.
