# Architecture — INSTRUMENT.TestSet

← [Manual and Artifacts](INDEX.md)

4 models, 2 command tables, ports 16300 to 16303.

```
INSTRUMENT.TestSet/
  thing.json          roles on the bench (authored)
  gui/                TestSet.json TestSet.probe.json
  <Model>/            <Model>.gui and <Model>.api.json ; with a table also .komand, .scpi.json, commands_tree.md, SOURCES.md
  Documentation/      wiki; SDK.md and SDK/ are generated
```

Models: 8960, E5515C, E5515E, Virtual_TestSet.

## Flow

1. DATABASE.server.BIM holds one part for each model. Its panel generator writes the files here.
2. `_komand/generate_device_apis.py` writes each `api.json` from the model table, or from the donor `E5515C`.
3. The images of NODE.BareMetal, DISCOVERY.Engine and WEB.OsApi copy the library.
4. The orchestrator stamps one panel for each discovered box and publishes it retained.
5. A press reaches KOMAND on the bus. KOMAND writes SCPI to the write topic of the box. The VISA plugin does the exchange.
6. KOMAND publishes the reply retained under `Reading/<command>`.

## SDK pages

`_komand/family_sdk_docs.py` writes `README.md`, `SDK.md` and one page for each model. The box connectors on each page come from the BIM part.
