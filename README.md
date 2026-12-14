# Lunulanails – Nagelstudio Gleisdorf

Referenzprojekt: eine Webseite für das Nagelstudio von Diana.

Diana und ich kennen uns schon lange. Ich habe die Seite kostenlos als Referenzprojekt für sie gemacht, nach ihrer genauen Beschreibung und ihren Wünschen. Texte und Fotos von Diana benutze ich mit ihrem Einverständnis.

Live: https://lunula-nails.web.app

## Was die Seite zeigt

- Startseite mit Studiofoto und WhatsApp-Link
- Leistungen (Tabelle)
- Preise (können sich später ändern)
- Referenzen (sechs Bilder)
- Über mich
- Kontakt (WhatsApp und E-Mail)

## Technik

- Angular 17 (NgModule, TypeScript)
- Sass (`.sass`)
- Bootstrap 5 und Bootstrap Icons (per CDN)
- Firebase Hosting

## Starten

1. `npm install`
2. `ng serve`
3. Im Browser `http://localhost:4200` öffnen

## Wie diese Seite entstand

- Eine Seite mit Komponenten: navbar, home, services, price-list, references, about, contact.
- Das Menü springt mit Links (`href="#id"`) zu den Bereichen.
- Jedes Thema hat einen eigenen Branch, jede kleine Änderung einen eigenen Commit.
- Änderungen kommen nur mit einem Pull Request in den Branch `main`. Auf `main` arbeite ich nicht direkt.
- Deploy nur von `main`: `ng build` und `firebase deploy --only hosting`.
- Ich benutze nur Techniken aus meinem Frontend-Kurs. Neue Dinge habe ich vorher abgesprochen.
- Der Verlauf steht in den Commits und in den Pull Requests.

## Teamarbeit üben

Ich habe dieses Projekt zu Hause gemacht, aber so aufgebaut wie in einem Team. So zeige ich, dass ich den Ablauf kenne und sorgfältig arbeite.

- **Branches:** Für jedes Thema gibt es einen eigenen Branch (zum Beispiel `navbar`, `references`, `price-list`). So bleibt `main` immer stabil.
- **Commits:** Jede kleine Änderung ist ein eigener Commit mit einer kurzen, einfachen Nachricht.
- **Pull Requests:** Jede Änderung geht über einen Pull Request. Ich schreibe einen Titel und eine kurze Beschreibung und schaue die Änderungen im Tab "Files changed" an.
- **Merge:** Erst nach der Kontrolle kommt der Branch in `main`. Auf `main` arbeite ich nie direkt.
- **Kontrolle:** Vor jedem Commit prüfe ich den Branch (`git status`) und die Änderungen (`git diff`). Die Seite schaue ich im Browser an (`ng serve`).
- **Veröffentlichen:** Ich veröffentliche nur von `main`, nach `ng build`.
- **Zusammenarbeit:** Diana ist als Collaborator im Repository eingetragen. So ist das Projekt für Teamarbeit vorbereitet.

Ich lerne noch viel und es gibt noch Vieles zu verbessern. Ich versuche aber, jeden Tag ordentlich und genau zu arbeiten. Die einzelnen Schritte kann man in den Commits und in den Pull Requests nachlesen.

## Wo ich KI genutzt habe

- Bilder: Die KI hat die Bilder zugeschnitten, verkleinert und mit dem Logo versehen.
- Preise: Die KI hat Dianas handgeschriebene Preisnotiz gelesen. Diana und ich haben die Werte geprüft.
- WhatsApp-Link: Die Idee war von mir, die Adresse `wa.me` hat die KI vorgeschlagen.
- Code und Texte: Die KI hat Vorschläge gemacht (ganze Dateien, Pull-Request-Texte, Commit-Nachrichten). Ich habe alles eingefügt, im Browser geprüft, mit `git diff` kontrolliert und selbst committet, gepusht und gemergt.
- Layout, Farben, Reihenfolge und die Entscheidungen, was auf die Seite kommt, kommen von mir.
- Texte und Fotos sind von Diana.

## Verlauf

Alle Änderungen stehen in den Pull Requests:
https://github.com/richard-fullstack-dev/lunulanails/pulls?q=is%3Apr+is%3Aclosed

Das Bild zeigt den Anfang des Verlaufs in VS Code (Pull Requests 1 bis 12):

![Git-Verlauf in VS Code](docs/git-graph.png)