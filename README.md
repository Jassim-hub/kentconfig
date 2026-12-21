# Kilax App Remote Config

This repository holds the remote configuration file for the Kilax app.

## Configuration File: `kilax_config.json`

### `trailer_mode`

Controls whether the app is in **Trailer Mode** (maintenance/preview mode).

| Field | Type | Description |
|-------|------|-------------|
| `enabled` | boolean | Set to `true` to enable trailer mode, `false` for normal operation |
| `message` | string | Message shown to users when trailer mode is active |
| `scheduled_end_time` | string | Optional ISO 8601 datetime when maintenance ends (can be empty) |

### What Trailer Mode Does

When `trailer_mode.enabled` is `true`:

- ✅ Movie cards and series cards remain visible
- ✅ Trailer playback works normally
- ❌ Full movie/episode streaming is disabled (Play buttons hidden)
- ❌ Episode lists are hidden entirely
- ❌ Download buttons are hidden
- ❌ Downloads tab is hidden from navigation

### Example — Enable Trailer Mode

```json
{
  "trailer_mode": {
    "enabled": true,
    "message": "Kilax is currently in preview mode. Full streaming will be available soon!",
    "scheduled_end_time": "2026-12-31T23:59:00Z"
  },
  "last_updated": "2026-12-21T00:00:00Z"
}
```

### Example — Disable Trailer Mode (Normal Operation)

```json
{
  "trailer_mode": {
    "enabled": false,
    "message": "",
    "scheduled_end_time": ""
  },
  "last_updated": "2026-12-21T00:00:00Z"
}
```

## Config URL

The app fetches this file from:

```
https://raw.githubusercontent.com/Jassim-hub/kentconfig/main/kilax_config.json
```
