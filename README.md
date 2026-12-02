# UJL Tools

Windows `.exe` tool that retrieves real street addresses inside a square (`bottom_left` → `top_right`) using **Mapbox Geocoding v6**, with `UJL-XXXXX-XXXXX-XXXXX` license key gating and automatic updates from [danielgoncalves01/UJL-Tools](https://github.com/danielgoncalves01/UJL-Tools).

## Download & Run

1. Download **`UJL Tools.exe`** from [Releases](https://github.com/danielgoncalves01/UJL-Tools/releases/latest).
2. Double-click **`UJL Tools.exe`**. On first run it creates `settings.json` automatically and prompts for your license key (`UJL-XXXXX-XXXXX-XXXXX`).
3. Edit `settings.json` with your Mapbox token and coordinates:

```json
{
  "license_key": "UJL-XXXXX-XXXXX-XXXXX",
  "mapbox_token": "pk.YOUR_MAPBOX_ACCESS_TOKEN",
  "bottom_left": {
    "latitude": 40.70,
    "longitude": -74.02
  },
  "top_right": {
    "latitude": 40.73,
    "longitude": -73.99
  },
  "amount": 25,
  "output_file": "addresses.csv"
}
```

## Auto-Updates

Every time `UJL Tools.exe` starts, it checks `danielgoncalves01/UJL-Tools` for a newer GitHub Release, downloads the updated `UJL Tools.exe`, replaces itself, and restarts automatically.
