---
title: "Meetling 1.4: Modernes Design, Secure-Document-Share und DDEV"
description: "Release 1.4 bringt ein komplett überarbeitetes Design, sicheres Teilen von Dokumenten mit Secure-Document-Share und eine DDEV-Umgebung für Entwickler."
date: 2026-07-21
category: "Meetling"
tags: [meetling, release]
image: "./tech-news-4905017_1280.jpg"
imageAlt: "Buchstabensteine mit den Wörtern Tech News neben Kopfhörern"
author: "H2 invent"
---

Das **stabile Release 1.4 für Jitsi Admin** ist da! 🚀 Dieses Update überzeugt mit einem **komplett überarbeiteten, modernen Design**, das die Nutzerführung deutlich verbessert. Dazu kommen die **Integration von Secure-Document-Share (SDS) für die sichere Dokumentenfreigabe** und eine **neue DDEV-basierte Entwicklungsumgebung**, für mehr Komfort und effizienz bei der Entwicklung.

## 🚀 Hauptneuerungen in Version 1.4

### 1. 🎨 Komplett überarbeitetes, modernes Design

Das **Herzstück von Jitsi Admin 1.4** ist das **neue, intuitive Design**, das für eine **moderne, benutzfreundliche Erfahrung** sorgt:

- **Full-Responsive Layout** für alle Geräte – von Desktop bis Mobile
- **Neue Startseite** für registrierte und nicht-registrierte Teilnehmer
- **Optimierte Seitennavigation** in Konferenzen mit besserer Übersicht aller Add-Ons
- **Dunkler Modus** für die Konferenz-Sidebar – angenehmer für die Augen bei längerer Nutzung
- **Neue Header-Bilder und Logo-Platzierung** für ein professionelles Erscheinungsbild
- **Kollabierbare mobile Navigation** für bessere Usability auf Smartphones und Tablets

### 2. 📄 Secure-Document-Share (SDS): Dokumentenfreigabe

Jitsi Admin integriert nun **Secure-Document-Share (SDS),** das innovative Tool für **Echtzeit-Dokumentenfreigabe**:

- **Nahtlose Integration** direkt in die Konferenzoberfläche
- **Echtzeit-Kollaboration** an Dokumenten während Videokonferenzen
- **Einfache Freigabe** von Präsentationen, PDFs und anderen Dateien
- **Synchronisierte Ansichten** für alle Teilnehmer

### 3. 💻 Neue DDEV-basierte lokale Entwicklungsumgebung

Für Entwickler bietet Jitsi Admin 1.4 eine **vollständig vorkonfigurierte DDEV-Umgebung**:

- **Sofort einsatzbereites Setup** mit PHP 8.4, MariaDB 10.11 und Symfony
- **Integrierte Keycloak-Authentifizierung** für realistische Tests
- **WebSocket-Server** für Echtzeit-Funktionalitäten
- **Automatisierte Setup-Skripte** für schnelles Einrichten
- **ngrok-Unterstützung** für einfache öffentliche Zugriffe auf lokale Instanzen

## ⭐ Weiterentwicklungen in 1.4.x

### Verbesserte Konferenzfunktionen

- **Teilnahme ohne Kamera/Mikrofon** – Flexibilität für alle Teilnehmer *(1.4.0)*
- **Server-Wechsel für Räume** – API für dynamische Serverzuweisung *(1.4.0)*
- **Verbesserte Raumbenennung** – Klare Identifizierung durch echte Host-URLs *(1.4.0)*
- **Erweiterte JWT-Integration** – Speichert Benutzerpräferenzen (Dark Mode, Sprache, Zeitzone) *(1.4.0)*

### Neue Integrationen & APIs

- **Chatwoot in der Sidebar** – Kundenchat direkt in der Konferenz *(1.4.0)*
- **API für Video-Transkripte** – Hochladen von Transkriptionen *(1.4.0)*
- **Event-Relay an andere Middlewares** – Bessere Systemintegration *(1.4.0)*

## 🐛 Wichtige Bugfixes

### Design & UI

- **Theme-Darstellung korrigiert** – Header zeigt Theme-Text richtig an, Theme-Seite ist sichtbar *(1.4.1 & 1.4.2)*
- **Mobile Darstellung optimiert** – Side-Navigation kollabiert korrekt *(1.4.0)*
- **Dark Mode für Sidebar** – Konsistente Darstellung *(1.4.0)*

### Technische Fixes

- **iCal-Integration** – Funktioniert nun mit Google Mail *(1.4.0)*
- **Docker-Berechtigungen** – Probleme behoben *(1.4.0)*
- **Whiteboard-Bilder** – Download funktioniert zuverlässig *(1.4.0)*
- **SMTP-Fehlerbehandlung** – Klare Fehlermeldungen bei falschen E-Mail-Adressen *(1.4.2)*

*Für eine vollständige Liste aller Änderungen sehen Sie sich die [GitHub Commits](https://github.com/H2-invent/jitsi-admin/compare/1.3.21...1.4.2) an.*

## 🤝 Community & Mitwirkung

- **Bugs melden**: [GitHub Issues](https://github.com/H2-invent/jitsi-admin/issues)
- **Feature-Anfragen**: Issue mit Label "enhancement" erstellen
- **Code beitragen**: Pull Requests sind willkommen!

🔗 [GitHub Repository](https://github.com/H2-invent/jitsi-admin)

## 📢 Auf dem Laufenden bleiben

- **GitHub Notifications** für neue Releases aktivieren
- **Mailing-Liste**: [Anmelden](https://lists.h2-invent.com/forms/nfrm_weLJnLY5)

## 🎉 Jitsi Admin 1.4 setzt neue Standards!

✅ **Modernes, intuitives Design** für beste Nutzererfahrung  
✅ **LookyLooky-Integration** für nahtlose und sichere Dokumentenfreigabe  
✅ **DDEV-Umgebung** für effiziente Entwicklung

**Akutell stabile Version 1.4.2 steht zum upgrade bereit.**

Die neuen Features und Verbesserungen in Jitsi Admin 1.4 sollen begeistern!   
Ein besonderer Dank geht an die Unterstützung aus unserer Community – gemeinsam gestalten wir die Zukunft der Plattform.

*Haben Sie Fragen, brauchen Support oder möchten individuelle Anpassungen besprechen? Melden Sie sich gerne bei uns!*

---

*– Das Jitsi Admin Team von H2 invent GmbH*
