---
title: "Meetling 1.5: Transkription, Chrome-Extension und mehr Debugging"
description: "Meetling 1.5 schreibt Konferenzen mit Whisper und Mistral mit, installiert sich per Helm Chart in Kubernetes und bringt eine neue Chrome-Extension mit."
date: 2026-09-08
category: "Meetling"
tags: [meetling, release]
image: "./tech-news-4905017_1280.jpg"
imageAlt: "Buchstabensteine mit den Wörtern Tech News neben Kopfhörern"
author: "H2 invent"
---

## Transkription

Die neue Funktion zur **Transkription** mit **Whisper** und **Mistral** ist ab sofort online.

Verfügbar ab **Version 1.5.5**. Whisper kann dabei entweder über OpenAI oder eine lokale Whisper-Installation eingebunden werden – ganz nach Ihren Anforderungen an Datenschutz und Infrastruktur.

Damit lassen sich Ihre Konferenzen ab sofort automatisch mitschreiben – flexibel, genau und ganz nach Ihren Anforderungen.

> Leider können wir diese Funktion aktuell noch nicht in der öffentlichen Installation aktivieren, da die Rechtliche Lage bei Recording und Transkription mit einer KI einige Anpassungen an der Pre-Join Page notwendig machen.

## Kubernetes Deployment

Die bevorzugte Installation erfolgt absofort über Kubernetes und das bereitgestellte Helm Chart. Dies Installiert alle Mikroservices, Datenbanken, Message Queue, und Websockets. Die Komplexität, alle Services manuell oder mit Docker Compose (Alternative) zu  installieren ist deutlich höher.

**Voraussetzungen für dieses Update:**

- 1 VM oder bereits ein Kubernetes Cluster
- 4-8 CPU und 8 GB RAM
- Bei einem Cluster ein Shared Storage
- Zugriff auf unsere Registery reg.h2-invent.com für den Download der Container Images

## Chrome Extention V2

Unsere bestehende **meetling Chrome-Extension** wurde geupdatet und ist jetzt noch leistungsstärker.

Konferenzen lassen sich direkt im Plugin starten und öffnen sich als eigenständiges Fenster – unabhängig von Chrome. So können Sie z. B. eine PowerPoint teilen und die Konferenz trotzdem im Blick behalten.

## Chrome Debug Tool

Unsere neue **WebRTC Chrome Extension** hilft Ihnen beim Debuggen von WebRTC-Fehlern – vor allem bei **LiveKit**, aber auch bei allen anderen WebRTC-Tools.

Der Umweg über das von Chrome bereitgestellte *webrtc-internals* Tool entfällt: Einfach als Plugin installieren und direkt auf Stats zu Verbindungen und aktuell genutzten Geräten zugreifen.

 [Zum Newsletter anmelden](https://lists.h2-invent.com/forms/nfrm_weLJnLY5)
