# DJ Jesse Jay - Progressive Music Attack

![DJ Jesse Jay](https://img.shields.io/badge/Status-Active-brightgreen) ![Since](https://img.shields.io/badge/Since-1997-blue) ![License](https://img.shields.io/badge/License-Apache_2.0-orange)

**DJ Jesse Jay** ist ein passionierter DJ aus Zürich, der seit 1997 mit seiner einzigartigen Mischung aus **Progressive House, Techno und Electro** die Szene bereichert.

## 🎵 Was ich mache

- **Radio Shows**: Galaxy Space Night auf Radio LoRa (Zürich), Radio Stadtfilter (Winterthur) und Radio RaBe (Bern)
- **Club Auftritte**: Regelmäßige Gigs in Clubs und auf Festivals
- **Musikproduktion**: Kreation von Mixes und Sets mit radikaler Sensibilität

## 🌐 Website-Inhalte

Diese Website bietet:

- **📖 Biografie**: Informationen über meine musikalische Reise seit 1997
- **📅 Events**: Übersicht über vergangene und zukünftige Auftritte
- **🎶 Musik**: SoundCloud-Playlists und Radio-Archive
- **🖼️ Galerie & Diashow**: Premium-Diaschau mit Kanban-Board (Fotos & Videos)
- **📝 Gästebuch**: Nachrichten von Fans und Freunden
- **📧 Kontakt**: Möglichkeiten zur Kontaktaufnahme

## 🛠 Technische Details

### Struktur
```
jessejay.ch/
├── index.html          # Startseite mit Biografie
├── events.html         # Veranstaltungen
├── music.html          # Musik und Streams
├── gallery.html        # Galerie & Diashow (Premium Slideshow + Kanban)
├── guestbook.html      # Gästebuch-Einträge
├── contact.html        # Kontaktformular
├── css/
│   └── style.css       # Haupt-Stylesheet
├── js/
│   └── main.js         # JavaScript-Funktionen
├── data/
│   ├── biography.json  # Biografie-Daten
│   ├── events.json     # Event-Daten
│   ├── guestbook.json  # Gästebuch-Einträge
│   ├── sounds.json     # Radio-Stream-Daten
│   ├── soundcloud.json # SoundCloud-Sets (deep data mining)
│   ├── images.json     # Bild-Daten
│   └── photos.json     # Galerie-/Diaschau-Daten
└── assets/
    └── images/         # Bilder und Logos
```

### Technologien
- **HTML5** mit semantischer Struktur
- **CSS3** mit Flexbox, Grid und responsivem Design
- **Vanilla JavaScript** (keine Frameworks, pure Performance)
- **JSON** für Datenspeicherung
- **Font Awesome** lokal gehostet (Subset in `assets/fonts/`)
- **Service Worker** für Offline-Funktionalität (`sw.js`)
- **WebP**-Bilder + Brotli/Vorkomprimierung (siehe [PERFORMANCE.md](PERFORMANCE.md))

### Features
- ✅ Vollständig responsiv (Mobile-First)
- ✅ Barrierefrei (WCAG 2.1 AA)
- ✅ SEO-optimiert
- ✅ Schnelle Ladezeiten
- ✅ Offline-fähig (Service Worker + statische Dateien)

## 🚀 Lokale Entwicklung

### Voraussetzungen
- Keine! Einfache HTML/CSS/JS-Dateien

### Starten
1. Repository klonen oder Dateien herunterladen
2. `index.html` in einem Browser öffnen
3. Fertig! 🎉

### Für Entwickler
```bash
# Lokale Entwicklung (mit Python)
python3 -m http.server 8000

# Mit Live-Reload (erfordert Node.js)
npx serve
```

## 📦 Deployment

### GitHub Pages
1. Repository auf GitHub pushen
2. In den Repository-Einstellungen GitHub Pages aktivieren
3. Branch `main` und Ordner `/root` auswählen
4. Website ist unter `https://<username>.github.io/jessejay.ch/` verfügbar

### Eigenes Hosting
Einfach alle Dateien auf deinen Webserver hochladen. Keine Datenbank oder Server-Side-Code erforderlich!

## 🤝 Mitwirken

Beiträge sind willkommen! Bitte beachte:

1. **Code of Conduct**: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
2. **Contributing Guidelines**: [CONTRIBUTING.md](CONTRIBUTING.md)
3. **Pull Requests** sind willkommen

### Performance-Optimierung

Siehe [PERFORMANCE.md](PERFORMANCE.md) für Details zu WebP-Konvertierung,
lokal gehostetem Font Awesome, Service Worker, Brotli-Komprimierung und CDN.

```bash
npm run build:webp        # Rasterbilder -> WebP
npm run build:compress    # Vorkomprimierte .br/.gz Assets (fuer eigenes Hosting)
```

### Mögliche Beiträge
- Design-Verbesserungen
- Neue Features
- Bug-Fixes
- Dokumentation
- Übersetzungen

## 📄 Lizenz

Diese Website ist Open Source und steht unter der **Apache License 2.0**.

© 2003-2025 DJ Jesse Jay & TwoDivision from Zürich

---

**Kontakt**: [E-Mail](mailto:info@djjessejay.ch) | **Website**: [GitHub Pages](https://marcelraschke.github.io/jessejay.ch/)

*Made with ❤️ and Progressive Music*
