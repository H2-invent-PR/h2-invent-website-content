---
title: "Fehler in Element Version 1.11.62"
description: "Element Desktop 1.11.62 erzeugt hohe CPU-Last, Tausende Anfragen und riesige Logs auf dem Server. Wir empfehlen, auf Version 1.11.61 zurückzugehen."
date: 2024-03-28
category: "Matrix und Element"
tags: [element, matrix]
image: "./element-1.11.62.png"
imageAlt: "Logo von Element vor Laptop und Smartphones, daneben Flammen"
author: "H2 invent"
---

## FEHLER IM UPDATE VON ELEMENT WEB UND DESKTOP AUF 1.11.62

Aktuell gibt es einen Fehler in der Element Desktop App Version 1.11.62.

Wenn diese Version auf dem Computer installiert wurde, sorgt diese dafür, dass die Element App **deutlich mehr CPU Ressourcen** benötigt wie bisher gewohnt. Dies sorgt für dafür, dass Nachrichten nicht richtig übermittelt werden und die **Entschlüsselung von empfangenen Nachrichten nicht durchgeführt** wird und **über 2000 Requests** von einem Client an den Server geschickt werden.

Zusätzlich werden auf dem Server **unendlich viele Logs** generiert, die einen kleinen oder mittleren Server schnell an seine Grenzen bringen kann. Wir konnten feststellem, dass Synapse und NGINX zusammen **innerhalb von einer Stunde über 500 GB Logs** generiert haben.

**Wir Empfehlen, das Update zu Deinstallieren und die Alte Version der Element App 1.11.61 zu installieren, die auf GitHub zur Verfügung steht.**
