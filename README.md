# Agenturkundenportal Feedback – WordPress-Plugin

Verbindet eine WordPress-Website mit dem [Agenturkundenportal](https://app.agenturkundenportal.de):
Kunden kommentieren die echte Seite im Portal in Handy-, Tablet- und Desktop-Breite.

Dieses Repository enthält nur die **Releases** (Auslieferung und Updates). Entwickelt wird
das Plugin im Portal-Repository der Motion Media GmbH.

## Installation

1. Neueste Version herunterladen:
   [agenturkundenportal-feedback.zip](https://github.com/motion-media-de/agenturkundenportal-feedback-plugin/releases/latest/download/agenturkundenportal-feedback.zip)
2. WordPress: *Plugins → Neues Plugin hinzufügen → Plugin hochladen*, ZIP wählen, installieren, aktivieren.
3. Seiten-Cache leeren und unter *Einstellungen → Agenturkundenportal Feedback* „Verbindung testen“.

Updates erscheinen automatisch in den WordPress-Aktualisierungen.
Nach der Freigabe den Feedback-Modus ausschalten oder das Plugin deaktivieren.

## Was das Plugin tut

- erlaubt das Einbetten der Website nur der Website selbst und dem Portal
  (`Content-Security-Policy: frame-ancestors`),
- blendet im Portal-Rahmen die Adminleiste aus,
- meldet dem Portal Unterseite, Scrollposition und Klicks im Modus „Kommentieren“.

Außerhalb des Portals ändert es nichts an der Website.

Lizenz: GPL-2.0-or-later · © Motion Media GmbH
