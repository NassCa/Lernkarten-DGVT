# Lernkarten PP24

Offline-fähige Lernkarten-App (PWA) für die Prüfungsvorbereitung PP24.

## Features

- Lernkarten mit Fragen und Musterantworten zu allen Prüfungsthemen
- **Antwort-Eingabe** mit automatischer Schlüsselbegriff-Kontrolle
- Themenfilter, Misch-Funktion, Fortschrittsanzeige
- **Offline nutzbar** — einmal laden, dann überall lernen
- **Installierbar** als App auf Smartphone, Tablet und Desktop

## Deployment auf GitHub Pages

### 1. Repository erstellen

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/BENUTZERNAME/lernkarten-pp24.git
git push -u origin main
```

### 2. GitHub Pages aktivieren

1. Zum Repository auf GitHub gehen
2. **Settings** → **Pages**
3. Unter *Source*: **Deploy from a branch** auswählen
4. Branch: `main`, Ordner: `/ (root)` auswählen
5. **Save** klicken

Die App ist nach 1–2 Minuten erreichbar unter:

```
https://BENUTZERNAME.github.io/lernkarten-pp24/
```

### 3. Als App installieren

Nach dem Öffnen der URL im Browser:
- **Android/Chrome**: Drei-Punkte-Menü → *Zum Startbildschirm hinzufügen*
- **iOS/Safari**: Teilen-Symbol → *Zum Home-Bildschirm*
- **Desktop/Chrome**: Adressleiste → Installations-Symbol klicken

## Projektstruktur

```
├── index.html          Hauptdatei (Karten, Logik, Styling)
├── manifest.json       PWA-Manifest
├── sw.js               Service Worker (Offline-Cache)
├── icons/
│   ├── icon-192.png    App-Icon 192×192
│   ├── icon-512.png    App-Icon 512×512
│   └── apple-touch-icon.png
└── README.md
```

## Cache aktualisieren

Bei inhaltlichen Änderungen den `CACHE_NAME` in `sw.js` hochzählen (z. B. `lk-pp24-v2`), damit der Browser den neuen Stand lädt.

## Datenschutz

Alle Daten bleiben lokal im Browser. Es werden keine Daten an Server übertragen.
