# Formulare erstellen und einbinden

Formulare bestehen aus zwei Teilen:

1. einer **Formular-Datei** `forms/<id>.yaml`: welche Felder es gibt, wie sie geprüft werden und wohin die Anfrage geht;
2. einer **Einbindung** in einer beliebigen Seite (`temp`, `blog`, `tutorials`, `protect`) mit einem ```` ```form ```` Block.

Absenden geht nur nach Anmeldung (Keycloak). Die E-Mail-Adresse der Person kommt aus der Anmeldung und ist damit
bestätigt. Beim Build wird jede Formular-Datei geprüft; Fehler brechen den Build mit Datei und Grund ab.

## Schnellstart

`forms/workshop.yaml`:

```yaml
title: Workshop-Anfrage
description: Fragen Sie einen Workshop zu Meetling an.
submitLabel: Anfrage senden
delivery:
  mail: vertrieb # Schlüssel, keine Adresse (siehe „Zustellung“)
sections:
  - title: Ihr Workshop
    fields:
      - { key: firma, label: Firma, type: text, required: true }
      - key: thema
        label: Thema
        type: select
        required: true
        options:
          - { value: einfuehrung, label: Einführung in Meetling }
          - { value: admin, label: Administration }
      - { key: teilnehmende, label: Anzahl Teilnehmende, type: number, min: 1, max: 200 }
      - { key: wunsch, label: Ihre Wünsche, type: textarea, max: 2000 }
```

Einbinden, z. B. in `temp/workshop/index.md`:

````markdown
---
title: Workshop anfragen
description: "…140 bis 160 Zeichen…"
date: 2026-12-25
url: /workshop
---

Wir schulen Ihr Team in Meetling.

```form
id: workshop
```

Wir melden uns innerhalb von zwei Werktagen.
````

Text vor und nach dem Block bleibt normaler Seiteninhalt. Statt `id: workshop` genügt auch nur `workshop`.
Ohne Anmeldung zeigt die Seite an dieser Stelle einen Button „Anmelden“; danach erscheint das Formular.

## Formular-Datei

Dateiname = ID: `forms/<id>.yaml`, nur `a-z`, `0-9`, `-`. Die ID steht im ```` ```form ```` Block.

| Eigenschaft   | Pflicht | Bedeutung                                                                                           |
| ------------- | ------- | --------------------------------------------------------------------------------------------------- |
| `title`       | ja      | Überschrift des Formulars, Betreff der Mails (bis 120 Zeichen)                                       |
| `description` | nein    | kurzer Text unter der Überschrift (bis 300 Zeichen)                                                 |
| `submitLabel` | nein    | Text des Buttons, Standard „Absenden“ (bis 40 Zeichen)                                              |
| `successText` | nein    | Text nach dem Senden, zusätzlich zur Bestätigung mit Referenz (bis 300 Zeichen)                      |
| `delivery`    | ja      | Zustellung, siehe unten                                                                             |
| `sections`    | ja      | Abschnitte mit Feldern (1 bis 20 Abschnitte, zusammen höchstens 80 Felder)                          |
| `uploads`     | nein    | Dateien (höchstens 10)                                                                              |
| `consents`    | nein    | zusätzliche Einwilligungen (höchstens 5); die Datenschutz-Einwilligung ist immer eingebaut           |
| `module`      | nein    | Sonderfunktion; derzeit nur `meetling-theme` (siehe unten)                                          |
| `login`       | nein    | nur `true` möglich; Formulare ohne Anmeldung gibt es noch nicht                                     |

### Zustellung (`delivery`)

```yaml
delivery:
  mail: vertrieb # E-Mail an das Postfach mit dem Schlüssel „vertrieb“
  webhook: crm # zusätzlich oder statt Mail: Webhook mit dem Schlüssel „crm“
  attachment: zip # zip oder none; Standard zip, wenn es Dateien gibt
  confirmation: true # Bestätigung an die Person, Standard true
```

- Mindestens `mail` oder `webhook`. Beide zusammen sind möglich; dann muss beides klappen.
- Hier stehen nur **Schlüssel** (`a-z`, `0-9`, `-`), nie Adressen oder URLs. Welche Adresse oder URL zu einem Schlüssel
  gehört, wird im Betrieb des Formular-Dienstes festgelegt (`FORM_MAIL_VERTRIEB`, `FORM_WEBHOOK_CRM_URL`). Ein neuer
  Schlüssel muss dort also erst eingerichtet werden; bis dahin meldet das Formular „gerade nicht verfügbar“.
- **E-Mail**: an das Postfach des Schlüssels, Antwortadresse ist die anfragende Person. Mit `attachment: zip` liegt ein
  ZIP bei: `data.json` mit allen Angaben und die hochgeladenen Dateien.
- **Webhook**: JSON mit allen Angaben und Dateien an die hinterlegte URL, signiert. Format: Builder-Repo
  `docs/formulare.md`.
- Klappt die Zustellung nicht, sieht die Person eine Fehlermeldung und bekommt keine Bestätigung.

Eingerichtete Schlüssel:

| Schlüssel | Art    | Formular           |
| --------- | ------ | ------------------ |
| `themes`  | E-Mail | `forms/theme.yaml` |

### Abschnitte und Felder

```yaml
sections:
  - title: Kontakt
    fields:
      - { key: name, label: Ihr Name, type: text, required: true }
      - { key: telefon, label: Telefon für Rückfragen, type: phone, help: Wir rufen nur bei Rückfragen an. }
```

