# astrochart-ephemeris

Precomputed ephemeris data for the **AstroChart** WordPress plugin's
high-precision *Table* provider.

The data is derived from **JPL DE440** (planets) and **ELP-2000** (Moon),
covering **1600–2200**. These are reference astronomical tables; the engine
that reads them ships inside the AstroChart plugin.

## Files

Download from the [`v4.0-data`](../../releases/tag/v4.0-data) release:

| File | Size | Used by |
|------|------|---------|
| `astrochart-table-v4-stazioni.zip` | 67,966,103 bytes | AstroChart 0.2.21 and later |
| `astrochart-natal-moon-de440-v1.zip` | 39,488,008 bytes | AstroChart 0.2.24 and later |
| `planets.bin`, `moon.bin` | 38,635,644 bytes together | earlier 0.2 builds |

The plugin downloads the archives on administrator request and verifies
them before installing. Integrity hashes for the standalone files are in
`CHECKSUMS.txt`; the hash of the Table archive is in the release notes.

The v3.1 data release was retired on 27 November 2026.
