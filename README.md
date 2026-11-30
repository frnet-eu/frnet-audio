
# FRNET Audio – AI Text to Speech

**English | [Polski](#wersja-polska)**

![Version](https://img.shields.io/badge/version-1.0.0-orange)
![License](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-blue)
![Syntax checks](https://github.com/frnet-eu/frnet-audio/actions/workflows/tests.yml/badge.svg)

WordPress plugin for MP3 narration of published posts using your own ElevenLabs account. Includes background generation, voice previews, playback speed, downloads and optional author credit. English and Polish interface.

## Features

- AI text-to-speech with ElevenLabs.
- MP3 generation in the background using WP-Cron.
- Voice selection and previews.
- Integrated audio player, playback speed controls and MP3 downloads.
- Automatic generation and duration calculation.
- Customizable player colors and LiteSpeed Cache integration.
- Optional author credit and English/Polish translations.

## Installation

Upload the plugin ZIP, activate it, open Settings → FRNET Audio, enter your API key and voice ID, and save. Generate audio from a published, non-password-protected post. Requires PHP 7.4+, mbstring and working WP-Cron. Enable Text to Speech access and Voices: Read on your API key.

## Privacy and costs

ElevenLabs receives authentication credentials, voice/model settings and article or test text. Voice previews may contact external hosts. Generation may consume paid credits. MP3 files are public; local recordings are removed when posts become non-public or are deleted, but external caches and downloaded copies cannot be recalled. Do not generate confidential content. Automatic generation and author credit default to off.

[Terms](https://elevenlabs.io/terms-of-use) | [Privacy](https://elevenlabs.io/privacy-policy)

## Status and license

Version 1.0.0 is available on [GitHub Releases](https://github.com/frnet-eu/frnet-audio/releases). Submitted to WordPress.org on November 30, 2026; review pending. Do not install alongside the private edition. GPL-2.0-or-later. Developed by [FRNET.eu](https://frnet.eu/).

# Wersja polska

**[English](#frnet-audio--ai-text-to-speech) | Polski**

Wtyczka WordPress generująca nagrania MP3 z opublikowanych wpisów przy użyciu własnego konta ElevenLabs. Oferuje generowanie w tle, próbki głosów, regulację prędkości, pobieranie MP3 oraz opcjonalne oznaczenie autora. Interfejs polski i angielski.

## Funkcjonalności

- Synteza mowy AI z ElevenLabs.
- Generowanie MP3 w tle za pomocą WP-Cron.
- Wybór głosów i odsłuchiwanie próbek.
- Odtwarzacz audio, regulacja prędkości i pobieranie MP3.
- Automatyczne generowanie i obliczanie długości nagrania.
- Personalizacja kolorystyki i integracja z LiteSpeed Cache.
- Opcjonalne oznaczenie autora oraz tłumaczenia PL/EN.

## Instalacja

Zainstaluj pakiet ZIP, aktywuj wtyczkę, przejdź do Ustawienia → FRNET Audio, podaj klucz API i identyfikator głosu, a następnie zapisz ustawienia. Generuj audio z publicznego wpisu bez hasła. Wymagane PHP 7.4+, mbstring i działający WP-Cron. Klucz API musi mieć dostęp Text to Speech oraz Voices: Read.

## Prywatność i koszty

ElevenLabs otrzymuje dane uwierzytelniające, ustawienia głosu i modelu oraz tekst artykułu lub próbki. Próbki głosów mogą korzystać z zewnętrznych serwerów. Generowanie może zużywać płatne kredyty. Pliki MP3 są publiczne; lokalne nagrania są usuwane po zmianie widoczności wpisu na niepubliczną lub jego usunięciu, ale kopii zewnętrznych nie można wycofać. Nie generuj poufnych treści. Automatyczne generowanie i oznaczenie autora są domyślnie wyłączone.

[Regulamin](https://elevenlabs.io/terms-of-use) | [Prywatność](https://elevenlabs.io/privacy-policy)

## Status i licencja

Wersja 1.0.0 jest dostępna w [GitHub Releases](https://github.com/frnet-eu/frnet-audio/releases). Zgłoszona do WordPress.org 30 listopada 2026 r.; oczekuje na weryfikację. Nie instaluj razem z edycją prywatną. GPL-2.0-or-later. Projekt: [FRNET.eu](https://frnet.eu/).
