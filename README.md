# QualityLock-for-Twitch
Why I built QualityLock for Twitch

For years, Twitch remembered my manually selected video quality (like 480p) across tabs and sessions. Recently, in the last few days, that behavior changed: every time I opened a new stream or tab, Twitch aggressively defaulted back to "Auto" and forced the highest possible resolution, from 720p all the way up to 2K. On a slower internet connection, that meant constant buffering instead of just watching a stream in peace, along with annoying extra clicks every time I opened a stream or Twitch unloaded/reloaded a tab due to inactivity.

On Firefox, I simply could not find any dedicated, lightweight quality-selector add-on for this behavior, and existing tools like the otherwise great Previews extension locked this specific functionality behind a subscription.

Inspired by how Karsten's "AutoHD" extension on Chrome works under the hood (which, despite its name, actually lets you choose any quality level rather than just HD), I built QualityLock for Twitch from scratch with the help of Gemini and Claude for Firefox so you can lock in whatever resolution fits your connection, whether that's 480p to save bandwidth or 1080p/Source for maximum sharpness.

Features
• Choose your preferred resolution once (Source, 1080p, 720p, 480p, 360p, or Auto)
• Automatically applies your selection when opening a stream or switching channels
• Instant update when changing the setting in the popup
• Lightweight, minimal permissions (storage and twitch.tv only), and zero data collection

Transparency & AI Disclaimer
This extension was brainstormed, written, and refined in collaboration with Gemini and Claude.
It is an unofficial community tool and is not affiliated with, endorsed, or sponsored by Twitch.

Mainly, this is just a personal extension I wanted to make for a problem that appeared out of nowhere. I decided to share it here so that others experiencing the same issue can save themselves the headache.
