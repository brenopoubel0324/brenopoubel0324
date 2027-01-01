# Keeping Android test evidence

Can Debug and Release share identical files while preserving both reports? I replayed two Talos Battery Control CI runs locally. I recovered all **4,055 file paths** with matching SHA-256 hashes. The combined ZIP size fell from **142.8 to 79.4 MiB**, about **44%** in this sample.

| Run | Paths checked | Unique files within run | Original ZIPs | Repacked ZIP |
| --- | ---: | ---: | ---: | ---: |
| A | 1,629 | 1,239 | 69.6 MiB | 38.3 MiB |
| B | 2,426 | 2,007 | 73.2 MiB | 41.2 MiB |
| **Total** | **4,055** | **3,246** | **142.8 MiB** | **79.4 MiB** |

I rounded each value after summing bytes (1 MiB = 1,048,576 bytes). The two repacked sizes round up individually.

## How I checked the result

1. Verify each of the four downloaded ZIPs against its recorded SHA-256 digest. Group the Debug and Release reports by run.
2. Record each file's variant, relative path and SHA-256 digest. Keep identical paths in different variants separate.
3. Within each run, store one copy of each distinct file under its digest. Include a JSON manifest mapping every original path to its digest. Compress the objects and manifest together with ZIP Deflate, level 6.
4. Reopen each bundle, recover the bytes at every recorded path and compute the hashes again. Compare the complete path-to-hash map with the original inventory. Both runs matched.

For example, if two screenshots share the same bytes but appear at different paths, the bundle stores one image and two manifest entries. Both paths must still pass verification.

## What this measures

This compares the four original archives with two locally generated bundles, including their manifests. Compression settings and repeated content both affect the result. The comparison does not measure billed storage, retention time or future savings.

The original reports are private. The method can be repeated with another pair of report trees, but the exact totals depend on these inputs.

[Back to the profile](README.md#code-and-tests)
