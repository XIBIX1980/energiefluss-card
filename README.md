# Energiefluss-Karte für Home Assistant

Eigene Lovelace-Karte, die den Energiefluss des Hauses zeigt: PV-Anlage (Growatt-Wechselrichter), Stromnetz (SmartMeter), Hausverbrauch und Steckdosen. Mit fotorealistischen 3D-Symbolen, animierten Flüssen und automatischem Tag-/Nachtmodus.

**Version:** V26.12.1 · **Technologie:** JavaScript (Web Component) für Home Assistant

## Installation über jsDelivr (ohne Dateizugriff auf den Server)

1. Home Assistant → Profil → **Erweiterter Modus** einschalten.
2. Einstellungen → Dashboards → ⋮ → **Ressourcen** → **Ressource hinzufügen**
   - URL: `https://cdn.jsdelivr.net/gh/XIBIX1980/energiefluss-card@968b2b644038937fb9c97a5258f5b289bfcc1577/energiefluss-card.js`
     (Stand V26.12.1 – die lange Zeichenfolge ist die feste Version dieses Standes)
   - Typ: **JavaScript-Modul**
3. Neues Dashboard anlegen und den Inhalt von [`dashboard.yaml`](dashboard.yaml) im Raw-Konfigurationseditor einfügen.
4. Seite mit Strg+F5 neu laden.

## Einstellungen

| Option | Bedeutung | Standard |
|---|---|---|
| `titel` | Überschrift | Energiefluss |
| `co2_faktor` | kg CO₂ pro kWh | 0.37 |
| `pv_peak` | Spitzenleistung der PV in W (Balkenanzeige) | 5000 |
| `last_max` | Skala der Lastanzeige in W | 6000 |
| `entwickler` | Name in den Programminformationen (i) | – |
| `steckdosen` | Liste der Leistungs-Sensoren der Steckdosen | `sensor.tasmota_mp02_energy_power` … `mp08` |
| `entities` | eigene Sensoren statt der Standard-Sensoren (siehe Quelltext, `STANDARD`) | – |

## Updates

Nach jeder neuen Version die Zeichenfolge hinter `@` in der Ressource durch die Kennung des neuen Stands (Commit) ersetzen.

Änderungen: siehe [CHANGELOG.md](CHANGELOG.md).
