# BTC Widget (Android)

Mały widget na ekran główny: **BTC** + cena w USD, przezroczyste tło, odświeżanie co ok. 5 minut
(oraz po dotknięciu widgetu). Źródło ceny: Coinbase, zapasowo Binance.

## Budowa APK

Lokalnie (Android Studio lub JDK 17 + Android SDK):

    ./gradlew assembleDebug

Plik: `app/build/outputs/apk/debug/app-debug.apk`

Bez instalowania czegokolwiek: wrzuć ten folder do nowego repozytorium na GitHubie (gałąź `main`).
Workflow w `.github/workflows/build.yml` zbuduje APK - pobierzesz go w zakładce Actions → Artifacts.

## Instalacja i dodanie widgetu

1. Zainstaluj `app-debug.apk` (zezwól na instalację z nieznanych źródeł).
2. Przytrzymaj puste miejsce na ekranie głównym → Widżety → BTC Widget → przeciągnij "BTC cena".
3. POCO/Xiaomi: Ustawienia → Aplikacje → BTC Widget → Autostart ON, Oszczędzanie baterii → Bez ograniczeń.
