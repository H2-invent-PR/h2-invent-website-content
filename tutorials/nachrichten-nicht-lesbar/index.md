---
title: "Matrix: Nachrichten nicht lesbar"
description: "Warum verschlüsselte Nachrichten in Element manchmal nicht lesbar sind und wie eine verifizierte Sitzung und die Schlüsselsicherung das Problem verhindern."
date: 2024-03-27
category: "Matrix und Element"
tags: [matrix, element]
related: [tutorials/unterschied-sicherheitsphrase-und-sicherheitsschluessel, tutorials/sicherheitsphrase-in-elements-aendern, tutorials/matrix-schluesselsicherung-zuruecksetzen]
---

- Es muss zur Zeit des Empfangens mindestens eine verifizierte Sitzung des Sendenden offen sein. Am einfachsten geht dies, wenn der Desktop Client oder Element auf dem tragbarem Handrechner eingerichtet ist. Diese Programme können beendet und neu gestartet werden, ohne sich erneut anmelden zu müssen. Anderweitig kann eine verifizierte Matrixsitzung in einem privaten Webbetrachterfenster erstellt werden, indem man sich dort bei Matrix anmeldet und diese Sitzung aus einer bestehenden verifziert. Dieses Fenster kann nach ca. fünf Minuten geschlossen werden. Die Schlüssel werden durch die Verifikation in die anderen Matrixclients übernommen. Das erzeugt eine Geistersitzung welche dann immer offen ist. Dann können alle anderen Clients abgemeldet werden. Ansonsten können Nachrichten welche in dem Zeitraum ohne offene Matrixsitzung empfangen werden später nicht mehr gelesen werden. Dies soll in Zukunft mittels der Funktion dehydrated devices gelöst werden.
- Wurde die Schlüsselsicherung ordnungsgemäß eingerichtet?
- Nachrichten bleiben nicht lesbar, wenn Matrixsitzungen erstellt werden und dann das Fenster des Webbetrachters einfach geschlossen wird, ohne sich abzumelden.
