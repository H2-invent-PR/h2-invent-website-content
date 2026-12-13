---
title: "Element: Alte Nachrichten suchen"
description: "Warum Element Web verschlüsselte Nachrichten nicht durchsuchen kann und wie Sie die Nachrichtensuche in Element Desktop für alle Räume aktivieren."
date: 2024-03-27
category: "Matrix und Element"
tags: [matrix, element]
related: [tutorials/nachrichten-nicht-lesbar, tutorials/unterschied-sicherheitsphrase-und-sicherheitsschluessel, tutorials/sicherheitsphrase-in-elements-aendern]
---

Nicht selten kommt es vor, dass nach älteren Gesprächsinhalten gesucht werden möchte. Um den Nachrichtenverlauf in einem Raum (oder in allen Räumen) nach einen bestimmten Text zu durchsuchen, befindet sich in der oberen rechte Ecke der Element-App der “Suchen”-Button.

## Element Web kann nicht nach verschlüsselten Nachrichten suchen

In der Web Anwendungen kann nicht nach verschlüsselten Nachrichten gesucht werden. Dafür muss zwingend die Element Desktop App installiert und die Nachrichtensuche aktiviert werden.

![Element Web: Hinweis, dass verschlüsselte Nachrichten nur in der Desktop-App durchsucht werden können](./message-search_de.png)

Keine Nachrichtensuche von verschlüsselten Nachrichten in Element Web

## Nachrichtensuche in Element Desktop aktivieren

Suchen nach Nachrichten ist in unverschlüsselten Räumen ohne Problem möglich, da Element auf alle Nachrichten Zugriff hat. Anders sieht es in verschlüsselten Räumen aus. Diese Funktion ist nur unter Verwendung des Desktop-Clients möglich, da die Nachrichten für die Suche zwischengespeichert werden müssen. Die Nachrichtensuche muss explizit unter `Einstellungen` -> `Sicherheit & Datenschutz` -> `Nachrichtensuche` aktiviert werden. Anschließend ist das Suchen auch in verschlüsselten Räumen möglich.

![Einstellungen in Element Desktop mit dem Bereich Nachrichtensuche](./message-search-active_de.png)

Nachrichtensuche in Element Desktop aktivieren
