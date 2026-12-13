# Changelog

## 0.5.0 – 2026-12-13
- New (server HA API v5, `/api/ha/v1/vehicles/{vin}/summary`): last trip (end, distance, duration, energy, consumption, Ø speed, max. speed, cost, saved by free charging, free charged energy), last charge (end, energy, active charging time, Ø charging power, max. charging power, cost, type), Smart charging (enabled, status, target), cabin overheat protection limit (sensor for read-only keys).
- Efficiency: efficiency last trip (%), efficiency last journey (%), consumption last trip (Wh/km).
- Controls: Guest mode switch, Cabin overheat protection limit select (30/35/40 °C); only created when the API key allows control, commands only on user action.
- Summary polled every 5 minutes; read-only, never wakes the car; entities only created when the server supports API v5.
- Translations DE/EN, icons.

## 0.4.2 – 2026-11-09
- Fix binary_sensor platform (TPMS_WARN undefined).

## 0.4.1 – 2026-11-09
- Wall Connector enum state, Gen 3 device info, kW power, icons.

## 0.4.0
- Homelink, boombox, valet/speed-limit PIN services, seat cooling, auto climate, pack/TPMS/phantom, software install.
