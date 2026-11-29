# ClipGrabber

ClipGrabber ist eine kostenlose Mac-App für die Menüleiste. Link kopieren – ClipGrabber erkennt
ihn und lädt das Video, die Musik oder die Bilder dahinter. Dazu kommen ein Musik-Player,
Internetradio und vieles mehr.

## Was ClipGrabber kann

- **Videos laden** von YouTube, Vimeo, den Mediatheken (arte, ZDF, ARD …), sozialen Netzwerken
  und vielen weiteren Seiten – in der Qualität deiner Wahl, auf Wunsch mit Untertiteln und Kapiteln
- **Musik laden** als Audiodatei, mit Titel, Interpret und Cover
- **Bilder laden** von Bildhostern und ganzen Galerie-Seiten
- **Downloads steuern:** pausieren, fortsetzen, umbenennen, abbrechen – die Warteschlange
  übersteht auch einen Neustart
- **Musik-Player** mit Bibliothek, Suche, Warteschlange und passendem Musikvideo
- **Internetradio** mit tausenden Sendern, Favoriten und Titelanzeige
- **Karaoke und Transkription:** Liedtexte und Untertitel automatisch erzeugen (optional)
- **Video-Studio** zum Ansehen und Ordnen deiner Videos
- **Nachrichten** aus frei verfügbaren Quellen in Deutschland, Europa und den USA

## Voraussetzungen

- macOS 14 (Sonoma) oder neuer
- Mac mit Apple-Chip **oder** Intel-Prozessor

## Installation

1. Unter [**Releases**](../../releases/latest) die Datei `ClipGrabber_<Version>.dmg` laden.
2. Die DMG öffnen und **ClipGrabber** doppelklicken.
3. ClipGrabber bietet an, sich selbst in den Programme-Ordner zu bewegen — bestätigen.

Die App ist von Apple beglaubigt; es erscheint keine Warnung. Alle benötigten Werkzeuge
(yt-dlp, ffmpeg, 7-Zip, fpcalc) sind enthalten. Homebrew oder das Terminal braucht es nicht.

ClipGrabber läuft in der Menüleiste (oben rechts). Ein Dock-Symbol gibt es nicht.

## Updates

ClipGrabber sucht alle paar Stunden selbst nach einer neuen Version. Sie wird geladen,
gegen Prüfsumme und Signatur geprüft und eingespielt, sobald gerade nichts lädt oder spielt.
Danach startet die App neu und zeigt, was neu ist. Einstellungen › Updates zeigt den Stand
und erlaubt eine Prüfung von Hand.

## Liedtexte und Transkription (optional)

Für Karaoke und Transkription lädt ClipGrabber beim ersten Gebrauch ein Spracherkennungs-Modell
(rund 1 GB). Gefragt wird vorher. Diese Funktion braucht einen Mac mit Apple-Chip.

## Prüfsummen

Zu jeder Version gehört `SHA256SUMS.txt`. Prüfen im Terminal:

```sh
shasum -a 256 -c SHA256SUMS.txt
```

## Lizenzen

ClipGrabber enthält freie Software anderer Projekte, siehe [Drittanbieter-Lizenzen.txt](Drittanbieter-Lizenzen.txt).
Den Quellcode der mitgelieferten ffmpeg-Version findest du bei jeder Version unter den Release-Dateien.

---

Herausgeber: Szarvasy UG
