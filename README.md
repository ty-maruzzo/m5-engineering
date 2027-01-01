# LILITH

**Can one Apple M5 Mac run a local AI assistant while you design a part or play a game?**

LILITH measures how much work one Mac can do, first with each application running alone and then with applications sharing the machine. The study covers the tested configuration only.

**Status** · Planning. No measurements have been published.

## Experiment index

| Area | First question | Status |
| --- | --- | --- |
| [Local AI](experiments/ai/01-local-inference/) | How quickly does a local model generate text? | Ready to set up |
| [Engineering](experiments/engineering/) | How long does a fixed CAD assembly take to rebuild? | Planned |
| [Gaming](experiments/gaming/) | How smoothly does a repeatable scene run? | Planned |
| [Concurrent workloads](experiments/concurrent/) | How much does each task slow down when AI and CAD run together? | Planned |
| [Power and thermals](experiments/efficiency/) | Does performance hold up over a sustained session? | Planned |
| [Creative work](experiments/creative/) | How long does a batch of RAW photos take to export? | Optional |

## Run the first test

1. Fill in the [machine record](docs/hardware.md) and read the [measurement rules](docs/methodology.md).
2. Open the [local inference test](experiments/ai/01-local-inference/). Choose a model that fits the Mac and record its settings.
3. Open the test's CSV in Numbers, Excel or LibreOffice Calc. Enter one row per attempt and export as UTF-8 CSV with the same filename.
4. Write the result in the test README. Link any chart next to the result and update the index above.

For another test, duplicate the [experiment template](templates/experiment/) inside its subject folder. Name it with a number and a short description, such as `01-assembly-rebuild`. Use GitHub Desktop to review changes before committing.

[Study reports](reports/) collect findings across experiments. Each experiment folder holds its own evidence.
