# James Alfred Fothergill-Brown

My experience includes Excel automation with Visual Basic and AI-assisted software development in C++. I use automated tests and benchmarks to verify data integrity and measure performance.

Open to roles in software development, data management and automation.

## [VHENG](https://github.com/djwolfloup/VHENG) · Lossless video and grayscale compression

**C++20 · Windows x64 · FFmpeg · AVX2 and AVX-512**

I led VHENG from an experiment in image geometry to a [Windows release candidate](https://github.com/djwolfloup/VHENG/releases/tag/format50-rc5). I designed the experiments, set the requirements for exact reconstruction and decided which changes to ship. I used AI extensively for implementation, debugging and analysis.

### Three engineering decisions

Each study includes the original trial measurements, the trade-off I made and the code that shipped.

| Case study | What I learned |
| :--- | :--- |
| [When to remove a search](https://github.com/djwolfloup/djwolfloup/blob/main/studies/rectangles.md) | On BicycleDriving, dropping a rectangle search cut encode time by **26.3%** at a cost of 1,068 bytes. |
| [Why the order of 457 values mattered](https://github.com/djwolfloup/djwolfloup/blob/main/studies/depth.md) | On 96 depth frames, predicting sorted ranks with a spatial predictor saved **54.9%** against the native prototype. Ordering by frequency made the archive larger. |
| [How to decode groups in parallel](https://github.com/djwolfloup/djwolfloup/blob/main/studies/groups.md) | A prototype decoded the same 398 frames **5.56× as fast** with eight groups in flight. I measured the extra CPU time and memory that took. |

### How the release candidate performed

On all 595 frames of Freiburg Desk, VHENG used less than half the space of FFV1 and took about 0.03 seconds longer to encode.

| Freiburg Desk · 16-bit depth | Archive | Encode | Decode |
| :--- | ---: | ---: | ---: |
| **VHENG RC5** | **18.44 MB** | 0.76 s | 0.78 s |
| FFV1 | 39.65 MB | 0.73 s | 0.70 s |
| JPEG XL lossless · effort 9 | 18.95 MB | 144.06 s | 6.55 s |

Times are medians of three runs on an Intel Core i9-11900K. [View the measurements](https://github.com/djwolfloup/VHENG/blob/main/docs/evidence/summary.csv)

Across the [55-input suite](https://djwolfloup.github.io/VHENG/BENCHMARKS.html), the storage advantage over FFV1 was **4.42%** in total. FFV1 decoded the suite in 124 seconds against VHENG’s 227. All 495 trials across codecs restored the original sample lengths and SHA-256 hashes. Some inputs informed development.

### Explore the work

- [Run a 49-frame example](https://github.com/djwolfloup/VHENG#verify-the-download) to check a full group and a final one-frame group.
- [Inspect the Windows build and reconstruction checks](https://github.com/djwolfloup/VHENG/actions/workflows/verify.yml) or [read the motion search](https://github.com/djwolfloup/VHENG/blob/main/detail/spatial/QuarterMotion.hpp).
- [Audit the trial records](https://github.com/djwolfloup/VHENG/tree/main/docs/evidence) or [compare two 8K recordings](https://djwolfloup.github.io/VHENG/8K.html).

My next question is about energy. When does storing and moving fewer bytes repay the extra electricity spent encoding and decoding them?
