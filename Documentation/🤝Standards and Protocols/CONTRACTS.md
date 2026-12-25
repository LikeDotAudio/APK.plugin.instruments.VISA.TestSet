# Contracts: INSTRUMENT.TestSet

← [Repo README](../../README.md)

Paths that start with `_komand/` or name another stack are in the parent repository or in the APK.audio tree. Line numbers are as of this page.

## `thing.json` (authored)

| Field | Value here |
|---|---|
| `family` | `TestSet` |
| `folder` | `INSTRUMENT.TestSet` |
| `roles` | source, inputs, metering, monitoring |
| `about` | Radio communication test sets. |
| `no_box` | `Virtual_TestSet`: it is APK.audio's software emulator (virtual_test_set.py), a SCPI socket and bus endpoint with nothing to plug in. |

Read by `_komand/family_sdk_docs.py` (`_komand/family_sdk_docs.py:391`) and by WEB.OsApi at `/api/instrument/families`.

## Family entry in the parent `manifest.json`

- `tab` = `13_TestSet`. The leading digit fixes the port lane (`_komand/generate_device_apis.py:159`).
- `bim.models`: 4 keys that map a model name to a BIM part.

## `<Model>.gui` (model record)

Schema: `_komand/schemas/gui.schema.json`. Required: `model`, `manufacturer`, `type`, `notes`. Keys used in this family: `model`, `manufacturer`, `type`, `notes`, `vocabulary`, `channels`, `domains`.
`manufacturer`, `type` and `notes` must agree with `_komand/knownDevices.json` (`_komand/generate_device_apis.py:75`).

## `<Model>.komand` (command table)

Schema: `_komand/schemas/komand.schema.json` and `command.schema.json`. Top level: `model`, `family`, `set`, `do`, `rig`, `nab`.
Each command: `scpi`, `description`; optional `scpiFast`, `arg`, `args`, `returns`, `group`, `subsystem`, `notes`, `unverified`, `alias_of`, `retired`, `retired_because`, `model_only`, `utopia`.
The AUDIO.komand agent loads the file (`AUDIO.komand/src/repository.rs:121`).

| Table | set | do | rig | nab | unverified | retired |
|---|---:|---:|---:|---:|---:|---:|
| E5515C | 7 | 5 | 2 | 22 | 36 | 0 |
| Virtual_TestSet | 3 | 6 | 1 | 10 | 0 | 0 |

## `<Model>.api.json` (generated)

Top level: `api_version`, `model`, `family`, `manufacturer`, `notes`, `inherited_from`, `service`, `transport`, `verb_mapping`, `summary`, `endpoints`. Do not edit it.

| Model | Port | Commands from | get | set | nab | rig | do |
|---|---:|---|---:|---:|---:|---:|---:|
| 8960 | 16300 | `E5515C` | 22 | 7 | 22 | 2 | 5 |
| E5515C | 16301 | own table | 22 | 7 | 22 | 2 | 5 |
| E5515E | 16302 | `E5515C` | 22 | 7 | 22 | 2 | 5 |
| Virtual_TestSet | 16303 | own table | 10 | 3 | 10 | 1 | 6 |

The port is `15000 + 13 * 100 + model index` (`_komand/generate_device_apis.py:115`). It is an address in the specification. No per-model process listens on it.

### HTTP (served by WEB.OsApi)

- `GET /api/instrument/api?model=<Model>&family=TestSet`: the whole command surface.
- `GET /api/instrument/TestSet/<Model>`, `…/<verb>/<command>`, `…/health`: descriptions only.
- `GET /api/instrument/status?protocol=visa&resource=…`: one discovered box and its write topic.
- `POST /api/instrument/send`: one SCPI command; the reply returns in the response.
- Each `api.json` also names `/ws/instrument/TestSet/<Model>` and `/run/apk/instruments/TestSet.<Model>.sock` (`_komand/generate_device_apis.py:195`).

### Instrument transport (outbound)

VISA resource templates for LAN, raw socket, HiSLIP, GPIB, USB and serial. Socket ports: raw SCPI 5025, HiSLIP 4880, VXI-11 111, telnet 5024 (`_komand/generate_device_apis.py:138`).

## Bus (MQTT)

| Topic | Direction | Retained | Payload |
|---|---|---|---|
| `APK.audio/Gui/Komands/TestSet/<Command>` | in | no | `{"command": …}` or a control value |
| `<control>/config` | in | as the panel sends it | `komand_handler`: `enable`, `komand_type`, `command`, `model`, `input_name`, `target` |
| `APK.audio/System/Protocols/visa/Device/TestSet/<Model>/<Dev>/Write` | out to the box | no | SCPI text |
| `…/<Dev>/Reading/<command>` | out | yes | the split reply |
| `APK.audio/System/Gui/Panels/<device>` | out | yes | the stamped panel |

KOMAND never acts on a retained publish (`AUDIO.komand/src/mqtt.rs:10`). The device root is defined at `PLUGIN.VISA/SRC/src/bus_topics.rs:28`. Panels are published at `ORCHESTRATOR.hunter.VISA/src/instruments/present.rs:183`.

## Panel files (`gui/`)

Files: `TestSet.json`, `TestSet.probe.json`.

- `TestSet.json`: an OCA-style tree (`OcaBin`, `OcaBlock`, fields). The orchestrator stamps it once per device.
- Commands that the panel files name: `Connect_Call`, `End_Call`, `Reset`, `Set_Speech_Echo_State`.

The panels and tables come from the BIM part (ROAD-3565). `generate_panels.py --check` in DATABASE.server.BIM compares them.

## `virtual_test_set.py` command line

| Argument | Default |
|---|---|
| `--scpi-port` | 16303 |
| `--scpi-host` | `0.0.0.0` |
| `--mqtt-host` | `127.0.0.1` |
| `--mqtt-port` | 1883 |
| `--dev-name` | `Dev0` |
| `--serial` | a fixed test serial |
| `--no-mqtt`, `--no-scpi` | off |

Defined at `Virtual_TestSet/virtual_test_set.py:358`. It publishes `model`, `vendor`, `serial` and `status` retained, and it listens on `…/Write` (`Virtual_TestSet/virtual_test_set.py:243`).

## Checks

- `python3 _komand/generate_device_apis.py --check`
- `python3 _komand/family_sdk_docs.py --check TestSet`
- `_komand/check.sh` runs all checks of the library.

## External standards

- SCPI-99: header paths, short forms and the `;` path rule (`_komand/scpi_paths.py`).
- IEEE 488.2: common commands such as `*IDN?`; `*IDN?` goes last in a stacked message.
- VISA resource strings for LAN, GPIB, USB and serial.
