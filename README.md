# ClauseGuard

MinHash and SimHash are fast at finding near-duplicate sentences, but they can't tell difference in "The upload limit is 100 MB" from "The upload limit is 1000 MB", or "The service stores messages" from "The service does not store messages". ClauseGuard is a verifier that runs after the hash. It checks each flagged pair for a changed quantity (after unit conversion, including MB vs MiB) or a flipped negation, and gives one of three decisions: `pass`, `block`, or `review` when the rules can't decide.

The project compares four systems on the same data: MinHash, MinHash + ClauseGuard, SimHash, and SimHash + ClauseGuard.

Author: Swayam Shakya 

Co-Author: Bipin GC

## Results

Mean of 5 seeds on the test splits. "False-dup rate" covers the non-duplicate pairs that differ in a quantity or a negation: it is the share of them that the system still called duplicates.

| Test split | System | F1 | False-dup rate |
|---|---|---|---|
| Challenge (240 pairs) | MinHash | 0.713 | 1.000 |
| | MinHash + ClauseGuard | 0.980 | 0.032 |
| | SimHash | 0.712 | 1.000 |
| | SimHash + ClauseGuard | 0.978 | 0.032 |
| PAWS-Wiki (8,000 pairs) | MinHash | 0.655 | 0.403 |
| | MinHash + ClauseGuard | 0.657 | 0.110 |
| | SimHash | 0.616 | 0.843 |
| | SimHash + ClauseGuard | 0.621 | 0.270 |

On PAWS-Wiki the F1 gain is small because few pairs differ in a number or a negation. The SimHash gain is significant under a source-group bootstrap and the MinHash gain is not. The notebook also covers ablations, a stricter-cutoff control, SemAntoNeg, and retrieval time and memory on corpora of 1,000, 5,000 and 10,000 sentences.

![Challenge test split](figures/challenge_main.png)

## Run it

Open `ClauseGuard.ipynb` in Jupyter and run all cells. The first cell installs any missing libraries, so a plain Python 3.8 or newer is enough. The datasets are in `data/`; if a file is missing, the notebook downloads it. A full run takes about 5 to 10 minutes.

To install the libraries yourself first:

```bash
pip install -r requirements.txt
jupyter lab ClauseGuard.ipynb
```

It also runs in the browser at [jupyter.org/try-jupyter](https://jupyter.org/try-jupyter/lab/): upload the notebook and pick the "Python (Pyodide)" kernel.

The notebook was tested with no errors on Python 3.8 to 3.13 and in JupyterLite. Every random step is seeded, so a rerun gives the same numbers. Timings and memory depend on the machine.

## Layout

| Path | Contents |
|---|---|
| `ClauseGuard.ipynb` | All code: hashing, LSH and Hamming index, verifier, challenge set, evaluation, retrieval, figures |
| `data/` | PAWS-Wiki and SemAntoNeg files, with sources, hashes and licences in `data/README.md` |
| `figures/` | The eight figures the notebook saves, at 300 dpi |
| `results/` | CSV outputs, written on each run (not tracked by git) |

## License

Swayam Shakya (2026), Bipin GC (2026), [License and Copyright](https://github.com/requiemdoomed/ClauseGuard/tree/main?tab=License-1-ov-file)
