# Changelog

## 1.0.1
- Address WordPress.org review feedback: prefixes, text domain, optional branding and documentation.
- Remove bundled translation catalogs in favor of community translations.

## 1.0.0
- Prepare first public release.
- Improve localized ElevenLabs permission and authentication messages.
- Document required API permissions.

## 1.0.0-beta.4
- Align plugin metadata and address Plugin Check findings.
- Document native stream and LiteSpeed integration exceptions.

## 1.0.0-beta.2
- Recheck post visibility after synthesis and before attachment creation.
- Handle scheduling failures and redact API keys in transport errors.
- Add an option to remove the saved API key.
- Remove failed final MP3 on attachment insertion failure.

## 1.0.0-beta.1
- English default and Polish gettext catalog.
- Localized admin and player messages; preserved existing job state values.


## 1.0.0 development preview
- Based on private edition 1.2.4.
- Added public documentation and GPL license.
- Made frontend author credit opt-in.
- Restricted new synthesis to published posts without passwords.
- Disabled HTTP redirects for authenticated ElevenLabs requests.
- Added syntax-check workflow.


### 1.0.0-beta.3
- Revoke locally generated recordings when a post becomes non-public or is deleted; external caches and copies cannot be recalled.
- Clean failed and cancelled jobs; serialize workers using filesystem locks.
- Limit player assets to relevant pages.
