# QR-Code-Generator

Schlanker QR-Code-Generator für den eigenen Webspace. Er läuft komplett im Browser und braucht weder PHP noch Datenbank oder Installation.

## Funktionen

- QR-Codes für Link, Text, WLAN, Kontakt (vCard), E-Mail und Telefon
- Farben, Quadrate oder Punkte, Rand und transparenter Hintergrund
- Eigenes Logo in der Mitte
- Einstellbare Fehlerkorrektur
- Download als PNG (bis 2048 × 2048 px) oder SVG
- Warnung bei zu wenig Kontrast oder sehr viel Inhalt

## Datenschutz

Eingaben und Logos werden nur im Browser verarbeitet und nicht übertragen. Die Seite setzt keine Cookies, enthält kein Tracking und lädt nichts von fremden Servern.

## Installation

1. `index.html`, `impressum.html` und `datenschutz.html` herunterladen.
2. Eigene Texte in `impressum.html` und `datenschutz.html` einfügen (siehe unten).
3. Alle drei Dateien in denselben Ordner auf dem Webspace laden, z. B. `/qr/`.
4. `https://deine-domain.de/qr/` aufrufen.

Zum Ausprobieren reicht es, `index.html` lokal im Browser zu öffnen.

## Impressum und Datenschutzerklärung

Beide Seiten sind leere Vorlagen ohne Rechtstexte. Füge deinen Text an der Stelle ein, die im Quelltext mit einem Kommentar markiert ist:

```html
<h2>Überschrift</h2>
<p>Dein Text</p>
```

Welche Angaben nötig sind, hängt vom Betreiber, vom Hoster und vom Einsatz der Seite ab. Dafür ist jeder Betreiber selbst verantwortlich.

## Anpassen

Die Farben stehen als CSS-Variablen am Anfang jeder Datei im Block `:root`:

```css
--bg: #e9eeea;     /* Seitenhintergrund */
--panel: #fff;     /* Flächen */
--ink: #14231d;    /* Text */
--accent: #0b6b4b; /* Buttons und Links */
```

Damit alle Seiten gleich aussehen, ändere die Werte in allen drei Dateien.

## Hinweise

- Die QR-Codes sind statisch: Sie laufen nicht ab, ihr Inhalt lässt sich nachträglich aber nicht ändern.
- Teste jeden Code vor dem Drucken mit dem Handy, besonders mit Logo oder viel Inhalt.

## Verwendete Bibliothek

[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 von Kazuhiko Arase, MIT-Lizenz. Die Bibliothek ist in `index.html` eingebettet, der Lizenztext steht dort im Quelltext und muss erhalten bleiben.

QR Code ist eine eingetragene Marke der DENSO WAVE INCORPORATED.
