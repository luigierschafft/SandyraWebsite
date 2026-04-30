# CLAUDE.md — Wix-to-Claude Website Rebuilder

## Projektübersicht

Dieses Projekt baut eine bestehende Wix-Website automatisch nach.
Workflow: Puppeteer scrapt die Seite → Daten werden strukturiert → Claude generiert sauberen Code.

## Stack

- Node.js
- Puppeteer (Scraping)
- Claude API (Code-Generierung)

## Workflow

1. URL eingeben
2. Puppeteer lädt und scrapt die Seite
3. Texte, Layout und Assets extrahieren
4. JSON-Struktur erstellen
5. Claude generiert sauberen, modularen Code

## Ziel / Erfolgskriterien

- 90% visuelle Übereinstimmung mit der Original-Wix-Seite
- Sauberer, modularer Code ohne Wix-Abhängigkeiten

## Wichtige Hinweise

- Wix rendert Inhalte dynamisch — Puppeteer muss auf vollständiges Laden warten
- Assets (Bilder, Fonts) müssen separat heruntergeladen und ersetzt werden
- AI-Rekonstruktion kann bei komplexen Layouts ungenau sein — manuell nachbessern
