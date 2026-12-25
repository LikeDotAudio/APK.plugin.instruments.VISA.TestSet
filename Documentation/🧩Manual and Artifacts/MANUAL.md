# Manual: TestSet instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 4 radio communication test sets for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The radio test set must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: E5515C, Virtual_TestSet.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.TestSet/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

To run the virtual test set, use these steps.

1. Go to `INSTRUMENT.TestSet/Virtual_TestSet/`.
2. Run `python3 virtual_test_set.py --no-mqtt` to serve only the SCPI socket.
3. Add `--scpi-host 127.0.0.1` to keep the socket on this computer.

> **CAUTION:** By default the socket listens on all network interfaces.

## Operate

1. Find the test set in the OS Instruments tab.
2. Open its touch panel.
3. Push CONNECT CALL to start a call.
4. Push END CALL to stop the call.
5. Open the SETUP tab to reset the unit.
6. For a software test, run the virtual test set (see Install and start).

## Screen description

The first tab has CONNECT CALL, END CALL and a speech echo switch.

![The E5515C panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-E5515C.png)

*The E5515C panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The speech echo switch does nothing on the virtual set | `Virtual_TestSet` declares no `Set_Speech_Echo_State`, so KOMAND borrows the E5515C form | Do not expect an echo from the emulator |
| The virtual set does not appear on the bus | The `paho-mqtt` module is missing, or `--no-mqtt` is set | Install it, or use the TCP socket |
| Port 16303 is busy | Another process holds the port | Use `--scpi-port` with a free port |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- No TestSet library declares a trace query, so the system records no trace (ROAD-3559).
- Most E5515C commands have no verification.
- The virtual set makes synthetic numbers. Do not use them as measurements.
