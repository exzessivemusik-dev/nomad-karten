# nomad-karten

Kompakte Offline-Karten für NOMAD OS. Ein Ablauf bei GitHub berechnet Deutschland und seine kleineren Nachbarländer alle drei Monate neu aus OpenStreetMap und packt sie in kleine Pakete.

- `v1/index.json`: Stand und Länge aller Teile
- `v1/base.bin`: grobe Übersicht (Stufen 0 bis 8)
- `v1/X_Y.bin`: ein Paket je Kachel der Stufe 9 mit Übersicht (9 bis 11), Anlaufstellen und bis zu 64 Feldern (Stufen 12 und 14)

- `v2/catalog.json`: verfügbare Länder und Größen
- `v2/LAND/`: gleiches Format je Land, das Verzeichnis enthält zusätzlich die Landesgrenze
- `v2/eu/`: grobe Europakarte (Stufen 0 bis 8)

`build.mjs` ist das gebündelte Packprogramm.

## Daten und Lizenzen

Kartendaten © [OpenStreetMap-Mitwirkende](https://www.openstreetmap.org/copyright), Open Database License (ODbL). Schema © [OpenMapTiles](https://openmaptiles.org/) (CC BY 4.0). Übersicht und Randfelder über [OpenFreeMap](https://openfreemap.org/), Länderauszug von [Geofabrik](https://download.geofabrik.de/), Berechnung mit [Planetiler](https://github.com/onthegomap/planetiler). Bundesländer © GeoBasis-DE / BKG, übrige Grenzen (`welt.json`) aus Natural Earth, gemeinfrei.
