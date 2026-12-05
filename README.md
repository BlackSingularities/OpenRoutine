<!-- header:start -->
<h1 align="center">OpenRoutine</h1>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openroutine"><img src="docs/readme/icon.png" alt="OpenRoutine" width="128" height="128"></a>
</p>

<p align="center">
  <strong>Graficzny automat dla telefonu: zdarzenie, warunek, akcja. Bez programowania i bez wysyłania danych.</strong><br>
  <em>A visual automation tool for your phone: event, condition, action. No coding and no data leaving the device.</em>
</p>

<p align="center">
  <a href="https://redzikowski.com/portfolio/openroutine"><img alt="download" src="https://img.shields.io/github/v/release/BlackSingularities/OpenRoutine?label=download&color=fe7d37&filter=v*"></a>
  <a href="https://buycoffee.to/adamredzikowski"><img alt="support buycoffee.to" src="https://img.shields.io/badge/support-buycoffee.to-ff5f5f"></a>
  <a href="https://paypal.me/AdamRedzikowski"><img alt="support PayPal" src="https://img.shields.io/badge/support-PayPal-0070ba"></a>
  <img alt="Windows 10+" src="https://img.shields.io/badge/Windows-10%2B-0078D4">
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-34A853">
</p>

<p align="center">
  <img src="docs/readme/screenshot-1.webp" alt="Szablony rutyn: wyzwalacze, warunki i akcje" width="260">
  <img src="docs/readme/screenshot-2.webp" alt="OpenRoutine – Rutyny (Android)" width="260">
  <img src="docs/readme/screenshot-3.webp" alt="OpenRoutine – Edytor (Android)" width="260">
</p>
<!-- header:end -->

**Graficzny automat dla Twoich aplikacji: zdarzenie → warunek → akcja.** Na początek pliki, harmonogramy i jawnie udostępnione integracje – a do tego bateria, ekran, sieć, powiadomienia i SMS. Czarno-biały interfejs w stylu OpenPDF, bez reklam, śledzenia i konta. Rutyny zostają w telefonie.

[![Build & Release](../../actions/workflows/release.yml/badge.svg)](../../actions/workflows/android.yml)

## Pobieranie

Najnowszy plik jest w **[Releases → Latest](../../releases/latest)**. Wydanie powstaje wyłącznie po wypchnięciu tagu `vX.Y.Z`, a aplikacja sama proponuje aktualizację.

1. Pobierz `OpenRoutine-x.y.z.apk` na telefon i zainstaluj (Android 10 / API 29 lub nowszy).
2. Zacznij od zakładki **Szablony** albo przycisku **Nowa rutyna**.
3. Nadaj uprawnienia, o które prosi aplikacja – tylko te, których wymagają Twoje rutyny (zakładka **Więcej**).

## Jak to działa

| Część | Znaczenie |
|---|---|
| **Gdy** | Wyzwalacze – wystarczy dowolny z nich. |
| **Jeśli** | Warunki (opcjonalne) – wszystkie albo dowolny. |
| **Wykonaj** | Akcje po kolei; błąd jednej nie zatrzymuje kolejnych, chyba że włączysz „Przerwij po błędzie”. |

Dodatkowo: odstęp między uruchomieniami, przycisk „Wypróbuj”, skrót na ekranie głównym, duplikowanie i kolejność rutyn.

### Wyzwalacze (25)
O godzinie (dni tygodnia) · W dniu miesiąca · Jednorazowo (data i godzina) · Co pewien czas · Po uruchomieniu telefonu · Ręcznie lub skrótem · Poziom baterii (spada do / rośnie do) · Ładowarka · Ekran (włączony, wyłączony, odblokowany) · Słuchawki · Wi-Fi · Bluetooth · Tryb samolotowy · Oszczędzanie baterii · Nowy plik w folderze (wzorce `*.pdf;*.jpg`) · Powiadomienie aplikacji (filtr aplikacji i tekstu) · Przychodzący SMS (nadawca, treść) · Połączenie telefoniczne (dzwoni, rozmowa, koniec; filtr numeru) · Internet (dostępny / brak) · Urządzenie Bluetooth (nazwa) · Zmiana trybu dzwonka · Zmiana Nie przeszkadzać · Temperatura baterii · Instalacja / aktualizacja / usunięcie aplikacji · Zdarzenie z innej aplikacji.

