# Rekuperatora priekšsildīšanas kalkulators

Tīmekļa kalkulators, kas aprēķina rekuperatora elektriskā priekšsildītāja (sildīšana līdz −5 °C) elektrības patēriņu par jebkuru dienu, mēnesi vai gadu 12 Latvijas pilsētās, kā arī salīdzina plākšņu rekuperatoru ar rotācijas rekuperatoru (t. sk. free cooling režīmā).

**Atvērt:** https://keziksdmitrijs-byte.github.io/preheat-calc/

## Dati

Stundas gaisa temperatūra 2 m augstumā, 01.01.2016.–31.12.2025., Open-Meteo vēsturisko laikapstākļu arhīvs (ECMWF IFS / ERA5 / ERA5-Land; avots — ECMWF, Copernicus Climate Change Service).

| Fails | Saturs |
|---|---|
| `data.js` | dienas ar t < −5 °C: Σρ·ΔT, stundas, min. t; mēnešu vidējās t |
| `daily.js` | diennakts vidējā temperatūra |
| `cool.js` | free cooling nakts stundas (22:00–07:00, 15–18 °C) |
| `hourly.txt` | visas stundas temperatūras (base64, 1 baits = (t+50)×2) |

Lapa darbojas bez servera — pietiek ar GitHub Pages vai jebkuru statisku hostingu.
