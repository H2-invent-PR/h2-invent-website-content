# Inhalte für h2-invent.com

Dieses Repo enthält nur Inhalte als Markdown. Gestaltung, Code und Container liegen im Builder-Repo.
Nach jedem Merge nach `main` wird die Website automatisch neu gebaut.

## Ordner

| Ordner | Inhalt | Adresse |
|---|---|---|
| `blog/<slug>/index.md` | News, Releases, Fachbeiträge | `/blog/<slug>/` |
| `tutorials/<slug>/index.md` | Anleitungen | `/tutorials/<slug>/` |
| `temp/<name>/index.md` | Impressum, Datenschutz, Aktionsseiten | Feld `url` |
| `protect/<gruppe>/pages/<slug>/index.md` | Bereich nur für eine Keycloak-Gruppe | `/protect/<gruppe>/…` |
| `protect/<gruppe>/files/` | Downloads für diese Gruppe | `/protect/<gruppe>/files/…` |

Slugs und Ordner in kebab-case (`a-z`, `0-9`, `-`). Bilder liegen neben der `index.md`
und werden als `./bild.jpg` eingebunden. Externe Bilder sind nicht erlaubt.

## Frontmatter

```yaml
---
title: "Meetling 1.5: Transkription"
description: "140 bis 160 Zeichen, erscheint in Suchergebnissen und auf den Karten der Startseite …"
date: 2026-09-08          # JJJJ-MM-TT
updated: 2026-09-10       # optional
category: Meetling        # optional, kurz
tags: [meetling, release] # optional, kebab-case
image: ./header.jpg       # optional, Titelbild
imageAlt: "Beschreibung des Bildes"  # Pflicht, wenn image gesetzt ist
author: "Vorname Nachname" # optional
related: [blog/meetling-1-4]  # optional, "Weiterlesen"
---
```

Zusätzlich:

- `temp`: `url: /impressum` (Pflicht), `footer: true`, `nav: true`, `expires: 2026-12-31` (danach wird die Seite nicht mehr gebaut)
- `protect`: `robots: noindex` (Pflicht)

Unbekannte Felder, eine falsche Länge der `description`, fehlende Bilder oder Alt-Texte
lassen den Build mit Datei und Feld abbrechen. Die Prüfung läuft bei jedem Pull Request.

## Ablauf

1. Branch anlegen, Inhalt ändern, Pull Request öffnen.
2. Die Prüfung „Inhalte prüfen“ baut die Website testweise.
3. Nach Review und Merge baut das Builder-Repo ein neues Image.

## Einrichtung (einmalig)

| Typ | Name | Wert |
|---|---|---|
| Variable | `BUILDER_REPO` | `H2-invent-PR/h2-invent-website-builder` |
| Secret | `BUILDER_REPO_TOKEN` | Fine-grained Token, nur Builder-Repo, „Contents: read“ |
| Secret | `BUILDER_DISPATCH_TOKEN` | Fine-grained Token, nur Builder-Repo, „Contents: write“ (für repository_dispatch) |

Die Tokens müssen für den Resource owner `H2-invent-PR` erstellt sein. Tokens von vor dem Umzug am 2026-12-14 (Owner `holzi1005`) gelten nicht mehr.

Keine Zugangsdaten oder personenbezogenen Daten in Markdown-Dateien ablegen.
