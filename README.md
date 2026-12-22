# PhagocytosisQuantitation

Code and example data for the automated quantification of phagocytosis assays described in:

L. Montel, L. Pinon and J. Fattaccioli, **A multiparametric and high-throughput assay to quantify the influence of target size on phagocytosis.**
*Biophysical Journal* 117(3), 408-419 (2019). DOI: [10.1016/j.bpj.2019.06.021](https://doi.org/10.1016/j.bpj.2019.06.021)

Preprint: bioRxiv, [10.1101/482547](http://dx.doi.org/10.1101/482547)

## Contents

- `Automatic_PhagocytosisAssay_v15_Commented.cppipe` / `.cpproj`: CellProfiler pipeline and project that segment cells and targets, and discriminate internalized from external targets. Results are stored in a database.
- `Code_Python.py`: example of extraction of the phagocytic index from the database produced by the CellProfiler pipeline (uses `sqlite3` and `numpy`).
- `Series012--Z0*--C0*.tif`: example confocal images (z-slices and channels) and the pipeline outputs (`_ClassifiedIn`, `_Cytoplasm`, `_Final_Output`).

## License

CC0 1.0 Universal, see `LICENSE`.
