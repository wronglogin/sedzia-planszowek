# Sędzia planszówek

Aplikacja na Androida: zasady Twoich gier planszowych (z dodatkami), odpowiedzi na pytania o zasady przez Gemini, zapis rozgrywek i ranking graczy.

**W przeglądarce:** https://wronglogin.github.io/sedzia-planszowek/

**Pobierz najnowszą wersję na Androida:** https://github.com/wronglogin/sedzia-planszowek/releases/latest/download/SedziaPlanszowek.apk

## Pierwsze uruchomienie
1. Zainstaluj APK (zezwól na instalację z nieznanych źródeł).
2. Utwórz darmowy klucz na https://aistudio.google.com/apikey i wklej go w ustawieniach (⚙).
3. Dodaj grę – zasady pobiorą się z sieci.

Dane są zapisane w telefonie. Kopię zapasową zrobisz w ustawieniach.

## Grupy
Ustawienia → Grupa: utwórz grupę i wyślij kod znajomym. Gry, zasady, gracze, rozgrywki i ranking są wtedy wspólne (Firebase Realtime Database `sedzia-planszowek`, reguły w `database.rules.json`).

## Budowanie
Każdy push na `main` buduje APK w GitHub Actions i tworzy nowe wydanie.
Interfejs aplikacji to `app/src/main/assets/index.html`.
