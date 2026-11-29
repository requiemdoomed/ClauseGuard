# ClauseGuard

MinHash and SimHash are fast at finding near-duplicate sentences, but they can't tell "The upload limit is 100 MB" from "The upload limit is 1000 MB", or "The service stores messages" from "The service does not store messages". ClauseGuard is a verifier that runs after the hash. It checks each flagged pair for a changed quantity (after unit conversion, including MB vs MiB) or a flipped negation, and gives one of three decisions: `pass`, `block`, or `review` when the rules can't decide.

The project compares four systems on the same data: MinHash, MinHash + ClauseGuard, SimHash, and SimHash + ClauseGuard.

Group-10: Swayam Shakya, Bipin GC. COSC-3026-F01 Data Mining & Data Warehousing.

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

## References

[1] K. Lee et al., "Deduplicating training data makes language models better," in *Proc. ACL*, 2022, pp. 8424–8445, doi: 10.18653/v1/2022.acl-long.577.

[2] G. Penedo et al., "The FineWeb datasets: Decanting the web for the finest text data at scale," in *Advances in Neural Information Processing Systems*, vol. 37, 2024, pp. 30811–30849, doi: 10.52202/079017-0970.

[3] N. Kandpal, E. Wallace, and C. Raffel, "Deduplicating training data mitigates privacy risks in language models," in *Proc. ICML*, PMLR vol. 162, 2022, pp. 10697–10707.

[4] T. Vahtola, M. Creutz, and J. Tiedemann, "It is not easy to detect paraphrases: Analysing semantic similarity with antonyms and negation using the new SemAntoNeg benchmark," in *Proc. BlackboxNLP*, 2022, pp. 249–262, doi: 10.18653/v1/2022.blackboxnlp-1.20.

[5] S. Tumre, S. Patil, and A. Kumar, "Improved near-duplicate detection for aggregated and paywalled news-feeds," in *Proc. NAACL, Industry Track*, 2025, pp. 979–987, doi: 10.18653/v1/2025.naacl-industry.73.

[6] A. Z. Broder, "On the resemblance and containment of documents," in *Proc. Compression and Complexity of SEQUENCES*, 1997, pp. 21–29, doi: 10.1109/SEQUEN.1997.666900.

[7] M. S. Charikar, "Similarity estimation techniques from rounding algorithms," in *Proc. 34th ACM STOC*, 2002, pp. 380–388, doi: 10.1145/509907.509965.

[8] Y. Zhang, J. Baldridge, and L. He, "PAWS: Paraphrase adversaries from word scrambling," in *Proc. NAACL-HLT*, 2019, pp. 1298–1308, doi: 10.18653/v1/N19-1131.

[9] G. S. Manku, A. Jain, and A. Das Sarma, "Detecting near-duplicates for web crawling," in *Proc. 16th Int. Conf. World Wide Web (WWW)*, 2007, pp. 141–150, doi: 10.1145/1242572.1242592.

[10] Z. Peng, Z. Wang, and D. Deng, "Near-duplicate sequence search at scale for large language model memorization evaluation," *Proc. ACM Manag. Data*, vol. 1, no. 2, pp. 1–18, 2023, doi: 10.1145/3589324.

[11] Y. Remil, A. Bendimerad, R. Mathonat, C. Raïssi, and M. Kaytoue, "DeepLSH: Deep locality-sensitive hash learning for fast and efficient near-duplicate crash report detection," in *Proc. IEEE/ACM 46th Int. Conf. Softw. Eng. (ICSE)*, 2024, pp. 1–12, doi: 10.1145/3597503.3639146.

[12] Y. Tian, X. Zhao, and X. Zhou, "DB-LSH: Locality-sensitive hashing with query-based dynamic bucketing," in *Proc. IEEE 38th Int. Conf. Data Eng. (ICDE)*, 2022, pp. 2250–2262, doi: 10.1109/ICDE53745.2022.00214.
