# Tessera archive

Every official game preset (`.tesa`) ever published in the Tessera catalog, one file per
version: `<id>-v<version>.tesa`. The current versions are in the catalog itself; this
repository keeps them all, so an older one can be put back in use.

The Tessera app reads `index.json` here (catalog page, **Older versions**): each file is
checked against its SHA-256 in the index, then against Tessera's signature, like any
preset from the catalog. Files that are not signed by Tessera are never listed.

Story mode only. Tessera is affiliated with neither Rockstar Games nor Take-Two Interactive.
