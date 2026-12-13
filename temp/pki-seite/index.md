---
title: "PKI-Seite: Zertifikate und Revocation Lists"
description: "Öffentliche Zertifikate und Sperrlisten der H2 invent PKI für mutual TLS: Root CA und Signing CA 04 zum Download, Sperrlisten täglich um 3:30 Uhr aktualisiert."
date: 2026-12-13
url: /pki-seite
footer: true
---

H2 invent stellt seine Dienste schrittweise auf durchgehendes TLS und gegenseitige Authentifizierung per TLS (mutual TLS, mTLS) um. Damit Sie mTLS mit unseren Diensten nutzen können, finden Sie hier die öffentlichen Zertifikate und Sperrlisten (Certificate Revocation Lists, CRL) unserer PKI.

## Aktualisierung

Alle Sperrlisten werden täglich um 3:30 Uhr neu erzeugt. Neu gesperrte Zertifikate sind damit spätestens am nächsten Morgen enthalten.

## Root CA

| Eigenschaft | Wert |
|---|---|
| Algorithmus | SHA-512, Schlüssel mit 4096 Bit |
| Zweck | signiert ausschließlich weitere CAs, keine Endzertifikate |
| Verwendung | CRL-Signing, CA-Signing |

- [Zertifikat H2 INVENT ROOT CA v01](http://public-pki.h2-invent.com/crl/H2-INVENT-ROOT-CAv01.crt)
- [Sperrliste der Root CA](http://public-pki.h2-invent.com/crl/H2-INVENT-ROOT-CAv01.crl)

## Signing CA

Im Einsatz ist die vierte Generation, die SIGNING CA 04.

| Eigenschaft | Wert |
|---|---|
| Algorithmus | SHA-512, Schlüssel mit 4096 Bit |
| Zweck | signiert RSA-Zertifikate mit SHA-256 oder SHA-512 und 4096 Bit |
| Verwendung | Signatur und Verschlüsselung, E-Mail-Verschlüsselung, Code Signing, Webserver |

- [Zertifikat H2 INVENT SIGNING CA 04](http://public-pki.h2-invent.com/intermediate/H2_INVENT_SIG_04.crt)
- [Sperrliste der Signing CA 04](http://public-pki.h2-invent.com/intermediate/H2_INVENT_SIG_04.crl)
