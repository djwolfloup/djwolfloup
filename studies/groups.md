[James Alfred Fothergill-Brown](https://github.com/djwolfloup) / VHENG engineering studies / 03

# Decoding the same archive 5.56 times as fast

**Raising the concurrency limit from one group to eight cut median decode time from 45.74 to 8.23 seconds.** Process CPU time rose by 14.8%. The reader finished sooner by doing more work at once, and it needed more memory to do it.

I wanted to know whether the decoder could use all eight cores on my workstation. Most of my short clips had 96 frames. With 48 frames per group, they could only supply two groups of work.

## Find the independent work

Inside a group, the next frame can depend on the previous reconstruction. The probability models also learn from the symbols as they arrive. Letting workers update the same model out of order would change how the decoder interprets the next symbol.

At a group boundary, both dependencies end. I kept the 48-frame rule and switched to **Test Video 1**, a 398-frame, 1920 × 1080 recording. It has eight full groups followed by a group of 14 frames. That gave me nine independent jobs without moving a single cut.

## What the decoder measured

![For one, two, four and eight concurrent groups, median elapsed times were 45.74, 23.16, 12.93 and 8.23 seconds. CPU time stayed near 55 seconds until the last step, where it rose to 62.66.](groups.svg)

| Group limit | Elapsed | Process CPU | Peak working set |
| ---: | ---: | ---: | ---: |
| 1 | 45.74 s | 54.56 s | 26.4 MiB |
| 2 | 23.16 s | 54.52 s | 38.4 MiB |
| 4 | 12.93 s | 55.19 s | 58.5 MiB |
| 8 | 8.23 s | 62.66 s | 97.7 MiB |

I compared the same reader at four settings on one 207,751,179-byte archive. The group limit controlled how many groups could run together. Within each group the decoder could also assign helpers to the two colour planes. As the limit rose from four to eight, the allowance fell from two colour helpers per group to one.

The preceding reader took 47.95 seconds. I used the new reader’s one-group result for the speedup calculation so a change in implementation would not inflate it.

All 15 decodes produced 1,237,939,200 bytes with the same SHA-256 as the native samples. The final short group exercised a boundary that the 96-frame clips missed.

## Did the encoder scale the same way?

| Group limit | Elapsed | Process CPU | Peak working set |
| ---: | ---: | ---: | ---: |
| 2 | 24.09 s | 126.17 s | 366.3 MiB |
| 4 | 16.24 s | 133.83 s | 617.6 MiB |
| 8 | 13.33 s | 144.23 s | 946.7 MiB |

The encoder was already using multiple threads within a group. Moving from two to eight concurrent groups cut elapsed time by **44.7%**, but the median peak working set grew by about 580 MiB. The last step from four to eight groups cost roughly 329 MiB for 2.92 seconds.

This was an earlier prototype on the same recording. All nine timed encodes matched the control archive byte for byte by SHA-256. I decoded one eight-group output and verified its native samples. **The encoder and decoder experiments used different codec revisions.** The encoder produced a 208,552,103-byte archive. Adding the two experiments’ timings would give a misleading round-trip time.

## How RC5 preserves ordering

1. **Count available cores.** The prototype estimated core count by halving the logical processor count. That worked on my machine but undercounts cores on a processor with a mix of single-threaded and dual-threaded cores. [RC5 queries Windows](https://github.com/djwolfloup/VHENG/blob/e4c43f7429c007958dc2cdc9a3bca123c2d9d5a4732d6948183201e6becd94a7/detail/spatial/ProcessorCapacity.hpp#L13-L45) for distinct physical cores available to the process.
2. **Encode independently, publish in order.** The [writer](https://github.com/djwolfloup/VHENG/blob/e4c43f7429c007958dc2cdc9a3bca123c2d9d5a4732d6948183201e6becd94a7/VHENG_Spatial.cpp#L771-L803) hands each job its own frames and retains pending results in source order. At the limit it waits for the oldest result before admitting another group.
3. **Decode directly to the right offset.** The [reader](https://github.com/djwolfloup/VHENG/blob/e4c43f7429c007958dc2cdc9a3bca123c2d9d5a4732d6948183201e6becd94a7/VHENG_Spatial.cpp#L821-L866) indexes the archive. Each worker claims a group and writes its own range of a temporary output file. For this clip, the final group starts at frame 384 and contains only 14 frames. The final file becomes available after all workers finish successfully.

Two smaller optimizations operate inside those boundaries. A [two-buffer handoff](https://github.com/djwolfloup/VHENG/blob/main/detail/spatial/ErrorHelper.hpp) lets one worker encode nonzero luma errors while the producer prepares the next batch. [Quarter-pixel interpolation](https://github.com/djwolfloup/VHENG/blob/main/detail/spatial/QuarterMotion.hpp) uses portable C++, AVX2 or AVX-512 according to processor support. The concurrency measurements above isolate the group limit. They do not measure the individual benefit of either optimization.

## What I would measure next

The eight-group setting was fastest here. Four groups kept encoder memory well below the eight-group peak. For a workload constrained by power or memory, I would measure watt-hours and peak working set alongside throughput before choosing a limit. CPU seconds alone cannot tell me which setting used less electricity.

**Evidence** · [Nine encodes and 15 decodes](groups.csv) · [RC5 results for TV1](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/summary.csv) · [Windows build and reconstruction checks](https://github.com/djwolfloup/VHENG/actions/workflows/verify.yml)

Timings and peak memory are medians of three trials per setting on an Intel Core i9-11900K with eight physical cores and 16 logical processors. Run order varied. Elapsed time includes file I/O. CPU time sums user and kernel time across process threads. Peak working set is the Windows process measurement. The CSV lists each operation in execution order and labels the preceding decoder `original`.

---

[Previous — Sparse depth values](depth.md) · [Portfolio](https://github.com/djwolfloup) · [First study — Removing a search](rectangles.md)
