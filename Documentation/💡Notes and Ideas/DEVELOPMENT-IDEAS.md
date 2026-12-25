# Development ideas — INSTRUMENT.TestSet

← [Notes and Ideas](INDEX.md)

These are directions that the code and its history show. They are not a plan. Roadmap items live only in the APK.audio `roadmap.htm`.

## A test without hardware

`virtual_test_set.py` serves a raw SCPI socket and bus topics, with a small jitter in the readings.

## One donor for three mainframes

8960, E5515C and E5515E share one command architecture.
