# WhisperApp

Diktieren auf dem Mac: Whisper sitzt in der Menüleiste und fügt deine gesprochenen Worte ins aktive Textfeld ein.

[Whisper 1.4.0 herunterladen](https://github.com/Swifty-Chris/whisper-releases/releases/download/v1.4.0/Whisper-1.4.0.dmg)

## Installation

1. Das DMG öffnen und Whisper in „Programme“ ziehen.
2. Whisper aus „Programme“ starten. Die bebilderte Anleitung erklärt Mikrofon, Einfüge-Freigabe und den eigenen OpenRouter-Schlüssel.
3. In ein Textfeld klicken, Fn + Control halten, sprechen und loslassen. Der fertige Text wird als Block eingefügt.

Die Startanleitung lässt sich über „Beim Start anzeigen“ ausschalten. Unter **Mikrofon → Einstellungen → Anpassen → Start & Anleitung** kannst du sie jederzeit öffnen und die Startanzeige wieder einschalten.

**Voraussetzungen:** macOS 14 oder neuer, Intel oder Apple Silicon, eigener OpenRouter-Zugang. App und DMG sind mit Developer ID signiert und von Apple notarisiert.

Whisper Turbo übernimmt reine Transkription; Gemini ist auswählbar und verarbeitet Plus sowie eigene Stile mit Prompt. Die Modellwahl und Einfügeart stehen unter Einstellungen → Anpassen. Den letzten Text kopierst du mit Control + Option + C oder über den ersten Punkt im Menü, ältere Texte über den Verlauf.

Bestehende Nutzer können im App-Menü „Auf Updates prüfen…“ wählen. Die App verwendet `appcast.xml` für Updates und `model-policy.json` für aktuelle Modell-Empfehlungen. Der Quellcode liegt in einem separaten privaten Repository.
