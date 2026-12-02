# iwfm-test-models

Test data for [pyiwfm](https://github.com/hatch-tyler/pyiwfm): IWFM models that
its integration tests download, pinned by SHA-256, so CI does not depend on
the availability of the CNRA data portal.

Nothing here is modified. Each model is published as a **release asset**
(not committed to git) exactly as distributed by the California Department of
Water Resources (DWR), and `manifest.json` records where it came from and its
hash.

## Contents

| Release tag | Asset | SHA-256 | Source |
|---|---|---|---|
| `sample-2026.0.1848` | `IWFM-2026.0.1848_SampleModel.zip` | `e29439f3282c32b57477a41de3da5b471969280d07c6f3a87a4468cf993afca7` | IWFM 2026.0.1848 release, DWR |

The sample-model zip holds `IWFM/IWFM-2026.0.1848/SampleModel/`, including the
official Windows executables in `SampleModel/Bin/` that match it.

## Use

```python
import hashlib, urllib.request

URL = ("https://github.com/hatch-tyler/iwfm-test-models/releases/download/"
       "sample-2026.0.1848/IWFM-2026.0.1848_SampleModel.zip")
SHA256 = "e29439f3282c32b57477a41de3da5b471969280d07c6f3a87a4468cf993afca7"

path, _ = urllib.request.urlretrieve(URL)
assert hashlib.sha256(open(path, "rb").read()).hexdigest() == SHA256
```

pyiwfm's `tests/integration/conftest.py` does this (and falls back to the
CNRA portal), caching the extracted model under `~/.cache/pyiwfm/`.

## Adding a model

1. Create a release tagged `<model>-<version>` and attach the original archive.
2. Add an entry to `manifest.json` and the table above with its SHA-256
   (`sha256sum <file>`) and source.
3. Never replace an asset under an existing tag: publish a new tag instead,
   so pinned hashes keep working.

## Planned

Verification benchmarks (pyiwfm builds these models in code and compares
IWFM's results with analytical solutions; reference data that cannot be
computed in code will be added here):

- [x] Theis (1935), confined aquifer pumping test (in pyiwfm)
- [ ] Hantush–Jacob leaky aquifer
- [ ] Glover–Balmer / Hunt (1999) stream depletion
- [ ] Ogata–Banks 1-D advection–dispersion (transport)
- [ ] Terzaghi consolidation (subsidence)

## License

IWFM and its sample model are distributed by DWR under the GNU General Public
License, version 2; see `LICENSE`.
