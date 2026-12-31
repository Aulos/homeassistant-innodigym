# Innodigym for Home Assistant

[![GitHub Release](https://img.shields.io/github/v/release/Aulos/homeassistant-innodigym)](https://github.com/Aulos/homeassistant-innodigym/releases)
[![HACS Compatible](https://img.shields.io/badge/HACS-Compatible-41BDF5)](https://hacs.xyz/)

Home Assistant custom integration for **Innodigym** smart cable gyms (P1 Max / P1 Plus / P1 Lite).

It connects to a small local bridge service (**`innodigym-web`**) running on a computer with Bluetooth, using HTTP + Server-Sent Events over your LAN. Home Assistant never needs Bluetooth hardware or BLE proxies for the gym, and both the web UI and Home Assistant can view telemetry at the same time.

## Architecture

```text
Home Assistant (any machine on your LAN)
    │  HTTP commands + SSE push (/api/events)
    ▼
innodigym-web bridge (PC with Bluetooth, default port 8080)
    │  Bluetooth Low Energy (GATT service FFF0, FFF1/FFF2)
    ▼
Innodigym P1 gym
```

Keeping BLE exclusively in `innodigym-web` avoids two clients fighting over the gym's single BLE connection. Every Home Assistant command also passes through the bridge's safety guards (e.g. weight/mode changes are refused while motor resistance is loaded or outside the machine's own min/max limits).

## Installation

### HACS or Home Assistant Marketplace (recommended)

1. Add this repository as a **custom repository** (`Integration` category):
   - Repository URL: `https://github.com/Aulos/homeassistant-innodigym`
   - Or click: [![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Aulos&repository=homeassistant-innodigym&category=integration)
2. Click **Download** (uses GitHub release `0.1.0` or newest release).
3. **Restart Home Assistant**.
4. Go to **Settings → Devices & Services → Add Integration → Innodigym**.

### Manual installation

Copy `custom_components/innodigym` into your Home Assistant config's `custom_components` directory (so you have `/config/custom_components/innodigym/manifest.json`) and restart Home Assistant.

## Bridge setup (on the PC with Bluetooth)

The bridge comes from the `innodigym-ble` Python project (`innodigym-web` CLI, requires Python 3.10+ and `aiohttp`):

```bash
# On the machine connected via Bluetooth to the gym:
innodigym-web --host 0.0.0.0 --port 8080 -n "P1 Plus"
```

Or auto-connect to a specific BLE MAC:

```bash
innodigym-web --host 0.0.0.0 --port 8080 --address AA:BB:CC:DD:EE:FF -n "P1 Plus"
```

Notes:
- `--host 0.0.0.0` is needed so Home Assistant on a different machine can reach the bridge (default binds `127.0.0.1` localhost only).
- Close the vendor phone app (INNODIGYM / VT Fit) so it doesn't hold the gym's BLE link.
- The bridge has **no login/password** — run it only on a trusted home LAN.

## AI Assistant Tool Provider (native in v0.2.0+)

This integration registers its own **LLM API** (`llm.async_register_api`) named **Innodigym**, so it shows up natively in your AI assistant's **Tool Providers** list — right next to **Device control** (built-in Assist API) and any MCP-based entries like Music Assistant's. No external MCP server process is required.

How to enable it:
1. Update this integration to **0.2.0** or newer in HACS / Marketplace and **restart Home Assistant**.
2. Open your conversation agent's settings (the page with **Tool Providers**) and tick the **Innodigym** chip (you can keep **Device control** selected too for lights/other devices).

Tools exposed to the assistant (`innodigym__` prefix):

| Tool | What it does | Safety |
|---|---|---|
| `innodigym__get_status` | Connection, load state, mode, target weight per cable, live force, rep counters, volume, machine min/max limits | Read-only |
| `innodigym__measure_workout` | Observes live telemetry for `duration_s` seconds (default 5, 1–15) and returns peak force and **rep deltas** for that window | Read-only |
| `innodigym__set_weight` | Sets target weight per cable (`weight_kg`) and `mode` (`standard`, `eccentric`, `chain`, `speed`) | Only works while **unloaded**; never engages tension |
| `innodigym__unload` | Immediately removes motor resistance (`05 02`) | Safe stop |
| `innodigym__load` | Engages motor resistance remotely (`05 04`) — hardware-verified on P1 Plus | Requires `confirm: true` parameter from model, bridge started with `--allow-load`, not already loaded, fresh telemetry |
| `innodigym__set_volume` | Buzzer volume `0`–`10` (0 = mute) | Bridge-validated |

Tool refusals (e.g. "Machine reports LOADED") are returned to the model via `llm.ToolResult(error=True)` with the bridge's message so the assistant can explain why in the conversation's language.

**Bonus — also served over Home Assistant's MCP Server:** because it is a standard registered LLM API, HA's built-in **MCP Server** integration automatically serves it over Streamable HTTP at `/api/mcp/<api_id>` (`api_id` = `innodigym-<entry_id>`) — useful for connecting external AI clients to HA's auth.

## Guided Workouts (v0.3.0+ — requires bridge with `/api/workout/*` endpoints)

In addition to live gym control, the bridge supports **guided workout sessions** (starter plans, custom plans saved on the bridge, automatic weight changes between sets while unloaded, rep counting from cumulative counter deltas, rest timers, optional opt-in auto-unload, and session history).

Version 0.3.0 adds Home Assistant entities and Tool Provider tools for workouts:

**New sensors (available whenever bridge HTTP is reachable, even when gym BLE is idle):**
- **Workout state** — enum sensor (`idle`, `ready`, `active`, `rest`, `completed`) with attributes `plan_name`, `exercise_name`, `set_in_exercise`, `exercise_set_count`, `target_weight_kg`, `target_reps`, `reps_done`, `rest_remaining_s`, `target_reached`, `paused`, `sets_done_count`, `message`.
- **Workout set reps** — live reps done in the current set.

**New native LLM / Tool Provider tools (`innodigym__` prefix):**
- `innodigym__list_workouts` — lists starter presets and saved plans (IDs and structure) plus recent sessions and current workout state.
- `innodigym__start_workout` — starts a plan by `plan_id` or a custom `plan` JSON object (`name`, `exercises` with `name`, `mode`, `weight_kg` per cable, `reps`, `sets` count or list, `rest_s`); optional `auto_set_weight` (default true) and `auto_unload_on_target` (default false).
- `innodigym__control_workout` — `action`: `skip_rest`, `finish_set` (unload + log set), `pause`, `resume`, `skip_set`, `skip_exercise`, `stop` (unload if loaded + save partial session), `dismiss`.

Example prompts to a Tool-Provider-enabled assistant (e.g. Polish):
- *"Jakie plany treningowe mam dostępne? Zacznij Starter Push."*
- *"Stwórz trening: 3 serie po 8 powtórzeń wyciskania po 8 kg i 3 serie po 10 przyciągania po 5 kg, przerwy 60 s, i zacznij go."*
- *"Pomiń przerwę"* / *"Zakończ serię"* / *"Zatrzymaj trening"*.

**Safety model of workouts:**
- Workouts **never auto-load motor tension**. User starts each set with the physical handle button (or an explicit Load call they asked for).
- Weight changes happen **only while unloaded** (between sets / during rest); bridge `set_weight` guards still refuse while loaded or outside machine limits.
- Stopping a workout or finishing a set early uses Unload (`05 02`) and saves completed sets to bridge history (persisted on the bridge host; in the Innodigym Bridge App v0.2.0+ under `/data` so it survives updates).

## Configuration flow

In Home Assistant: **Settings → Devices & Services → Add Integration → Innodigym**, then enter your bridge URL (e.g. `http://192.168.1.100:8080`). If you later move the bridge, use the integration's **⋮ menu → Reconfigure** to update the URL without re-creating entities.

## Entities (one device per bridge)

All entities have friendly names prefixed with the device name (e.g. `Innodigym P1 Plus …`):

- **Binary sensors**
  - Machine BLE connection — connectivity state between bridge and gym
  - Resistance loaded — `Loaded` / `Idle (unloaded)` in UI (`unavailable` on BLE disconnect, never a stale safe reading)
- **Sensors**
  - Left force / Right force (kg, statistics)
  - Left reps / Right reps (`total_increasing`)
  - Resistance mode (`standard`, `eccentric`, `chain`, `speed`)
  - Left / Right position (diagnostic, enabled by default)
  - Velocity (diagnostic, disabled by default)
- **Numbers**
  - Target weight (per cable) — kg, limits taken from the gym's own reported min/max, step 0.5
  - Buzzer volume — 0–10 slider (0 = mute)
- **Select**
  - Mode — `standard`, `eccentric`, `chain`, `speed`
- **Buttons**
  - **Unload (stop resistance)** — sends `05 02` to cut motor resistance. Safe direction.
  - **Load resistance (05 04)** — hardware-verified on P1 Plus. Only available when the bridge is started with `--allow-load`, the gym is connected, and it is currently unloaded.
  - **Reconnect gym (BLE)** — re-establishes the bridge's BLE connection if the gym link dropped.

## Remote Load safety

- By default **remote Load is disabled in the bridge**. Without `--allow-load` on `innodigym-web`, the Home Assistant Load button stays `unavailable`.
- Even with `--allow-load`, the bridge enforces: explicit confirmation payload (`{"confirm": true}`, which this integration sends on button press), machine connected, **not already loaded**, and **fresh telemetry (< 5 s old)**.
- Starting resistance with the **physical handle button** remains the recommended way to work out. Never expose the Load button to voice assistants.

### Extra Lovelace confirmation dialog for Load

If you want a confirmation popup before `button.press` fires `05 04`:

```yaml
type: button
name: Load resistance
icon: mdi:weight-lifter
tap_action:
  action: perform-action
  perform_action: button.press
  target:
    entity_id: button.innodigym_p1_plus_load_resistance_05_04
  confirmation:
    text: Apply motor resistance now? Hold the handle or stand clear of cables.
```

## Automation examples

### Auto-unload after 3 minutes continuously loaded

```yaml
automation:
  - alias: Innodigym auto-unload after 3 min loaded
    triggers:
      - trigger: state
        entity_id: binary_sensor.innodigym_p1_plus_resistance_loaded
        to: "on"
        for: "00:03:00"
    actions:
      - action: button.press
        target:
          entity_id: button.innodigym_p1_plus_unload_stop_resistance
```

### Safe scripted weight preset (refuses politely if you're mid-rep)

Weight changes are blocked by the gym bridge while resistance is loaded; from automations such a refusal raises `HomeAssistantError` and stops the step. Guard presets with a condition:

```yaml
script:
  gym_15kg_standard:
    sequence:
      - condition: state
        entity_id: binary_sensor.innodigym_p1_plus_resistance_loaded
        state: "off"
      - action: select.select_option
        target:
          entity_id: select.innodigym_p1_plus_mode
        data:
          option: standard
      - delay: "00:00:00.5"
      - action: number.set_value
        target:
          entity_id: number.innodigym_p1_plus_target_weight_per_cable
        data:
          value: 15
```

## Running unit tests (no Home Assistant required)

```bash
pip install aiohttp
python -m unittest discover -s tests -v
```

## License

MIT