| Eigenschaft   | Bedeutung                                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------------------------ |
| `key`         | eindeutiger Name, Buchstaben und Ziffern, Ebenen mit Punkt (z. B. `kontakt.name`); erscheint in `data.json` |
| `label`       | Beschriftung im Formular und in den Mails (bis 120 Zeichen)                                                  |
| `type`        | Feldtyp, siehe Tabelle                                                                                       |
| `required`    | Pflichtfeld                                                                                                  |
| `help`        | Hilfetext unter dem Feld (bis 300 Zeichen)                                                                   |
| `placeholder` | Platzhalter im leeren Feld (bis 80 Zeichen)                                                                  |
| `max`, `min`  | `text`/`textarea`: Höchstlänge; `number`: kleinster und größter Wert                                         |
| `options`     | nur bei `select`: Liste aus `{ value, label }` oder einfachen Texten (bis 50)                                |
| `group`       | Felder mit gleicher Gruppe gehören zusammen: ist eines ausgefüllt, sind alle Pflicht (z. B. Link-Text + URL) |
| `width`       | `full` (ganze Breite) oder `half`; Standard je nach Feldtyp                                                 |
| `target`      | nur mit `module: meetling-theme`: Stelle in der `theme.json`                                                 |

| `type`     | Eingabe                     | Prüfung                                                 |
| ---------- | --------------------------- | ------------------------------------------------------- |
| `text`     | einzeiliger Text            | Länge, Standard höchstens 100 (bis 500)                 |
| `textarea` | mehrzeiliger Text           | Länge, Standard höchstens 2000 (bis 5000)               |
| `email`    | E-Mail-Adresse              | gültige Adresse                                         |
| `url`      | Webadresse                  | nur vollständige `https`-Adresse                        |
| `href`     | Link oder E-Mail            | `https`-Adresse oder E-Mail (wird zu `mailto:`)         |
| `color`    | Farbwähler und Hex-Feld     | Hex-Farbe, wird zu `#rrggbb`                            |
| `bool`     | Checkbox                    | ja/nein; `required: true` heißt „muss angehakt werden“ |
| `phone`    | Telefonnummer               | Ziffern, Leerzeichen, `+ ( ) / -`                       |
| `select`   | Auswahlliste                | nur Werte aus `options`                                 |
| `number`   | Zahl                        | Zahl, optional `min`/`max`                              |
| `serverId` | technische Kennung          | Buchstaben, Ziffern, `. _ -`, bis 64 Zeichen            |

### Dateien (`uploads`)

```yaml
uploads:
  - { key: logo, label: Logo, types: [png, jpeg], maxMb: 2 }
  - { key: agenda, label: Agenda, types: [pdf], maxMb: 5, required: true }
```

Erlaubt sind `png`, `jpeg` und `pdf`; geprüft wird der echte Dateityp, nicht die Endung. Je Datei höchstens 5 MB,
zusammen höchstens 8 MB. Hochgeladene Dateien lassen sich vor dem Senden wieder entfernen.

### Einwilligungen (`consents`)

```yaml
consents:
  - { key: newsletter, label: "Ich möchte über neue Meetling-Versionen informiert werden." }
  - { key: agb, label: "Ich akzeptiere die AGB.", required: true }
```

Die Einwilligung zu den Datenschutzhinweisen ist immer eingebaut (Schlüssel `privacy`, nicht selbst anlegen).

### Modul `meetling-theme`

Nur für das Theme-Formular (`forms/theme.yaml`):

- Freischalten darf nur, wer in `zugriff.json` im Theme-Repo (Forgejo) steht; andere sehen „nicht freigeschaltet“.
  Darf eine Adresse mehrere Themes pflegen, fragt das Formular nach dem Kürzel.
- Rechts erscheint eine Vorschau (Header, Buttons, Badges, Footer).
- Felder mit `target` landen in der `theme.json` an dieser Stelle (z. B. `target: colors.primary`). Felder ohne
  `target` (z. B. Kontaktdaten) stehen nur in der Mail und in `data.json`. `schemaVersion`, `assets` und `updatedAt`
  setzt das System selbst.
- Dateien nur als Bilder (`png`, `jpeg`). Das ZIP enthält `theme.json`, `data.json` und die Bilder im Ordner des
  Theme-Kürzels.

## Prüfen

Der Pull Request baut die Website testweise. Typische Meldungen:

| Meldung                                                     | Lösung                                                        |
| ----------------------------------------------------------- | ------------------------------------------------------------- |
| `forms/x.yaml: delivery.mail: Schlüssel aus a-z, 0-9 und -` | Schlüssel statt E-Mail-Adresse eintragen                      |
| `forms/x.yaml: sections[0].fields[2].type: erlaubt sind …`  | einen der Feldtypen aus der Tabelle verwenden                 |
| `forms/x.yaml: kein gültiges YAML`                          | Einrückung und Doppelpunkte prüfen; Texte mit `:` in `"…"`    |
| `temp/y/index.md: Formular "x" nicht gefunden`              | ID im ```` ```form ```` Block oder Dateiname prüfen           |
| `group g braucht mindestens zwei Felder`                    | zweites Feld mit derselben `group` ergänzen oder `group` weg  |

Vor dem Merge:

1. Ist der Schlüssel aus `delivery` im Betrieb eingerichtet? Sonst Tabelle „Eingerichtete Schlüssel“ ergänzen und den
   Betrieb bitten, Adresse bzw. URL zu hinterlegen.
2. Nennt die Datenschutzerklärung (`temp/datenschutz`) das Formular, den Zweck und die Empfänger?
3. Nach dem Merge auf der Seite anmelden, einmal absenden und prüfen, ob Mail bzw. Webhook ankommen.

Keine Adressen, URLs von Webhooks, Zugangsdaten oder personenbezogenen Daten in Formular-Dateien ablegen.
