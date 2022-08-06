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
- `pages∈[1,20]`
- `concurrent_power∈[1, 16]`

Obviously, the vast majority of categories have more than 20 pages of search results, and on the other hand, the vast majority of developers have equipment that can withstand higher power concurrency, but for certain considerations, limitations must be made here.

## Elastic power

This project designs a resilient request model based on a two-tier message queue implementation, where concurrency efficiency increases as pages increase, with `concurrent_power = MAX_POWER = 16` by default.



