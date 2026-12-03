=== FRNET Audio – AI Text to Speech ===
Contributors: frneteu
Tested up to: 7.1
Tags: text to speech, audio, elevenlabs, accessibility
Requires PHP: 7.4
Stable tag: 1.0.1
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Generate MP3 narration of WordPress posts using your own ElevenLabs account.

== Description ==
FRNET Audio generates narration in the background using WP-Cron and adds an audio player to posts. It supports manual generation, optional automatic generation on first publication, voice selection, playback speed, and MP3 downloads. The interface defaults to English and supports WordPress community translations. Author credit is optional and disabled by default. Only published posts without password protection can be narrated.


== External Services ==

This plugin uses ElevenLabs for text-to-speech and voice selection. An ElevenLabs account and API key are required. Requests send the API key for authentication, selected voice and model, and, for synthesis, the post title and content (including neighboring text chunks where applicable) or test text. Voice previews may load audio from external URLs supplied by ElevenLabs. Synthesis may consume paid credits. Automatic generation is disabled by default. Generated MP3 files are publicly accessible in WordPress uploads. Local recordings are removed when a post becomes non-public or is deleted; external caches and downloaded copies cannot be recalled. Do not generate confidential content.

Service: https://elevenlabs.io/
Terms: https://elevenlabs.io/terms-of-use
Privacy: https://elevenlabs.io/privacy-policy

== Installation ==
1. Upload and activate the plugin ZIP.
2. Open Settings > FRNET Audio and enter your ElevenLabs API key and voice ID.
3. Save settings, then open a saved post and start generation in the FRNET Audio panel.
4. Ensure WP-Cron is operational.


== Frequently Asked Questions ==

= Which API permissions are required? =

Enable Text to Speech access and Voices: Read on your ElevenLabs API key. Keep unrelated permissions disabled. Never share your API key.

== Changelog ==

= 1.0.1 =
- Address review feedback: prefixes, text domain, optional branding and documentation.
- Use WordPress.org community translations instead of bundled catalogs.

= 1.0.0 =
- First public release candidate for submission.
- Clarify ElevenLabs authentication and permission errors.

= 1.0.0-beta.4 =
- Align plugin metadata and address Plugin Check findings.
- Preserve native streaming and locking with documented exceptions.

= 1.0.0-beta.3 =
- Revoke local recordings for non-public or deleted posts.
- Clean failed and cancelled jobs; serialize workers using filesystem locks.
- Limit player assets to relevant pages.
= 1.0.0-beta.2 =
- Recheck post visibility after synthesis and before attachment creation.
- Handle scheduling failures and redact API keys in transport errors.
- Add an option to remove the saved API key.
- Remove failed final MP3 on attachment insertion failure.

= 1.0.0-beta.1 =
* Added English and Polish interface localization.



