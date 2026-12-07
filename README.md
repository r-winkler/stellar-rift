# Stellar Rift

Seitlich scrollender Weltraum-Shooter mit Ladeschuss, Power-ups und Endbossen – direkt im Browser spielbar, ohne Installation.

## ▶️ [Jetzt spielen](https://r-winkler.github.io/stellar-rift/)

[![Screenshot von Stellar Rift](screenshot.png)](https://r-winkler.github.io/stellar-rift/)

## Features

- 3 Stages mit 3 Endbossen
- Drei Schwierigkeitsgrade: Leicht, Normal, Schwer
- Ladestrahl, Bomben und Combo-Wertung
- Power-ups: **W** Waffe · **D** Drohne · **S** Schild · **M** Raketen · **B** Bombe
- Tastatur, Gamepad und Touch-Steuerung
- Als App installierbar (PWA) und offline spielbar

## Steuerung

### Tastatur

| Taste | Aktion |
| --- | --- |
| Pfeiltasten / WASD | Fliegen |
| Leertaste | Dauerfeuer |
| X oder Shift (halten und loslassen) | Ladestrahl |
| B | Bombe |
| P | Pause |
| M | Ton an/aus |

### Touch

Finger ziehen zum Fliegen, das Schiff feuert automatisch. **STRAHL** halten und loslassen für den Ladestrahl, **BOMBE** räumt den Bildschirm. Am besten im Querformat.

## Lokal starten

Das Spiel besteht aus statischen Dateien und braucht keinen Build-Schritt. Ein beliebiger lokaler Webserver genügt:

```bash
python3 -m http.server 8000
```

Danach <http://localhost:8000> im Browser öffnen.

## Technik

- Rendering mit [three.js](https://threejs.org/) (WebGL)
- Service Worker und Web-App-Manifest für Installation und Offline-Betrieb
