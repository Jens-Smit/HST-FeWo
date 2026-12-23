# FeWo-Website (Userwebsite)

Statische Userwebsite für die Hansestadt Stralsund FeWo, umgesetzt als Single-Page
(`index.html`) im vorgegebenen Design (Tailwind CSS, Playfair Display & Inter).

## Zimmerdaten im Backend änderbar

Alle fachlichen Inhalte werden nicht hartkodiert in der HTML-Datei gepflegt,
sondern zur Laufzeit aus einer Datenquelle geladen:

- **Statischer Betrieb (z. B. GitHub Pages):** `data/rooms.json`
- **Backend-Betrieb (HotelManagementSystem REST API):** In `config.js` die Variable
  `window.FEWO_API_BASE` auf die Basis-URL der API setzen, z. B.
  `window.FEWO_API_BASE = 'https://pms.example.com'`. Die Website ruft dann
  zuerst `GET {FEWO_API_BASE}/api/rooms` ab und fällt bei Fehlern auf
  `data/rooms.json` zurück.

### Datenmodell (`data/rooms.json`)

```json
{
  "property": { "name": "...", "subtitle": "...", "address": "...", "highlights": [] },
  "pricing": { "pricePerNight": 95, "cleaningFee": 65, "maxGuests": 2, "includedText": "..." },
  "rooms": [
    {
      "id": "z1",
      "title": "Zimmer 1 – Hafenblick",
      "sizeSqm": 42,
      "maxGuests": 2,
      "pricePerNight": 95,
      "cleaningFee": 65,
      "image": "https://...",
      "imageFallback": "https://placehold.co/...",
      "shortDescription": "...",
      "description": "...",
      "amenities": ["... Freitext ..."],
      "features": ["... Freitext ..."],
      "available": true
    }
  ]
}
```

- `amenities`: Eckdaten als Freitext (werden als Badges auf der Zimmerkarte gerendert)
- `features`: Ausstattungsliste als Freitext (Modal „Ausstattung")
- `pricePerNight` / `cleaningFee` können pro Zimmer überschrieben werden und
  greifen im Preisrechner, in der Preisübersicht und im Modal
- Zimmer mit `"available": false` können in der Logik ausgeblendet werden

## Dateien

- `index.html` – die komplette Website (Design + Logik)
- `config.js` – optionaler API-Endpunkt (`FEWO_API_BASE`)
- `data/rooms.json` – Zimmer-, Preis- und Inhaltsdaten (Backend-Datenquelle)
