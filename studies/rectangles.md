[James Alfred Fothergill-Brown](https://github.com/djwolfloup) / VHENG engineering studies / 01

# What did two seconds of search buy?

**On 96 frames of BicycleDriving, the answer was 1,068 bytes.** I removed the rectangle search from VHENG. The archive grew by 0.0024% and median encoding time fell by 26.3% on that clip.

I had spent several iterations making this search faster. I moved discovery alongside motion selection and shared prediction work wherever the two coding paths agreed. The question that finally changed the design was how much the file would grow if I skipped the work entirely.

![Elapsed seconds for six complete encodes. The three runs with search took 7.06 to 8.50 seconds. The three without it took 5.50 to 5.87 seconds.](rectangles.svg)

## Why rectangles looked useful

Imagine a patch of sky in an 8-bit image. If every brightness value is 132, a decoder that knows the patch boundary and value can fill the entire area. If the patch ranges from 132 to 135, the decoder can limit predictions to four possible values.

The prototype searched for both kinds of patch on a grid of 2 × 2 pixels. A candidate needed at least 256 unclaimed cells. The encoder estimated the cost of coding the samples with and without the bounds, then charged for describing the rectangle.

The catch was the cost of the **ordinary prediction errors**. In a flat patch, the neighbours already predict most of the samples correctly. I needed to find out what was left for geometry to save.

## Changing one thing

I ran the same experimental executable with the optional luma search enabled and disabled on an Intel Core i9-11900K. The input was USTC BicycleDriving, 1920 × 1080, 8-bit 4:2:0, in two groups of 48 frames. I reversed the order of the middle pair of runs.

| Median of three encodes | Complete archive | Elapsed | Process CPU |
| :--- | ---: | ---: | ---: |
| Search enabled | 44,837,041 B | 7.898 s | 38.484 s |
| Search disabled | 44,838,109 B | 5.823 s | 35.109 s |

Both variants ran normal motion selection. I checked the resulting frame commands with the region flag masked out, frame metadata, motion packets, tile maps and chroma packets. Their combined SHA-256 matched across variants. That mattered because a change in which tiles used motion could have explained a change in file size.

Each variant produced the same archive digest on all three runs. I decoded one archive per variant and matched both outputs to the input SHA-256.

## Accounting for every byte

The control selected 80 rectangles across 38 frames. At this resolution each rectangle took five bytes. The count took one more byte per affected frame, for **438 bytes** in all.

| Packet or field | With search | Without search | Change on removal |
| :--- | ---: | ---: | ---: |
| Luma zero/nonzero decisions | 19,549,422 | 19,550,915 | +1,493 |
| Luma nonzero errors | 17,971,064 | 17,971,077 | +13 |
| Rectangle declarations | 438 | 0 | −438 |
| All remaining bytes | 7,316,117 | 7,316,117 | 0 |
| **Total** | **44,837,041** | **44,838,109** | **+1,068** |

The rectangles paid for themselves on disk. Almost the entire benefit came from identifying where the prediction was exact. Narrowing the range saved just 13 bytes in the packet that described the remaining misses.

## What I kept

I kept the tile map that chooses between spatial and temporal prediction. It answers a different question from the removed rectangle declarations. A tile tells the decoder **where to predict from**. A rectangle constrained **which sample values were possible**.

The [RC5 frame loop](https://github.com/djwolfloup/VHENG/blob/e4c43f7429c007958dc2cdc9a3bca123c2d9d5a4732d6948183201e6becd94a7/VHENG_Spatial.cpp#L504-L559) passes the selected reference and map to the luma coder. The separate range discovery and trial histories are gone.

This was a single-clip decision about encoder complexity. A screen recording with large uniform areas could have a different break-even point. I would want a measured benefit across that material before restoring the search.

**Evidence** · [Six prototype runs and archive hashes](rectangles.csv) · [Published input record, BicycleDriving420](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/inputs.csv) · [RC5 release measurements](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/summary.csv)

The CSV lists runs in execution order. Packet sizes are in bytes. The timings above belong to the earlier experiment. Subsequent changes to the codec make the release results a separate comparison.

---

[Portfolio](https://github.com/djwolfloup) · [Next study — Coding sparse depth values](depth.md)