### Warunki (26)
Pora dnia (także przez północ) · Dzień tygodnia · Poziom baterii · Ładowanie · Sieć (Wi-Fi, komórkowa, dowolna, brak) · Ekran · Słuchawki (przewodowe i Bluetooth) · Tryb dzwonka · Nie przeszkadzać · Oszczędzanie baterii · Bluetooth · Zmienna (=, ≠, zawiera, nie zawiera, zaczyna się / kończy na, >, ≥, <, ≤, wyrażenie regularne, pusta, ma wartość) · Plik w folderze · Losowo · Miesiąc · Zakres dat (także co roku, np. 12-20…01-06) · Tryb samolotowy · Blokada ekranu · Gra muzyka · Trwa rozmowa · Poziom głośności · Temperatura baterii · Latarka · Aplikacja zainstalowana · Stan innej rutyny · Od ostatniego uruchomienia.

### Akcje (45)
Powiadomienie · Krótki komunikat · Powiedz na głos (TTS) · Wibracja (wzory) · Dźwięk · Tryb dzwonka · Nie przeszkadzać · Głośność strumieni · Jasność (ręczna/automatyczna) · Latarka · Sterowanie muzyką · Otwórz aplikację · Otwórz stronę / tel: / geo: · Żądanie HTTP (metoda, nagłówki, treść, odpowiedź do zmiennej) · Udostępnij tekst · Schowek · Wyślij SMS · Kopiuj / przenieś / usuń pliki (wzorzec, wiek) · Zapis tekstu do pliku · Ustaw zmienną · Licz na zmiennej · Czekaj · Przerwij, jeśli… · Uruchom inną rutynę · Włącz / wyłącz rutynę · Wyślij intencję · Wpis do dziennika · Głośniej / ciszej / wycisz · Czas wygaszania ekranu · Obracanie ekranu · Usuń powiadomienia rutyn · Zadzwoń · Napisz e-mail · Ustaw budzik · Ustaw minutnik · Nawiguj do · Otwórz ustawienia (Wi-Fi, Bluetooth, lokalizacja…) · Przetwórz tekst (regex, zamiana, cyfry, fragment…) · Losowa liczba · Data do zmiennej (format, przesunięcie) · Odczytaj JSON (ścieżka `a.b.0.c`) · Wczytaj plik do zmiennej · Usuń zmienną · Pomiń akcje, jeśli… (prosty „jeśli–to”) · Czekaj do godziny.

### Szablony (42)
Pogrupowane: dzień i noc, bateria, praca, łączność i podróże, wiadomości i połączenia, zdrowie, pliki, integracje – m.in. pogoda o poranku z wttr.in, kod z SMS do schowka, auto przez Bluetooth, pauza muzyki na rozmowę, przegrzanie baterii, pomodoro, autoodpowiedź na urlopie, stan telefonu do Home Assistant.

### Zmienne
W każdym polu tekstowym: `{time}`, `{date}`, `{datetime}`, `{weekday}`, `{battery}`, `{routine}`, `{trigger}`, `{random}`, `{hour}`, `{minute}`, `{day}`, `{month}`, `{year}`, `{timestamp}`, `{charging}`, `{network}`, `{ringer}`, `{volume_music}`, `{battery_temp}`, dane wyzwalacza (`{file}`, `{file_uri}`, `{sms_from}`, `{sms_body}`, `{notif_app}`, `{notif_title}`, `{notif_text}`, `{call_number}`, `{bt_name}`, `{package}`, `{app_name}`, `{extra}`), `{http_response}`, `{http_code}`, `{files_count}` i własne zmienne.

### Integracje
Inne aplikacje uruchamiają wyzwalacz „Zdarzenie z innej aplikacji” intencją z tokenem z zakładki **Więcej**:

```bash
adb shell am broadcast -a com.blacksingularities.openroutine.EVENT -p com.blacksingularities.openroutine --es event latarka --es token TOKEN --es extra "dane"
```

W drugą stronę działają akcje „Wyślij intencję” i „Żądanie HTTP”.

## Windows

Osobna aplikacja w folderze [`windows/`](windows) – ten sam pomysł „gdy → jeśli → wykonaj”, kompaktowy czarno-biały interfejs w stylu OpenPano, praca w tle z ikoną w zasobniku.

