## Runtime Memory

A directory structure that has been run at least once is shown below. 

```bash
|---- main.py
|---- istock_dataset
     |---- lizard
         |---- _memory.yaml
         |---- 93217191.jpg
         |---- ...
```
A `_memory.yaml` file exists under each flag-named file (e.g. lizard), which records the set of image IDs under the current folder, effectively preventing duplicate image downloads. Download tasks for existing images will be skipped, saving network resources.

## Immortal Bird Synergy

The authors limit the acquisition range and the operating power of the collector.

- `pages∈[1,20]`, `concurrent_power∈[1, 16]`
