---
title: "Meetling auf dem Univention Summit 2027: Sichere Kommunikation für Kommunen"
description: "Meetling auf dem Univention Summit 2027 in Bremen: sichere Videokonferenzen, On-Premise-Transkription, Telefoneinwahl und Emanuel Holzmanns Keynote zu VS-NfD."
date: "2026-12-21"
category: "Veranstaltungen"
tags:
  - meetling
  - univention
  - vs-nfd
  - ki-generated
image: ./header.svg
imageAlt: "Aquarellierte Illustration einer Veranstaltung in einer Industriehalle mit Gesprächsgruppen, einem Videokonferenzbildschirm und großen Fenstern zum Hafenpanorama. Oben stehen die Logos von meetling und Univention Summit sowie „20. + 21. Januar 2027 · Bremen“."
author: "H2 invent"
related:
  - "blog/meetling-release-15"
  - "blog/meetling-auf-dem-univention-summit-2025"
---

Am 20. und 21. Januar 2027 findet der [Univention Summit](https://www.univention-summit.de/) in der Alten Werft in Bremen statt. H2 invent zeigt dort [Meetling](/loesungen/meetling/) für Videokonferenzen, die in deutschen Rechenzentren oder in der eigenen IT betrieben werden.

Die Standpräsentation behandelt On-Premise-Betrieb, Telefoneinwahl mit PIN, Transkription mit lokaler KI und den KI-Chat in der Konferenz. Sie richtet sich an IT-Verantwortliche in Kommunen und Unternehmen, die ihre Kommunikation unter eigener Kontrolle betreiben wollen.

## Meetling am Messestand

Meetling lässt sich in deutschen Rechenzentren und in der eigenen IT betreiben. ([Meetling für Behörden](https://meetling.de/loesungen/behoerden)) Die [Architekturübersicht](/loesungen/meetling/architektur/) zeigt, wie Konferenz, Telefonie und Transkription zusammenspielen.

Die optionale Telefoneinwahl verwendet eine PIN. Die Sicherheitsstufe der Einwahl lässt sich konfigurieren. ([Meetling: Telefoneinwahl mit PIN](https://meetling.de/funktionen/teamwork-tools/hochsichere-telefoneinwahl))

Für die Transkription kann Meetling ein lokal betriebenes Sprachmodell verwenden. In einer vollständig lokalen Konfiguration verbleiben Konferenz, Mediendaten, Transkription und interne Speicherung in der eigenen Umgebung. ([Meetling: On-Premise-KI für Transkription](https://meetling.de/blog/on-prem-ki-fuer-transkription)) Der [Beitrag zu Meetling 1.5](/blog/meetling-release-15/) beschreibt die optionale Transkription von Aufzeichnungen und die Einbindung von Whisper. ([Meetling 1.5.0: Transkriptionen](https://meetling.de/blog/announcement_version_1_5))

Den KI-Chat in der Konferenz nehmen wir als eigenen Themenpunkt in die Standpräsentation auf. Verfügbarkeit und Konfiguration besprechen wir am Stand anhand des konkreten Einsatzszenarios.

## Konfiguration und Grenzen

Telefoneinwahl und Transkription sind optionale Bausteine und nicht in jeder Installation aktiviert. Bei aktiver Ende-zu-Ende-Verschlüsselung sind Telefoneinwahl, Aufnahme und Transkription in der [beschriebenen Meetling-Umsetzung](https://meetling.de/blog/e2ee-ende-zu-ende-verschluesselung-in-videkonferenzen) nicht verfügbar.

Meetling allein ersetzt nicht die erforderliche Freigabe der VS-IT. Der [BSI-Baustein CON.11.1](https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/IT-GS-Kompendium_Einzel_PDFs_2023/03_CON_Konzepte_und_Vorgehensweisen/CON_11_1_Geheimschutz_Edition_2023.pdf?__blob=publicationFile&v=3) verlangt in seinem Anwendungsbereich dafür freigegebene VS-IT für die Verarbeitung von VS-NfD und betrachtet den gesamten Informationsverbund.

## Keynote am zweiten Tag

Am Donnerstag, 21. Januar 2027, hält Emanuel Holzmann die Keynote „VS-NfD: und jetzt? Wie kommunale IT vom Anspruch zur Umsetzung kommt“. Nach dem derzeit veröffentlichten Programmstand ist sie von 11:00 bis 11:20 Uhr auf der Main Stage vorgesehen. ([Meetling: Univention Summit 2027](https://meetling.de/blog/meetling-auf-dem-univention-summit-2027))

Emanuel Holzmann ist Mitgründer und Geschäftsführer der H2 invent GmbH und in der [Speaker-Übersicht des Summit](https://www.univention-summit.de/#speaker) aufgeführt.

In seinem Vortrag geht es um die tägliche Arbeit mit Dokumenten, Telefon und Videokonferenzen, wenn VS-NfD verarbeitet wird. Er behandelt sichere Arbeitsplätze, klare Zuständigkeiten und die Unterstützung, die Städte, Gemeinden und Landkreise für die Umsetzung benötigen. Programmänderungen bleiben möglich.
