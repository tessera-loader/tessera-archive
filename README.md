# Tessera archive

Every official game preset (`.tesa`) ever published in the Tessera catalog, one file per
version: `<id>-v<version>.tesa`. The current versions are in the catalog itself; this
repository keeps them all, so an older one can be put back in use.

The Tessera app reads `index.json` here (catalog page, **Older versions**): each file is
checked against its SHA-256 in the index, then against Tessera's signature, like any
preset from the catalog. Files that are not signed by Tessera are never listed.

## Libraries

`libraries/` holds the mod libraries those presets bring, each version on its own as a
`.lbts` (`<id>-<version>.lbts`), listed in `libraries/index.json` with the preset it comes
from. A `.lbts` is a zip of the library's folder (`manifest.txt`, `describe.txt`, its DLL).
It is not signed by itself: imported in the app, it is installed as a library of yours. The
signed copy is the one inside its `.tesa`.

The mod runtimes (`lua-lib`, `wasm-lib`) are not here: they are built into the Tessera app.

Story mode only. Tessera is affiliated with neither Rockstar Games nor Take-Two Interactive.
