# pion-reader is now pypion

pion-reader (versions 2.0.0 and 2.0.1) is now developed and released as
**pypion**:

- source: https://github.com/greensh16/PyPion
- PyPI: https://pypi.org/project/pypion/
- documentation: https://www.sgreen.au/PyPion/ and
  https://pion-docs-dev.readthedocs.io/en/latest/python.html

This last version of pion-reader (2.0.2) installs pypion (the latest
version, 2.1.0 or later),
and contains only a module `pion_reader` that imports pypion's modules under
the old name (`from pion_reader.ReadData import ReadData` still works, with
a deprecation warning).  Replace it with pypion:

```bash
python -m pip uninstall pion-reader
python -m pip install pypion          # or "pypion[yt]" with yt
```

and replace `pion_reader` by `pypion` in your imports
(`from pypion.ReadData import ReadData`).

pypion reads snapshots with LLNL Silo's Python module by default, as
pion-reader did.  Since 2.3.0 it also includes a reader of its own (Rusilo),
which needs no Silo module: `ReadData(files, backend="rusilo")` (PDB
files only; see https://www.sgreen.au/PyPion/installation.html).

This repository (https://github.com/jmackey-astro/PyPion-dev) is archived.
