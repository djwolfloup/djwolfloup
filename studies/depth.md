[James Alfred Fothergill-Brown](https://github.com/djwolfloup) / VHENG engineering studies / 02

# Why sorting 457 depth values mattered

**The first 96 Freiburg Desk frames contained 29,491,200 depth samples but only 457 distinct values.** Predicting their positions in a sorted table reduced a prototype archive from 6,701,273 to 3,025,007 bytes. Ordering the same values by frequency made it larger than the native control.

That reversal was the clue. The order of the values mattered to the predictor.

## One pixel from the source

Each sample occupies a 16-bit word. I built a sorted list of the values present in each 48-frame group. The first group used 420 levels and the second used 408. Some appeared in both groups.

Here is a 2 × 2 patch from the first frame of [TUM RGB-D Freiburg 1 Desk](https://cvg.cit.tum.de/data/datasets/rgbd-dataset/download). The highlighted pixel is at column 318, row 236, counting from zero. The ranks on the right use the **first group’s** table.

![At the bottom right, a native prediction of 5,398 misses 5,418 by 20. The equivalent prediction in the sorted table is rank 192, one below the actual rank of 193.](depth.svg)

VHENG’s [spatial predictor](https://github.com/djwolfloup/VHENG/blob/e4c43f7429c007958dc2cdc9a3bca123c2d9d5a4732d6948183201e6becd94a7/detail/spatial/Values.hpp#L165-L171) adds the left and upper samples, subtracts the upper-left sample and clips the answer to the interval between left and above.

| Calculation | Native value | Sorted rank |
| :--- | ---: | ---: |
| Prediction | 5,418 + 5,398 − 5,418 = 5,398 | 193 + 192 − 193 = 192 |
| Actual minus prediction | +20 | +1 |
| Reconstructed depth | 5,398 + 20 = 5,418 | Table entry 193 = 5,418 |

The two levels are adjacent in the table even though they are 20 units apart. The decoder adds the exact error to the predicted rank before looking up the original word. No depth levels are merged.

## Six ways to encode the same 96 frames

I changed the representation in steps. Each archive below includes any table and framing. I ran each method three times on an Intel Core i9-11900K, varied the execution order and checked every restored sequence against the source SHA-256. The times are medians.

| Prototype method | Complete bytes | Encode | Decode |
| :--- | ---: | ---: | ---: |
| Native words | 6,701,273 | 1.108 s | 0.943 s |
| Sorted ranks, full 16-bit prediction ceiling | 3,103,465 | 0.798 s | 0.650 s |
| Limit prediction to the last rank | 3,072,105 | 0.799 s | 0.660 s |
| Also store gaps between levels | 3,071,321 | 0.795 s | 0.647 s |
| **Same gap table, spatial prediction only** | **3,025,007** | **0.545 s** | **0.522 s** |
| Frequency order, last-rank ceiling, full table | 7,116,392 | 1.161 s | 0.980 s |

**What earned the saving?** Compare the two full tables with the last-rank ceiling. Both cost 1,666 bytes. Sorting by value kept nearby levels together. Sorting by frequency moved some neighbours far apart. The nonzero-error packet grew from 859,044 to 4,928,339 bytes under frequency ordering.

Storing differences between successive levels saved 784 bytes. The zero and nonzero packet hashes stayed identical in that comparison. Most of the gain came from changing the numbers the predictor saw.

## Would another codec benefit from the same idea?

I extended the test to all 595 frames. In a [separate control](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/external-ranks.json), I gave FFV1 the sorted ranks in a 10-bit layout and included the tables and wrapper needed to undo the transform. Its size fell from 39,651,468 bytes on native samples to 24,847,470 bytes. That explains a substantial part of the difference between the codecs on this sequence.

| Full sequence · native input | Complete bytes | Encode | Decode |
| :--- | ---: | ---: | ---: |
| VHENG RC5 | 18,438,586 | 0.757 s | 0.780 s |
| FFV1 | 39,651,468 | 0.726 s | 0.696 s |
| JPEG XL lossless, effort 9 | 18,951,151 | 144.060 s | 6.547 s |

These are [release measurements](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/summary.csv), with median times from three runs per codec. The transformed FFV1 control is outside that table. The results describe one depth camera sequence. Other 16-bit sources can use far more levels.

## What shipped

RC5 [chooses per group](https://github.com/djwolfloup/VHENG/blob/e4c43f7429c007958dc2cdc9a3bca123c2d9d5a4732d6948183201e6becd94a7/detail/spatial/NativeGroup.inc#L40-L150). The 4,097th distinct level ends palette discovery. For two to 4,096 levels, the encoder samples up to eight tiles per frame, accounts for the table and compares native coding with two rank predictors. One is spatial. The other uses the same position in the preceding frame with a correction from reconstructed neighbours. A single level needs only the spatial palette.

The [decoder reads the chosen method](https://github.com/djwolfloup/VHENG/blob/main/docs/TECHNICAL-MANUAL.md#7-reversible-grayscale-palettes) once per group. It never repeats the encoder’s selection work.

**Evidence** · [18 prototype trials and packet sizes](depth.csv) · [Input provenance and hashes](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/inputs.csv) · [Release protocol](https://djwolfloup.github.io/VHENG/BENCHMARKS.html)

In the CSV, trial numbers count repetitions within a method. The native and rank trials used 640 × 480 little-endian grayscale. Packet columns exclude general framing. The 96-frame source SHA-256 was `4e5f62a8f7428ed6f306512c12a13eaedf7290d512f734287ee39752cf9d7c78`.

---

[Previous — Removing a search](rectangles.md) · [Portfolio](https://github.com/djwolfloup) · [Next — Parallel groups](groups.md)
