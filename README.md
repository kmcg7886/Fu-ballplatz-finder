# Fußballplatz-Finder Berlin

Web-App (Leaflet) zur Projektskizze „Fußballplatz-Finder“. Zeigt Fußballplätze auf einer Karte, Vereine/Liga/Öffnungszeiten, Filter nach Bezirk, Platzart und Suche, Standortbestimmung und kürzeste Route (zu Fuß, Rad, Auto).

## Starten
Internetverbindung nötig (Karte, Overpass, Routing).

    cd fussballplatz-finder
    python3 -m http.server 8000

Dann http://localhost:8000 öffnen (Standortfreigabe funktioniert nur über localhost oder https; `index.html` direkt per Doppelklick geht für alles außer „Mein Standort“, dort „Standort per Klick“ nutzen).

## Daten und Funktionsweise
- Plätze: OpenStreetMap (`leisure=pitch`, `sport=soccer`) live über die Overpass API.
- Bezirksfilter: Overpass-Abfrage der Bezirksfläche (`admin_level=9`); bei „Alle Bezirke“ wird die Berlin-Bounding-Box abgefragt.
- Vereine, Liga: kuratierte Tabelle `CURATED` in `index.html`. Es sind nur vier Beispielplätze enthalten; Ligen ändern sich pro Saison und müssen vor der Abgabe geprüft werden (Quelle: fussball.de / FVBB, Nutzungsbedingungen beachten). Weitere Plätze einfach als Eintrag ergänzen (Platz wird per Entfernung < 250 m dem OSM-Platz zugeordnet).
- Öffnungszeiten: OSM-Tag `opening_hours`, sonst „unbekannt“.
- Routing: routing.openstreetmap.de (OSRM, Profile foot/bike/car), Rückfall auf Luftlinie.
- Standort: Browser-Geolocation oder Klick auf die Karte.

## Mehr Plätze / Offline-Daten
- Beim Start und beim Bezirkswechsel lädt die App alle Plätze live von Overpass (drei Server werden nacheinander versucht). Die Statuszeile zeigt, woher die Daten kommen oder warum es nicht klappt.
- Liegt `data/plaetze.geojson` im Ordner, wird sie automatisch genutzt, falls Overpass nicht erreichbar ist.
- „GeoJSON laden“ fügt eine beliebige GeoJSON-Datei hinzu (z. B. aus QGIS). Erkannte Felder: `name`, `bezirk`, `surface`, `lit`, `opening_hours`, `clubs`, `liga`.
- „Daten speichern“ exportiert alle geladenen Plätze als `plaetze.geojson` (für QGIS oder als Offline-Cache in `data/`).
- QGIS: Plugin QuickOSM, Schlüssel `leisure` = `pitch` und `sport` = `soccer`, Gebiet Berlin, Ergebnis als GeoJSON exportieren und um Spalten `clubs`, `liga`, `bezirk` ergänzen.

## Grenzen
- Datenqualität hängt von OSM ab (Öffnungszeiten oft leer).
- Öffentliche Dienste (Overpass, Routing) haben Nutzungslimits.
- ÖPNV-Routing ist nicht enthalten.
