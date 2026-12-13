---
title: "Matrix: Unterschied zwischen Sicherheitsphrase und Sicherheitsschlüssel"
description: "Sicherheitsphrase und Sicherheitsschlüssel in Matrix und Element: wofür beide gebraucht werden, wie sie zusammenhängen und wo Sie sie sicher aufbewahren."
date: 2024-03-27
category: "Matrix und Element"
tags: [matrix, element]
related: [tutorials/nachrichten-nicht-lesbar, tutorials/sicherheitsphrase-in-elements-aendern, tutorials/matrix-schluesselsicherung-zuruecksetzen]
---

Das Kennwort, welches für die Schlüsselsicherung benötigt wird heißt Sicherheitsprase. Damit verschlüssel der Matrixclient den Sicherheitsschlüssel/Wiederherstellungsschlüssel.

Der Sicherheitsschlüssel wird beim Erstellen als **recovery-key.txt**angeboten und sollte bei Windows nicht unter Downloads gespeichert werden, da dieser von Windows gegebenenfalls automatisch bereinigt wird. Der Sicherheitsschlüssel besteht aus 12 Blöcken zu je vier Zeichen.

Es emphielt sich nach dem Einrichten des Sicherheitsschlüssels diesen in einem Passwortmanager, als Datei und evt. ausgedruckt zu speichern.

Da der Sicherheitsschlüssel im Alltag schlecht gemerkt werden kann (bspw. unterwegs, wenn man mal eben in Matrix vorbeischauen möchte, aber nur fremde Rechner zur Verfügung hat) kann man sich eine (gut merkbare) Sicherheitsphrase ausdenken, damit kann dann die Sitzung verifiziert werden und wird damit mit der Schlüsselsicherung verbunden.
