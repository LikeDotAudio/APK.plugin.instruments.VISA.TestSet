# Contracts: INSTRUMENT.TestSet

Every entry, one by one: [Command tables](COMMAND-TABLES.md).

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
| `…/<Dev>/Reading/<command>` | out | yes (the `Virtual_TestSet` emulator publishes it not retained) | the split reply |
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
| `--serial` | `VTS-0001` |
| `--test` | off; runs the self-test and exits |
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

## Model folders

A model is a folder that holds `<Model>.gui`. This family has 4. Every folder has `<Model>.gui` and `<Model>.api.json`; the table lists the other files.

| Model | Other files |
|---|---|
| `8960` | `SOURCES.md` |
| `E5515C` | `E5515C.komand`, `E5515C.scpi.json`, `SOURCES.md`, `commands_tree.md` |
| `E5515E` | `SOURCES.md` |
| `Virtual_TestSet` | `SOURCES.md`, `Virtual_TestSet.komand`, `Virtual_TestSet.scpi.json`, `commands_tree.md`, `virtual_test_set.py` |

`<Model>.scpi.json` is the SCPI tree of the model (`_komand/schemas/scpi.schema.json`, checked by `_komand/scpi_paths.py`). Keys used here: `manual`, `model`, `optional`, `roots`, `unresolved`.

## Argument and reply vocabulary of the command tables

- `arg` / `args` keys: none.
- argument `kind` values: none.
- `returns` keys: `count`, `type`; `returns.type` values: `BOOL`, `CRD`, `NR1`, `NR3`.
- `utopia` marks (the `UTOPIA` stacked read, `_komand/generate_device_apis.py:450`): none.

## Panel field contract

Keys and values that the files in `gui/` carry, with the line of the first use in that file. The reader column names one place in the code that uses the key.

### `gui/TestSet.json` (171 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :15, `_GuiActuator` :33, `_GuiSwitch` :86.
- `komand_type`: `do` :48, `set` :112.
- `sub_path`: `TestSet` :2.
- `command`: `Connect_Call` :50, `End_Call` :71, `Reset` :139, `Set_Speech_Echo_State` :114.
- `input_name`: `value` :115.

### `gui/TestSet.probe.json` (61 lines)

- Widget `type`: `OcaBin` :3, `OcaBlock` :12, `OcaTable` :36, `_GuiSweepStatus` :22.
- HTTP endpoints: `/api/discovery/sweep` :27.
- Bus topics: `APK.audio/Gui/CapturePoints/TestSet` :40; `APK.audio/System/CapturePoints/Sweep` :26.

| Key | First use | A reader |
|---|---|---|
| `command` | `gui/TestSet.json:50` | `AUDIO.komand/src/models.rs:31` |
| `enable` | `gui/TestSet.json:47` | `AUDIO.komand/src/models.rs:25` |
| `endpoint` | `gui/TestSet.probe.json:27` | `WEB.Frontend-Assets/SRC/FrontEnd/libControl/special/SweepStatus/SweepStatus.jsx:44` |
| `input_name` | `gui/TestSet.json:115` | `AUDIO.komand/src/models.rs:33` |
| `komand_handler` | `gui/TestSet.json:46` | `WEB.Frontend-Assets/SRC/FrontEnd/comMQTT/MqttProvider.jsx:82` |
| `komand_type` | `gui/TestSet.json:48` | `AUDIO.komand/src/models.rs:27` |
| `sub_path` | `gui/TestSet.json:49` | `AUDIO.komand/src/models.rs:29` |

## Virtual_TestSet emulator

Bus base `APK.audio/System/Protocols/visa/Device/TestSet/Virtual_TestSet/<dev>` (`Virtual_TestSet/virtual_test_set.py`).

| Topic under the base | Direction | Retained | Payload |
|---|---|---|---|
| `model`, `vendor`, `serial`, `status` | out | yes | text; `status` is `online` or `offline` (`:266`, `:311`) |
| `Reading/<command>` | out, once a second | no | `Get_Call_Status`, `Get_Rf_Power`, `Get_Ber`, `Get_Evm`, `Get_Audio_Freq`, `Get_Audio_Level`, `Get_Thd`, `Get_Sinad` (`:276`) |
| `Write` | in | no | bare SCPI, or JSON with `command` or `scpi` (`:286`) |
| `Read` | out | no | the reply to a query (`:303`) |

SCPI over TCP on port 16303: one command per line, latin-1. Commands: `*IDN?`, `*OPC`, `*OPC?`, `*CLS`, `*RST`, `*WAI`, `CALL:PCON`, `CALL:END`, `CALL:STAT?`, `SOUR:RF:POW <dBm>`, `MEAS:RF:POW?`, `MEAS:BER?`, `MEAS:EVM?`, `SOUR:AUD:FREQ[?]`, `SOUR:AUD:LEV <V>`, `MEAS:AUD:LEV?`, `MEAS:AUD:THD?`, `MEAS:AUD:SINA?`. Any other line returns `ERR_COMMAND_NOT_SUPPORTED`.

Known gaps: the `CALL:` commands are compared as exact upper-case strings (`:84`), so the long form `CALL:PCONnection` that `Virtual_TestSet.komand` names as `scpi` is refused; only `CALL:PCON`, `CALL:PCONNECTION`, `CALL:CONNECT` and `CALL:CONN` connect. A stacked `;:` message is not split.

## Audit coverage

Read (2026-12-24): `thing.json`, this page, and the parent library's Python tools, Rust crate and schemas. The 2 command table(s), the files in `gui/` and the `.scpi.json` files were analysed by script (keys, counts, values, line numbers), not read line by line; samples were read by eye. `<Model>.gui` and `api.json` files: counts and keys by script, a sample read. Not read: `README.md` (generated), `commands_tree.md`, most `SOURCES.md`, `.dxf` drawings and any spreadsheet. `virtual_test_set.py` was read in full.