- **Instalacja:** z [Releases → Latest](../../releases/latest) pobierz `OpenRoutine-x.y.z-setup-x64.exe` (Windows 10/11, 64-bit). Wydawany jest wyłącznie instalator.
- **Wyzwalacze (34):** godzina, interwał, dzień miesiąca, jednorazowo, po zalogowaniu, ręcznie (także z menu zasobnika), globalny skrót klawiszowy, wschód / zachód słońca, dostępność serwera, zmiana na stronie lub w API, bezczynność, powrót do komputera, blokada ekranu, zasilacz, bateria, oszczędzanie energii, procesor, pamięć, miejsce na dysku, monitory, motyw Windows, pełny ekran, start / zamknięcie / aktywacja aplikacji, tytuł okna, internet, Wi-Fi, dysk USB, plik w folderze, schowek, zdarzenie HTTP lub CLI, inna rutyna, zmiana zmiennej.
- **Warunki (34) i akcje (66):** zasilanie, okna i aplikacje, klawiatura, schowek, dźwięk, motyw, tapeta, jasność, zrzuty ekranu, pliki i ZIP, porządkowanie Pobranych, Kosz, TEMP, DNS, HTTP, PowerShell, CMD, zmienne, obliczenia, tekst, JSON, łańcuchy rutyn.
- **Szablony (85)** w 9 grupach: dzień i praca, skupienie i zdrowie, zasilanie, aplikacje, pliki i kopie, sieć i urządzenia, konserwacja, schowek, integracje.
- **Interfejs:** Przegląd dnia, paleta poleceń Ctrl+K, skróty klawiszowe (F1), test warunków na żywo, podpowiedzi brakujących pól, przeciąganie klocków, cofanie usunięcia, podgląd szablonów, motywy i gęstość.
- **Integracje:** `OpenRoutine.exe --run "Rutyna"`, `OpenRoutine.exe --event nazwa --extra dane` oraz lokalny serwer `http://127.0.0.1:8765/event/nazwa?token=…` (tylko ten komputer).

Budowanie (Node 22, Rust, WebView2): `cd windows && npm ci && npx tauri build`. W repozytorium robi to GitHub Actions po wypchnięciu tagu.

## Uprawnienia

Każde jest potrzebne tylko wtedy, gdy używasz klocka, który go wymaga: powiadomienia, dokładne alarmy, praca w tle (usługa nasłuchu ze stałym powiadomieniem – działa tylko, gdy któraś rutyna jej potrzebuje), dostęp do powiadomień, Nie przeszkadzać, ustawienia systemu (jasność), wyświetlanie nad aplikacjami (otwieranie ekranów z tła – bez niego rutyna pokaże powiadomienie do dotknięcia), SMS. Pliki są dostępne wyłącznie w folderach wskazanych przez użytkownika.

## Budowanie

```bash
gradle :app:assembleDebug
```

JDK 17 i Android SDK (compileSdk 36). Wydanie buduje GitHub Actions **tylko po wypchnięciu tagu** `vX.Y.Z` zgodnego z plikiem `VERSION`:

```bash
git tag v1.0.0 && git push origin v1.0.0
```

Podpis z sekretów `SIGNING_KEYSTORE_BASE64`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`, `SIGNING_KEY_PASSWORD` (bez nich – klucz debug).

### Struktura
- `model/` – rutyny, katalog klocków, szablony, zapis JSON, czyste funkcje (wzorce, godziny, zmienne).
- `engine/` – silnik, warunki, akcje, alarmy, usługa nasłuchu, odbiorniki (start, SMS, integracje, powiadomienia), pliki SAF.
- `ui/` – ekrany Compose w stylu OpenPDF.
- `docs/` – strona projektu.

---

Pomysł i wykonanie: **Adam Rędzikowski** · [redzikowski.com](https://redzikowski.com) · [☕ Postaw kawę](https://buycoffee.to/adamredzikowski) · [PayPal](https://paypal.me/AdamRedzikowski)

## Plakaty

<!-- posters:start -->
<p align="center">
  <img src="docs/posters/android.png" alt="OpenRoutine – Android" width="400">
  <img src="docs/posters/windows.png" alt="OpenRoutine – Windows" width="400">
</p>

<p align="center"><a href="https://redzikowski.com/portfolio/openroutine">redzikowski.com/portfolio/openroutine</a></p>
<!-- posters:end -->
