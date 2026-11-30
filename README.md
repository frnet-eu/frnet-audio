
# FRNET Audio

**English | [Polski](#wersja-polska)**

![Version](https://img.shields.io/badge/version-1.0.0--beta.3-orange)
![License](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-blue)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20PL-green)
![Syntax checks](https://github.com/frnet-eu/frnet-audio/actions/workflows/tests.yml/badge.svg)

**Development preview — not a production release.**

FRNET Audio is a WordPress plugin that generates MP3 narration of published posts using artificial intelligence and your own ElevenLabs account.

Developed by [FRNET.eu](https://frnet.eu/).

## Features

- AI-powered text-to-speech using ElevenLabs API.
- MP3 audio generation for WordPress posts.
- Background audio generation using WP-Cron.
- Voice previews.
- Integrated audio player.
- Playback speed controls.
- MP3 downloads.
- Optional automatic audio generation.
- Optional "Powered by frnet.eu" credit.
- English and Polish interface.
- Automatic language selection based on WordPress settings.

## Requirements

- WordPress.
- PHP 7.4 or newer.
- PHP mbstring extension.
- Operational WP-Cron.
- ElevenLabs account and API key.
- Write access to the WordPress uploads directory.

## Installation

1. Download a packaged release when available, or place the plugin files in `wp-content/plugins/frnet-audio/`.
2. Activate FRNET Audio in WordPress.
3. Open Settings → FRNET Audio.
4. Enter your ElevenLabs API key and voice ID.
5. Save your settings.
6. Open a published, non-password-protected post and start audio generation.

The interface defaults to English and includes Polish translations.

## Privacy and costs

ElevenLabs receives the API key for authentication, voice and model settings, and article or test text. Voice previews can contact external hosts.

Audio generation may consume paid ElevenLabs credits.

MP3 files stored in the WordPress uploads directory are publicly accessible. Since version 1.0.0-beta.3, the plugin removes locally generated recordings when a post becomes non-public or is deleted. External caches and previously downloaded copies cannot be recalled.

Do not generate confidential content.

Automatic generation and author credit are disabled by default on new installations.

- [ElevenLabs Terms of Service](https://elevenlabs.io/terms-of-use)
- [ElevenLabs Privacy Policy](https://elevenlabs.io/privacy-policy)

## Development status

FRNET Audio is currently under active development.

PHP and JavaScript syntax checks are not a substitute for WordPress integration tests. WordPress Plugin Check and further concurrency and file lifecycle verification remain outstanding.

Do not install the public and private editions on the same WordPress website.

## Changelog

### 1.0.0-beta.3

- Remove locally generated recordings when a post becomes non-public or is deleted.
- Clean up failed and cancelled generation jobs.
- Serialize workers using filesystem locks.
- Limit audio player assets to relevant pages.

## License

GPL-2.0-or-later.

Developed by [FRNET.eu](https://frnet.eu/).

---

# Wersja polska

**[English](#frnet-audio) | Polski**

**Wersja deweloperska — nie jest przeznaczona do środowisk produkcyjnych.**

FRNET Audio to wtyczka do WordPressa umożliwiająca automatyczne przekształcanie opublikowanych artykułów w nagrania MP3 przy wykorzystaniu sztucznej inteligencji oraz własnego konta ElevenLabs.

Wtyczka została opracowana przez [FRNET.eu](https://frnet.eu/).

## Funkcjonalności

- Synteza mowy wykorzystująca sztuczną inteligencję i API ElevenLabs.
- Generowanie nagrań MP3 z wpisów WordPressa.
- Generowanie nagrań w tle za pomocą WP-Cron.
- Odsłuchiwanie próbek głosów.
- Zintegrowany odtwarzacz audio.
- Regulacja prędkości odtwarzania.
- Możliwość pobierania plików MP3.
- Opcjonalne automatyczne generowanie nagrań.
- Opcjonalne oznaczenie „Powered by frnet.eu”.
- Interfejs w języku polskim i angielskim.
- Automatyczne dopasowanie języka do ustawień WordPressa.

## Wymagania techniczne

- WordPress.
- PHP w wersji 7.4 lub nowszej.
- Rozszerzenie PHP mbstring.
- Prawidłowo działający WP-Cron.
- Konto ElevenLabs oraz klucz API.
- Uprawnienia do zapisu w katalogu uploads WordPressa.

## Instalacja

1. Pobierz gotowy pakiet instalacyjny, jeśli jest dostępny, lub umieść pliki wtyczki w katalogu `wp-content/plugins/frnet-audio/`.
2. Aktywuj wtyczkę FRNET Audio w panelu WordPressa.
3. Przejdź do Ustawienia → FRNET Audio.
4. Wprowadź klucz API ElevenLabs oraz identyfikator głosu (Voice ID).
5. Zapisz ustawienia.
6. Otwórz opublikowany wpis, który nie jest zabezpieczony hasłem, i rozpocznij generowanie nagrania.

Domyślnym językiem interfejsu jest angielski. Wtyczka zawiera również polskie tłumaczenia.

## Prywatność i koszty

Usługa ElevenLabs otrzymuje klucz API w celu uwierzytelnienia, ustawienia głosu i modelu oraz treść artykułu lub tekstu testowego. Odsłuchiwanie próbek głosów może wymagać połączenia z zewnętrznymi serwerami.

Generowanie nagrań może powodować wykorzystanie płatnych kredytów ElevenLabs.

Pliki MP3 przechowywane w katalogu uploads WordPressa są publicznie dostępne. Od wersji 1.0.0-beta.3 wtyczka usuwa lokalnie wygenerowane nagrania po zmianie widoczności wpisu na niepubliczną lub jego usunięciu. Nie ma jednak możliwości wycofania kopii zapisanych w zewnętrznych systemach cache ani plików pobranych wcześniej przez użytkowników.

Nie należy generować nagrań zawierających poufne informacje.

Automatyczne generowanie nagrań oraz oznaczenie autora wtyczki są domyślnie wyłączone w nowych instalacjach.

- [Regulamin ElevenLabs](https://elevenlabs.io/terms-of-use)
- [Polityka prywatności ElevenLabs](https://elevenlabs.io/privacy-policy)

## Status projektu

FRNET Audio znajduje się obecnie w fazie aktywnego rozwoju.

Automatyczne testy składni PHP i JavaScript nie zastępują testów integracyjnych w środowisku WordPress. Weryfikacja za pomocą WordPress Plugin Check oraz dalsze testy współbieżności i zarządzania cyklem życia plików pozostają do wykonania.

Nie należy instalować wersji publicznej i prywatnej wtyczki jednocześnie na tej samej stronie internetowej.

## Historia zmian

### 1.0.0-beta.3

- Usuwanie lokalnie wygenerowanych nagrań po zmianie widoczności wpisu na niepubliczną lub jego usunięciu.
- Czyszczenie plików po nieudanych i anulowanych zadaniach generowania.
- Zabezpieczenie równoczesnych procesów generowania za pomocą blokad systemu plików.
- Ograniczenie ładowania zasobów odtwarzacza do odpowiednich podstron.

## Licencja

GPL-2.0-or-later.

Projekt i rozwój: [FRNET.eu](https://frnet.eu/).
