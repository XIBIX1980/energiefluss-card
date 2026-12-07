# Changelog – Energiefluss-Karte

## V26.12.1 – 07.12.2026
### Neu
- Erste Version der Energiefluss-Karte für Home Assistant (`custom:energiefluss-card`).
- Fotorealistische 3D-Symbole für PV-Anlage, Wohnhaus (Tag/Nacht), Wechselrichter und Strommast.
- Animierte Energieflüsse: PV → Wechselrichter, Wechselrichter ↔ Netz (Einspeisung/Bezug), Haus, Steckdosen.
- Sonnenbogen mit Sonnenauf- und -untergang, Sonne bzw. Mond nach Tageszeit.
- Kacheln: Temperatur WR, Netzfrequenz, Autarkie jetzt, PV1/PV2-Spannung, WLAN des Sticks.
- Tageswerte: PV-Ertrag, Verbrauch, Autarkie, eingespartes CO₂, Bezug, Einspeisung, Kosten, Saldo.
- Hausverbrauch, Autarkie und CO₂ werden direkt in der Karte berechnet (keine zusätzlichen Hilfssensoren nötig).
- Summe der 7 Tasmota-Steckdosen (MP02–MP08).
- Klick auf Symbole und Kacheln öffnet den Verlauf des jeweiligen Sensors.
- Info-Schaltfläche (i) mit Version, Technologie, Entwickler und CO₂-Faktor.
- Alle Sensoren, CO₂-Faktor, PV-Spitzenleistung und Lastskala sind in der Kartenkonfiguration anpassbar.
