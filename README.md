# FRNET Audio

**Development preview — not a production release.**

FRNET Audio is a WordPress plugin that generates MP3 narration of published posts using your own ElevenLabs account. It includes background generation, voice previews, playback speed controls, MP3 downloads and optional author credit.

## Installation

Download a packaged release when available, or place this repository's plugin files in `wp-content/plugins/frnet-audio/`. Activate FRNET Audio, open Settings → FRNET Audio, enter your API key and voice ID, and save. Open a published, non-password-protected post and start generation. WP-Cron must be operational. PHP 7.4+ with mbstring is required. The interface defaults to English and includes Polish translations.

## Privacy and costs

ElevenLabs receives the API key for authentication, voice/model settings and article text or test text. Voice previews can contact external hosts. Generation may consume paid credits. MP3 files in WordPress uploads are publicly accessible, even if a post is later made private; remove the files separately if necessary. Do not generate confidential content. Automatic generation and author credit are off by default on new installations.

- [ElevenLabs terms](https://elevenlabs.io/terms-of-use)
- [ElevenLabs privacy policy](https://elevenlabs.io/privacy-policy)

## Development status

PHP and JavaScript syntax checks are not a substitute for WordPress integration tests. Plugin Check, concurrency and file lifecycle review remain outstanding. Do not install alongside the private edition on the same site.

## License

GPL-2.0-or-later. Developed by [FRNET.eu](https://frnet.eu/).


### 1.0.0-beta.3
- Revoke locally generated recordings when a post becomes non-public or is deleted; external caches and copies cannot be recalled.
- Clean failed and cancelled jobs; serialize workers using filesystem locks.
- Limit player assets to relevant pages.
