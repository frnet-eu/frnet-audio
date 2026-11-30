
# FRNET Audio

**English | [Polski](#wersja-polska)**

![Version](https://img.shields.io/badge/version-1.0.0-orange)
![License](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-blue)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20PL-green)
![Syntax checks](https://github.com/frnet-eu/frnet-audio/actions/workflows/tests.yml/badge.svg)

**AI-powered audio narration for WordPress.**

FRNET Audio is a free WordPress plugin that converts published articles into natural-sounding MP3 audio using artificial intelligence and the ElevenLabs API.

Give your readers the ability to listen to articles instead of reading them, improving content accessibility and user experience.

Developed by [FRNET.eu](https://frnet.eu/).

## Features

- AI-powered text-to-speech using ElevenLabs.
- High-quality MP3 audio generation.
- Background processing using WP-Cron.
- Voice selection and voice previews.
- Integrated audio player.
- Playback speed controls.
- MP3 downloads.
- Automatic audio generation.
- Automatic audio duration calculation.
- LiteSpeed Cache integration.
- Customizable player colors.
- Optional "Powered by frnet.eu" credit.
- English and Polish translations.
- Automatic language selection based on WordPress settings.

## Requirements

- WordPress.
- PHP 7.4 or newer.
- PHP mbstring extension.
- Operational WP-Cron.
- ElevenLabs account and API key.
- Write access to the WordPress uploads directory.

## Installation

1. Download the plugin package from GitHub Releases when available.
2. Open Plugins → Add New → Upload Plugin in WordPress.
3. Upload the ZIP package and activate FRNET Audio.
4. Open Settings → FRNET Audio.
5. Enter your ElevenLabs API key.
6. Select your preferred voice and model.
7. Save your settings.
8. Generate audio for a published, non-password-protected post.

## ElevenLabs API permissions

The API key should have the following permissions:

| Permission | Access |
|---|---|
| Text to Speech | Access |
| Voices | Read |
| Models | Access |

Full account access is not required.

Create your API key at [ElevenLabs](https://elevenlabs.io/app/settings/api-keys).

## Privacy and costs

FRNET Audio is free and open-source software. An ElevenLabs account is required to generate audio. Generation may consume paid ElevenLabs credits.

ElevenLabs receives the API key for authentication, voice and model settings, and article or test text. Voice previews may contact external hosts.

Generated MP3 files are stored locally in the WordPress uploads directory and are publicly accessible.

The plugin removes locally generated recordings when a post becomes non-public or is deleted. External caches and previously downloaded copies cannot be recalled.

Do not generate confidential content.

Automatic generation and author credit are disabled by default on new installations.

- [ElevenLabs Terms of Service](https://elevenlabs.io/terms-of-use)
- [ElevenLabs Privacy Policy](https://elevenlabs.io/privacy-policy)

## Changelog

### 1.0.0

- Initial public release.
- English and Polish interface.
- Improved security and file lifecycle management.
- Background generation and concurrency protection.
- Improved ElevenLabs API error handling.
- WordPress coding standards improvements.
- Optimized audio player asset loading.
- LiteSpeed Cache integration.

## Project status

Version 1.0.0 is prepared for public distribution. Final release validation and WordPress.org submission are pending.

Do not install the public and private editions on the same WordPress website.

## Support and development

- [Official website](https://frnet.eu/)
- [GitHub Issues](https://github.com/frnet-eu/frnet-audio/issues)
- [GitHub Releases](https://github.com/frnet-eu/frnet-audio/releases)

## License

GPL-2.0-or-later.

Copyright 2026 FRNET.eu.

---

# Wersja polska

**[English](#frnet-audio) | Polski**

**Inteligentne udźwiękowienie artykułów WordPress.**

FRNET Audio to bezpłatna wtyczka do WordPressa, która przekształca opublikowane artykuły w naturalnie brzmiące nagrania MP3 przy wykorzystaniu sztucznej inteligencji oraz API ElevenLabs.

Wtyczka umożliwia użytkownikom odsłuchiwanie artykułów zamiast ich czytania, zwiększając dostępność treści oraz komfort korzystania ze strony internetowej.

Projekt opracowany przez [FRNET.eu](https://frnet.eu/).

## Funkcjonalności

- Synteza mowy wykorzystująca sztuczną inteligencję ElevenLabs.
- Generowanie wysokiej jakości nagrań MP3.
- Generowanie nagrań w tle za pomocą WP-Cron.
- Wybór głosów i odsłuchiwanie próbek.
- Zintegrowany odtwarzacz audio.
- Regulacja prędkości odtwarzania.
- Pobieranie plików MP3.
- Automatyczne generowanie nagrań.
- Automatyczne obliczanie długości nagrania.
- Integracja z LiteSpeed Cache.
- Personalizacja kolorystyki odtwarzacza.
- Opcjonalne oznaczenie „Powered by frnet.eu”.
- Interfejs w języku polskim i angielskim.
- Automatyczne dopasowanie języka do ustawień WordPressa.

## Wymagania techniczne

- WordPress.
- PHP 7.4 lub nowszy.
- Rozszerzenie PHP mbstring.
- Prawidłowo działający WP-Cron.
- Konto ElevenLabs oraz klucz API.
- Uprawnienia do zapisu w katalogu uploads WordPressa.

## Instalacja

1. Pobierz pakiet instalacyjny z GitHub Releases, gdy będzie dostępny.
2. Przejdź do Wtyczki → Dodaj nową → Wyślij wtyczkę na serwer.
3. Prześlij archiwum ZIP i aktywuj FRNET Audio.
4. Przejdź do Ustawienia → FRNET Audio.
5. Wprowadź klucz API ElevenLabs.
6. Wybierz preferowany głos i model.
7. Zapisz ustawienia.
8. Wygeneruj nagranie dla opublikowanego wpisu, który nie jest zabezpieczony hasłem.

## Wymagane uprawnienia API ElevenLabs

Klucz API powinien posiadać następujące uprawnienia:

| Uprawnienie | Dostęp |
|---|---|
| Text to Speech | Access |
| Voices | Read |
| Models | Access |

Nie jest wymagany pełny dostęp do konta ElevenLabs.

Klucz API można utworzyć w panelu [ElevenLabs](https://elevenlabs.io/app/settings/api-keys).

## Prywatność i koszty

FRNET Audio jest bezpłatnym oprogramowaniem open source. Do generowania nagrań wymagane jest konto ElevenLabs. Generowanie audio może wykorzystywać płatne kredyty tej usługi.

ElevenLabs otrzymuje klucz API w celu uwierzytelnienia, ustawienia głosu i modelu oraz treść artykułu lub tekstu testowego. Odsłuchiwanie próbek głosów może wymagać połączenia z zewnętrznymi serwerami.

Wygenerowane pliki MP3 są przechowywane lokalnie w katalogu uploads WordPressa i są publicznie dostępne.

Wtyczka usuwa lokalnie wygenerowane nagrania po zmianie widoczności wpisu na niepubliczną lub jego usunięciu. Nie ma możliwości wycofania kopii zapisanych w zewnętrznych systemach cache ani plików pobranych wcześniej przez użytkowników.

Nie należy generować nagrań zawierających poufne informacje.

Automatyczne generowanie nagrań oraz oznaczenie autora wtyczki są domyślnie wyłączone w nowych instalacjach.

- [Regulamin ElevenLabs](https://elevenlabs.io/terms-of-use)
- [Polityka prywatności ElevenLabs](https://elevenlabs.io/privacy-policy)

## Historia zmian

### 1.0.0

- Pierwsze wydanie publiczne.
- Polski i angielski interfejs.
- Udoskonalone zabezpieczenia i zarządzanie plikami.
- Generowanie w tle i zabezpieczenie procesów współbieżnych.
- Ulepszona obsługa błędów API ElevenLabs.
- Poprawki zgodności ze standardami WordPressa.
- Optymalizacja ładowania zasobów odtwarzacza.
- Integracja z LiteSpeed Cache.

## Status projektu

Wersja 1.0.0 została przygotowana do publicznej dystrybucji. Trwa końcowa weryfikacja przed zgłoszeniem do oficjalnego katalogu WordPress.org.

Nie należy instalować wersji publicznej i prywatnej wtyczki jednocześnie na tej samej stronie WordPress.

## Wsparcie i rozwój

- [Oficjalna strona projektu](https://frnet.eu/)
- [Zgłaszanie błędów i propozycji](https://github.com/frnet-eu/frnet-audio/issues)
- [Wydania wtyczki](https://github.com/frnet-eu/frnet-audio/releases)

## Licencja

GPL-2.0-or-later.

Copyright 2026 FRNET.eu.
