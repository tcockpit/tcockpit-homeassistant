# TCockpit für Home Assistant

Offizielle HACS-Integration für [TCockpit](https://tcockpit.de) — Sensoren und Steuerung für Tesla-Fahrzeuge, optional Energy Site und Wall Connector (nur Anzeige).

## Version 0.5.0

Braucht den TCockpit-Server mit HA-API **v5** (live seit 13.12.2026). Neue Sensoren je Fahrzeug, alle 5 Minuten aktualisiert, Werte genau wie in der App:

- **Letzte Fahrt:** Ende (mit Start/Ziel/Ladestopps als Attribute), Strecke, Dauer, Energie, Ø Geschwindigkeit, Max. Geschwindigkeit, Kosten, gespart durch Gratisladen, gratis geladene Energie
- **Letzte Ladung:** Ende (mit Ladestand von/bis, Ort, Anbieter als Attribute), Energie, aktive Ladezeit, Ø Ladeleistung, Max. Ladeleistung, Kosten (Supercharger mit Tesla-Rechnung, sonst Fahrzeugpreis), Art (AC / Supercharger / anderer Schnelllader)
- **Smart Laden** (nur wenn in der App verfügbar): an/aus, Status, Ziel-Ladestand, Abfahrt als Attribut
- **Effizienz:** Effizienz letzte Fahrt (%), Effizienz letzte Reise (%), Verbrauch letzte Fahrt (Wh/km); 100 % = so sparsam wie bei Tempo, Temperatur und Höhenprofil möglich (effizienter Wert als Attribut)
- **Steuerung** (nur mit Schlüssel „Steuern erlauben“): Schalter **Gastmodus**, Auswahl **Überhitzungsschutz Grenze** 30/35/40 °C. Befehle laufen wie in der App über die TCockpit-Warteschlange und gehen nur raus, wenn du sie in HA auslöst.
- **Überhitzungsschutz Grenze** als Sensor (°C, wie vom Auto gemeldet), wenn der Schlüssel nur lesen darf
- Sensoren nur lesend, Abfragen wecken das Auto nie. Mit älterem Server bleiben die neuen Sensoren einfach weg.

## Version 0.4.2

- Fix: `TPMS_WARN` fehlte in `binary_sensor.py` → NameError, **keine** Binary-Sensoren geladen (online/Status, Türen, Fenster, TPMS). Unique-IDs unverändert (`{vin}_online` usw.).

## Version 0.4.1

- Wall Connector: **Zustand** als Enum mit DE/EN-Übersetzung (Fleet-Codes wie HA-Core **Tessie**: 0 Startet, 1 Lädt, 2 Getrennt, **4 Verbunden**, …)
- Geräte-Info: Seriennummer (DIN), Modell **Wall Connector Gen 3**, Name wie Tessie
- Leistung in **kW** (2 Nachkommastellen), Mini-Negativwerte → 0 (kein „-0 W“)
- Icons `mdi:ev-station` / `mdi:car-electric`
- Entity-unique_ids unverändert (`{site}-{din}-wall_connector_*`); Anzeigename ggf. „Wall Connector“

## Version 0.4.0

- Alles aus 0.3.0, plus Fleet-Telemetrie/Befehle:
  - Homelink-Button, Boombox/Furz-Button
  - Valet-Modus und Geschwindigkeitsbegrenzung per **Service mit PIN** (PIN wird nie gespeichert)
  - Sitzkühlung (Select), automatische Sitz-/Lenkradklima (Switch)
  - Batterieheizung, Fahrer anwesend, TPMS-Warnungen, Pack V/A, Modul-Temperaturen
  - Phantomverbrauch / Standverlust (30 Tage) aus der TCockpit-DB
  - Software-Update installieren via `schedule_software_update` (wenn Key Steuerung erlaubt)
  - Ladekabelschloss-**Status** (Latch) bereits in 0.3; kein eigener Lock-Befehl bei Tesla
- Energy Site + Wall Connector: **read-only** in HA; braucht Scope `energy_device_data` nach Re-Login in der App
- Öffnen nur mit **Entriegeln erlauben**; Lesen weckt nie

## Installation (HACS)

1. HACS → ⋮ → Benutzerdefinierte Repositories → `https://github.com/tcockpit/tcockpit-homeassistant` (Typ: Integration)
2. TCockpit installieren / auf **v0.5.0** aktualisieren → Home Assistant neu starten
3. Einstellungen → Geräte & Dienste → Integration hinzufügen → TCockpit
4. API-Schlüssel aus der App: **Mehr → Home Assistant**

## Energy / Wallbox

Scopes müssen in der Tesla-Developer-App freigeschaltet sein **und** Michael muss in der TCockpit-App **erneut bei Tesla anmelden**. Nur Portal-Freigabe reicht nicht — der gespeicherte Token bekommt die Scopes erst beim Re-Login. Ohne Scope bleiben Energy-Entitäten leer.

## Services (PIN)

- `tcockpit.valet_mode` — `vin`, `enabled`, `pin` (4–8 Ziffern)
- `tcockpit.speed_limit` — `vin`, `action` (`activate` / `deactivate` / `clear_pin`), `pin` (4 Ziffern)
- `tcockpit.send_command` — beliebiger Allowlist-Befehl inkl. Parameter

## Nicht möglich (ehrlich)

- **Dashcam** als eigener Sensor: kein Fleet-Telemetry-Feld (nur schwaches `CenterDisplay`)
- **Schlüsselloses Fahren** (Tessie): kein äquivalenter Fleet-Befehl / Telemetrie-Flag
- **Ladekabel verriegeln/entriegeln** als Befehl: Tesla bietet nur Latch-Status, keinen Lock-Command
- Energy-Steuerung (Storm Watch etc.): bewusst HA-Anzeige only

## Lizenz

MIT — siehe LICENSE.

---

# TCockpit for Home Assistant

Official HACS integration for [TCockpit](https://tcockpit.de) — sensors and controls for Tesla vehicles, optional Energy Site and Wall Connector (display only).

## Version 0.5.0

Needs the TCockpit server with HA API **v5** (live since 13 Dec 2026). New sensors per vehicle, refreshed every 5 minutes, values exactly as in the app:

- **Last trip:** end (start/destination/charging stops as attributes), distance, duration, energy, Ø speed, max. speed, cost, saved through free charging, free charged energy
- **Last charge:** end (SoC from/to, site, operator as attributes), energy, active charging time, Ø charging power, max. charging power, cost (Supercharger from the Tesla invoice, otherwise the vehicle price), type (AC / Supercharger / other DC)
- **Smart charging** (only when available in the app): on/off, status, target SoC, departure as attribute
- **Efficiency:** efficiency last trip (%), efficiency last journey (%), consumption last trip (Wh/km); 100 % = as efficient as possible for the speed, temperature and elevation (efficient value as attribute)
- **Controls** (only with an API key that allows control): **Guest mode** switch, **Cabin overheat protection limit** select 30/35/40 °C. Commands go through the TCockpit queue like in the app and are only sent when you trigger them in HA.
- **Cabin overheat protection limit** as a sensor (°C, as reported by the car) for read-only keys
- Sensors are read-only, polling never wakes the car. With an older server the new sensors are simply not created.

## Version 0.4.0

- Everything from 0.3.0, plus Fleet telemetry/commands:
  - Homelink button, boombox/fart button
  - Valet mode and speed limit via **PIN services** (PIN never stored)
  - Seat cooling (select), auto seat/steering climate (switches)
  - Battery heater, driver present, TPMS warnings, pack V/A, module temps
  - Phantom drain / idle loss (30d) from the TCockpit DB
  - Software update install via `schedule_software_update` when the key allows control
  - Charge cable latch **status** (from 0.3); Tesla has no lock command
- Energy Site + Wall Connector: **read-only** in HA; needs `energy_device_data` after app re-login
- Opening actions need **Allow unlock**; reading never wakes the car

## Install (HACS)

1. HACS → ⋮ → Custom repositories → `https://github.com/tcockpit/tcockpit-homeassistant` (Integration)
2. Install / update to **v0.4.0** → restart Home Assistant
3. Settings → Devices & services → Add → TCockpit
4. API key from the app: **More → Home Assistant**

## Energy / Wall Connector

Scopes must be enabled on the Tesla developer app **and** Michael must **re-login to Tesla in the TCockpit app**. Portal approval alone does not update the stored token. Without the scope, energy entities stay empty.

## PIN services

- `tcockpit.valet_mode` — `vin`, `enabled`, `pin`
- `tcockpit.speed_limit` — `vin`, `action` (`activate` / `deactivate` / `clear_pin`), `pin`
- `tcockpit.send_command` — any allowlisted command

## Not available

- Dedicated **dashcam** sensor (no Fleet Telemetry field)
- Tessie **keyless driving** equivalent
- Charge cable **lock/unlock command** (latch status only)
- Energy site controls (display only by design)

## License

MIT — see LICENSE.
