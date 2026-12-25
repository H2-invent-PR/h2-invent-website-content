# Inhalte für h2-invent.com

Dieses Repo enthält Inhalte als Markdown und PDFs. Gestaltung, Code und Container liegen im Builder-Repo.
Nach jedem Merge nach `main` wird die Website automatisch neu gebaut.

## Ordner

| Ordner | Inhalt | Adresse |
|---|---|---|
| `blog/<slug>/index.md` | News, Releases, Fachbeiträge | `/blog/<slug>/` |
| `tutorials/<slug>/index.md` | Anleitungen | `/tutorials/<slug>/` |
| `temp/<name>/index.md` | Impressum, Datenschutz, Aktionsseiten | Feld `url` |
| `protect/<gruppe>/pages/<slug>/index.md` | Bereich nur für eine Keycloak-Gruppe | `/protect/<gruppe>/…` |
| `protect/<gruppe>/files/` | Downloads für diese Gruppe | `/protect/<gruppe>/files/…` |
| `forms/<id>.yaml` | Formulare, einbindbar in jede Seite | siehe [FORMULARE.md](FORMULARE.md) |

Slugs und Ordner in kebab-case (`a-z`, `0-9`, `-`). Bilder liegen neben der `index.md`
und werden als `./bild.jpg` eingebunden. Externe Bilder sind nicht erlaubt.

PDFs liegen ebenfalls neben der `index.md` und werden beim Build nach `/media/<datei>` kopiert.
Links auf PDFs verwenden `/media/<datei>`. Dateinamen dürfen nur a-z, A-Z, 0-9, Punkt, Minus und Unterstrich
enthalten und müssen in den öffentlichen Bereichen eindeutig sein. Die maximale Dateigröße beträgt 50 MB.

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

## Formulare

Formulare werden in `forms/<id>.yaml` beschrieben und in einer Seite mit einem Block eingebunden:

````markdown
```form
id: theme
```
````

Zustellung per E-Mail oder Webhook. Anleitung mit allen Feldtypen: [FORMULARE.md](FORMULARE.md).

## Ablauf

1. Branch anlegen, Inhalt ändern, Pull Request öffnen.
2. Die Prüfung „Inhalte prüfen“ baut die Website testweise.
3. Nach Review und Merge baut das Builder-Repo ein neues Image.

## Einrichtung (einmalig)

| Typ | Name | Wert |
|---|---|---|
| Variable | `BUILDER_REPO` | z. B. `H2-invent/h2-invent-website-builder` |
| Secret | `BUILDER_REPO_TOKEN` | Fine-grained Token, nur Builder-Repo, „Contents: read“ |
| Secret | `BUILDER_DISPATCH_TOKEN` | Fine-grained Token, nur Builder-Repo, „Contents: write“ (für repository_dispatch) |

Keine Zugangsdaten oder personenbezogenen Daten in Markdown-Dateien ablegen.
