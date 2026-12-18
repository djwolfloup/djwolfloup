# James Alfred Fothergill-Brown

I build compression software and test what it costs to save a byte. I’m looking for work in software development, performance engineering or test automation.

## [VHENG](https://github.com/djwolfloup/VHENG) · Lossless video and grayscale compression

**C++20 · Windows x64 · FFmpeg · AVX2 and AVX-512**

I led VHENG from an experiment in image geometry to a [Windows release candidate](https://github.com/djwolfloup/VHENG/releases/tag/format50-rc5). I designed the experiments, set the requirements for exact reconstruction and decided which changes to ship. I used AI extensively for implementation, debugging and analysis.

### A decision that changed the design

A 16-bit depth image can represent 65,536 values. The first 96 frames I examined from Freiburg Desk used just **457**. How much could I save by predicting each value’s position in a sorted list?

VHENG can now choose a [reversible palette](https://github.com/djwolfloup/VHENG/blob/main/docs/TECHNICAL-MANUAL.md#7-reversible-grayscale-palettes) for each group of up to 48 frames. The encoder counts the cost of storing the list. On the full 595-frame sequence, VHENG used less than half the space of FFV1 and took about 0.03 seconds longer to encode.

| Freiburg Desk · 16-bit depth | Archive | Encode | Decode |
| :--- | ---: | ---: | ---: |
| **VHENG RC5** | **18.44 MB** | 0.76 s | 0.78 s |
| FFV1 | 39.65 MB | 0.73 s | 0.70 s |
| JPEG XL lossless · effort 9 | 18.95 MB | 144.06 s | 6.55 s |

Times are medians of three runs on an Intel Core i9-11900K. [View the measurements](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/summary.csv)

Across the [55-input suite](https://djwolfloup.github.io/VHENG/BENCHMARKS.html), the storage advantage over FFV1 was **4.42%** in total. FFV1 decoded the suite in 124 seconds against VHENG’s 227. All 495 trials across codecs restored the original sample lengths and SHA-256 hashes. Some inputs informed development.

### Explore the work

- [Run a 49-frame example](https://github.com/djwolfloup/VHENG#verify-the-download) to check a full group and a final one-frame group.
- [Read the motion search](https://github.com/djwolfloup/VHENG/blob/main/detail/spatial/QuarterMotion.hpp) or [inspect CPU detection](https://github.com/djwolfloup/VHENG/blob/main/detail/spatial/ProcessorCapacity.hpp).
- [Audit the trial records](https://github.com/djwolfloup/VHENG/tree/main/docs/evidence) or [compare two 8K recordings](https://djwolfloup.github.io/VHENG/8K.html).

My next question is about energy. When does storing and moving fewer bytes repay the extra electricity spent encoding and decoding them?
